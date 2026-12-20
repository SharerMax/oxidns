# 设计:domain_set 域规则列表支持行内 `#` 注释

状态:已实现(`feat/domain-set-inline-comments`,提交 `f44d6b33`),已推送至 `fork/feat/domain-set-inline-comments`
需求来源:[issue #495](https://github.com/svenshi/oxidns/issues/495)「[Feature] domain_set list files: support inline comments after rules」
基线:`origin/v1.8.0` @ `44ad7914`
范围:`src/core/rule_matcher/{domain,mod}.rs`、`src/plugin/provider/domain_set.rs`、`src/plugin/matcher/rules/sources.rs`、`src/plugin/provider/dynamic_domain_set/{storage,tests}.rs`、`website/docs/plugin-reference/{provider/domain,matcher/request,matcher/response}.mdx` 及英文 i18n 副本
关联设计:无

## 0. 背景与诉求

`domain_set` 的文本规则源(以及同走 `TextSource` 的域规则文件)当前只识别整行注释:

- `src/plugin/provider/domain_set.rs:69-77` 使用 `LineClassifier::new(&["#"])` 扫描;
- `src/infra/io/text_source.rs:410-422` 仅计算 `blank` 与 `leading_comment`(`raw.trim_start().starts_with(marker)`);
- 其余行把 `line.trimmed()` 整段交给 `add_domain_rule_from_source`。

因此下面这种常见的手写/迁移列表:

```text
domain:example.com # IP 查询
full:login.example.com # 登录
```

会把 ` # IP 查询` 一并当作规则内容。`DomainRuleMatcher::add_rule`(`src/core/rule_matcher/domain.rs:423-468`)对 `full/domain/keyword` 只做 trim、去尾部 `.` 和小写化(`normalize_domain_cow`),不校验域名中是否含空格或 `#`,于是规则被静默写入 trie/hash/automaton,却永远不会命中任何 DNS 名称。`regexp:` 路径则会编译出包含注释文本的正则,同样静默失效。

issue 中的 v1.7.1 实测矩阵覆盖 ASCII 注释、多空格、无空格 `#`、中文注释、单个 `#`、`full:` 规则和 TAB 分隔;在 v1.8.0 代码中路径和行为没有变化。

诉求:让域规则文本支持行内注释,避免手写列表需要把注释另起一行;同时不破坏 `regexp:` 等已有规则语义,并尽量覆盖同类域规则加载入口。

## 1. 核心决策

| 决策点 | 结论 | 理由 |
|---|---|---|
| 普通规则行内注释 | 裸域名 / `full:` / `domain:` / `keyword:` 中第一个 `#` 起全部截断,再 trim | `#` 不是正常主机名字符;与 `ip_set` 的既有处理一致,无歧义 |
| `regexp:` 行内注释 | **不截断 `#`**,整行剩余内容原样作为正则 | `#` 可出现在正则语法结构中(如 `[^#]`、字符类、`(?x)` 注释);截断会破坏合法正则甚至产生非法表达式 |
| 类型判断位置 | 在 `core::rule_matcher` 中复用 `split_domain_rule_expression` 判断规则类型 | 各调用方共享同一套前缀识别,避免规则分类漂移 |
| 共享入口 | `strip_domain_rule_inline_comment(raw: &str) -> &str` | 供 provider 与 matcher 统一调用,不把语义散落到每个文件解析器 |
| 接入范围 | `domain_set` 的 `exps`/`files`、`qname`/`cname` 的 `&file` 规则文件、`dynamic_domain_set` 规则文件 | 这些入口都使用同一 `TextSource` 扫描路径,存在同一问题;统一修复避免 provider 间行为不一致 |
| 通用文本层 | 不修改 `TextSource` / `LineClassifier` / `TextLine::raw()/trimmed()` | 行内注释语义依赖规则类型;通用层无法判断 `regexp:`;同时保护 AdGuard 等自有语法消费方 |
| 其他 provider | 不修改 `ip_set`、`hosts`、`redirect`、`ros_route`、`ros_address_list`、`adguard_rule` | `ip_set` 已在任意 `#` 处截断且行为一致;hosts/redirect/ros 已有各自既有语义;AdGuard 的 `#` 属于自身语法 |
| matcher 内联配置 | 不修改 `matcher rules` 的空白分词逻辑 | `qname`/`cname` 的配置项先经 `rule_tokens` 按空白/逗号拆分,内联注释属另一套语义;本次保证整行 `domain_set.exps` 与 `&file` 文件来源一致 |
| 错误校验 | 本 PR 不新增域名内容校验 | 对残留畸形值(如 `domain:foo bar`)收紧为报错属于行为变化,留作独立后续增强 |
| 配置与协议 | 无 schema 变更、无新增配置、无 DNS 协议行为变化 | 纯规则加载解析修复 |

**被拒方案**

- *统一按"行首或空白前的 `#` 才是注释"处理所有规则*:这是 issue 最初的保守提议,但对普通域规则过于保守;`domain:foo#bar` 中 `#` 本身不可能属于合法主机名,保留为规则内容只会继续静默失效。`regexp:` 才需要该约束。
- *对所有规则(含 `regexp:`)按任意 `#` 截断*:会破坏 `regexp:^[^#]+\.example\.com$` 这类合法正则(截断后成为未闭合的 `regexp:^[^`),也会改变字符类/`(?x)` 等语法。
- *对 `regexp:` 按空白前 `#` 截断*:仍可能误伤字符类中的 ` #` 等结构,且需要正则语法感知才能严谨;收益低,不如明确 regexp 行不支持行内注释,注释单独成行。
- *在 `TextSource` 统一增加行内注释 annotation*:会改变共享词法层的语义,且 `LineClassifier` 的 marker 集合并不总是代表行内注释(AdGuard 的 `#` 可能是 cosmetic rule 语法);各 provider 现有行为也不想被顺带改变。
- *只修 `domain_set` 一处*:`qname`/`cname` 的 `&file` 与 `dynamic_domain_set` 规则文件存在完全相同缺陷,单独修会造成同类配置行为不一致。
- *同 PR 严格校验非法域名字符*:`domain:foo bar` 等畸形内容目前会静默加载;收紧为启动报错会改变已有(尽管错误)配置的行为,应单独评估并明确发布说明。
- *把 `ip_set` 改成同样的类型分派*:`ip_set` 的 IP/CIDR 语法中 `#` 也不可能合法,现有 `split_once('#')` 已安全;改动只会增加风险。

## 2. 最终语义

| 规则形式 | 处理 | 示例 |
|---|---|---|
| 裸域名 | 第一个 `#` 起截断,再 `trim_end` | `example.com#note` → `example.com` |
| `full:` | 同上 | `full:a.com # note` → `full:a.com` |
| `domain:` | 同上 | `domain:a.com # 中文注释` → `domain:a.com` |
| `keyword:` | 同上 | `keyword:cdn#edge` → `keyword:cdn` |
| `regexp:` | 保持整行原样,不处理行内 `#` | `regexp:^[^#]+\.a\.com$` 不变 |

行为细节:

- 整行注释(去掉前导空白后以 `#` 开头)与空行仍由 `LineClassifier` 跳过,保持现状。
- 截断后为空的行跳过;例如 `domain:# note` 截断后剩 `domain:`,仍按现有空表达式错误路径处理,不静默忽略。
- issue 中的完整矩阵均得到处理:`domain:sp1.example.com # ascii note`、多空格、`domain:sp3.example.com#nospace`、中文注释、单 `#`、`full:`、TAB 分隔均能正常匹配。
- `regexp:` 行如果需要说明,应把注释放在独立行;行尾 ` # note` 会被视为正则的一部分(与 v1.8.0 相同),这是有意保留的向后兼容语义。

## 3. 架构与实现

### 3.1 共享 helper

`src/core/rule_matcher/domain.rs` 在 `split_domain_rule_expression` 后新增:

```rust
pub(crate) fn strip_domain_rule_inline_comment(raw: &str) -> &str {
    let trimmed = raw.trim();
    let (kind, _) = split_domain_rule_expression(trimmed);
    if kind == DomainRuleKind::Regexp {
        return trimmed;
    }
    match trimmed.find('#') {
        Some(index) => trimmed[..index].trim_end(),
        None => trimmed,
    }
}
```

- 先 trim,再复用既有 `split_domain_rule_expression` 做前缀分类;
- 只有 `DomainRuleKind::Regexp` 原样返回,其余类型按第一个 `#` 字节位置截断并 `trim_end`;
- `#` 为单字节 ASCII,切片位置保证 UTF-8 边界安全;
- 通过 `src/core/rule_matcher/mod.rs` 以 `pub(crate)` 导出,不扩大公共 API。

### 3.2 加载路径接入

```text
domain_set.exps / files
  └─ TextSource scan → blank/leading_comment skip
       └─ strip_domain_rule_inline_comment
            └─ add_domain_rule_from_source → DomainRuleMatcher::add_rule

qname / cname &file
  └─ parse_domain_rules_and_set_tags
       └─ TextSource scan → blank/leading_comment skip
            └─ strip_domain_rule_inline_comment
                 └─ split_domain_rule_expression → DomainRuleMatcher::add_rule

dynamic_domain_set rule file
  └─ read_rule_file
       └─ TextSource scan → blank/leading_comment skip
            └─ strip_domain_rule_inline_comment
                 └─ canonicalize_rule → matcher snapshot
```

具体改动:

- `src/plugin/provider/domain_set.rs`
  - `build_local_snapshot()` 在整行注释判断后调用 helper;空结果跳过;`local_rules` 在确认非空后递增;错误仍使用 `line.location()`;
  - 新增 `test_domain_set_inline_comments_and_regexp_preservation`,使用临时文件实际走 `build_local_snapshot`,覆盖 issue 中全部注释形态、`regexp:` 中 `#` 与 `[^#]` 保留。
- `src/plugin/matcher/rules/sources.rs`
  - `parse_domain_rules_and_set_tags()` 对文件行应用 helper,空结果跳过后再拆分 kind/value;
  - 新增 `file_domain_rules_support_inline_comments`。
- `src/plugin/provider/dynamic_domain_set/storage.rs`
  - `read_rule_file()` 在 `canonicalize_rule` 前应用 helper,空结果跳过;
  - `tests.rs` 新增 `read_file_strips_inline_comments_and_preserves_regexp`。
- `src/core/rule_matcher/domain.rs`
  - 新增 helper 及两组单测,覆盖普通规则截断与 `regexp:` 保留。

### 3.3 文档同步

中英文各更新三处:

- `website/docs/plugin-reference/provider/domain.mdx` / `website/i18n/en/.../provider/domain.mdx`
  - `domain_set.exps`、`domain_set.files` 与 `dynamic_domain_set` 文件格式说明:普通规则支持行内 `#` 注释;`regexp:` 行不截断 `#`,注释需单独成行。
- `website/docs/plugin-reference/matcher/request.mdx` / 英文副本
  - `qname` 文件引用(`&path`)说明行内注释规则。
- `website/docs/plugin-reference/matcher/response.mdx` / 英文副本
  - `cname` 文件引用(`&path`)说明行内注释规则。

无需修改配置 schema、WebUI 定义、WebUI locale、README 或 release notes。

## 4. 兼容性与影响面

- **预期行为变化**:`domain:foo#bar` 之前会被插入一个永不匹配的 `foo#bar` 规则,现在解析为 `domain:foo` 并正常匹配;这是本 issue 要修复的核心场景。
- **`regexp:` 无行为变化**:带 `#` 的正则(包括 `[^#]`、字符类、`(?x)`)保持 v1.8.0 语义;regexp 行尾 `#` 注释仍不支持,需单独成行。
- **matcher 内联 `rules` 配置**:`qname`/`cname` 的 YAML 字符串规则仍先按空白/逗号分词;本次不改变该分词行为,只保证整行 `domain_set.exps` 与 `&file` 文件来源支持行内注释。
- **其他 provider 无变化**:`ip_set` 仍在第一个 `#` 截断(已支持 `1.1.1.1#note`);`hosts`、`redirect`、`ros_route`、`ros_address_list`、`adguard_rule` 保持现状。
- **热路径**:零影响。所有处理只发生在初始化/reload 的规则加载阶段,请求匹配路径不新增分支、分配或锁。
- **配置/持久化**:无 schema、无持久化格式、无 API 变化;不需要迁移,回退只需还原提交。
- **已知遗留**:对 `full/domain/keyword` 中残留的非法内容(如 `domain:foo bar`)仍未校验报错,会在加载时静默插入无法命中的规则;这是既有行为,建议后续独立增强(可复用 `line.location()` 返回 `file '...', line N` 上下文)。

## 5. 测试与验证

新增 5 个单元测试:

| 用例 | 位置 |
|---|---|
| `test_strip_domain_rule_inline_comment_by_rule_kind` | `src/core/rule_matcher/domain.rs` |
| `test_strip_domain_rule_inline_comment_preserves_regexp` | `src/core/rule_matcher/domain.rs` |
| `test_domain_set_inline_comments_and_regexp_preservation` | `src/plugin/provider/domain_set.rs` |
| `file_domain_rules_support_inline_comments` | `src/plugin/matcher/rules/sources.rs` |
| `read_file_strips_inline_comments_and_preserves_regexp` | `src/plugin/provider/dynamic_domain_set/tests.rs` |

验证命令与结果:

| 命令 | 结果 |
|---|---|
| `cargo +nightly fmt --all --check` | 通过 |
| `cargo +nightly clippy --all-targets --all-features -- -D warnings` | 通过(仅既有 `Cargo.toml` `tar` unused dependency manifest 警告) |
| `cargo test` | lib 1353 passed / 0 failed / 4 ignored;feature_gating 5 passed;plugin_integration 117 passed |

## 6. 验收标准

- issue 中的行内注释矩阵(ASCII、中文、多空格、无空格 `#`、单 `#`、TAB、`full:`、裸域名)均能正确匹配;
- `domain:foo#bar` 解析为 `domain:foo`;
- `regexp:` 中含 `#` 的正则保持原语义;
- `domain_set`、`qname`/`cname` 文件规则、`dynamic_domain_set` 文件行为一致;
- `ip_set`、`hosts`、`redirect`、`ros_*`、`adguard_rule` 无行为变化;
- 格式化、clippy 与全量测试通过;
- 中英文文档同步说明普通规则与 `regexp:` 的差异。
