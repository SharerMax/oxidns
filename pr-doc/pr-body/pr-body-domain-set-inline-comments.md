# PR:feat(domain_set): support inline comments in domain rule files

**目标分支**:svenshi/oxidns `v1.8.0`
**来源分支**:SharerMax/oxidns `feat/domain-set-inline-comments`(1 个提交,基于 `origin/v1.8.0` @ `44ad7914`)
**关联 Issue**:[#495](https://github.com/svenshi/oxidns/issues/495)
**设计记录**:`learning-doc` 分支 `pr-doc/design/design-domain-set-inline-comments.md`
**创建命令**:

```bash
gh pr create \
  --repo svenshi/oxidns \
  --head SharerMax:feat/domain-set-inline-comments \
  --base v1.8.0 \
  --title "feat(domain_set): support inline comments in domain rule files" \
  --body-file pr-doc/pr-body/pr-body-domain-set-inline-comments.md
```

## 摘要

修复 #495:`domain_set` 的规则文件此前只忽略整行注释(`#` 开头),规则后的行内注释会被当成规则内容的一部分。由于域名规则加载不校验空格或 `#`,这些规则会静默写入 matcher 却永远无法命中。

本 PR 让域规则文本支持行内 `#` 注释,并按规则类型区分处理:

- 裸域名、`full:`、`domain:`、`keyword:`:第一个 `#` 起视为行内注释并截断;
- `regexp:`:**不截断 `#`**,整行保持原有正则语义(`#` 可能属于 `[^#]`、字符类或 `(?x)` 注释等合法正则语法);regexp 规则说明应放在独立注释行。

同时把同一套处理接入 `domain_set`、`qname`/`cname` 的 `&file` 规则文件与 `dynamic_domain_set` 规则文件,统一修复同类入口。

## 行为示例

| 输入 | 解析结果 |
|---|---|
| `domain:sp1.example.com # ascii note` | `domain:sp1.example.com` |
| `domain:sp2.example.com   # two spaces` | `domain:sp2.example.com` |
| `domain:sp3.example.com#nospace` | `domain:sp3.example.com` |
| `domain:sp4.example.com # 中文注释` | `domain:sp4.example.com` |
| `domain:sp5.example.com #` | `domain:sp5.example.com` |
| `full:sp6.example.com # full ascii` | `full:sp6.example.com` |
| `domain:sp7.example.com\t# tab` | `domain:sp7.example.com` |
| `domain:foo#bar` | `domain:foo` |
| `regexp:^[^#]+\.example\.com$` | 保持完整正则 |

整行注释和空行继续按原有逻辑跳过;`regexp:` 行尾 ` # note` 仍属于正则内容(与 v1.8.0 行为一致),regexp 注释需单独成行。`domain:# note` 这类截断后为空的规则仍走既有空表达式错误路径。

## 实现

- `src/core/rule_matcher/domain.rs`、`src/core/rule_matcher/mod.rs`:
  - 新增并导出 `strip_domain_rule_inline_comment(raw: &str) -> &str`;
  - 复用 `split_domain_rule_expression` 判断规则类型;`regexp:` 原样返回,其余规则在第一个 `#` 处截断并 `trim_end`;
  - 新增单测覆盖两类规则语义。
- `src/plugin/provider/domain_set.rs`:
  - `build_local_snapshot()` 在过滤空行/整行注释后应用 helper,空结果跳过,`local_rules` 仅在有效规则时计数;错误继续携带 `line.location()`;
  - 新增测试通过临时文件和 `exps` 走实际 snapshot 构建路径,覆盖 issue 中全部行内注释形态、`domain:foo#bar`、`regexp:` 中 `#` 与 `[^#]` 保留。
- `src/plugin/matcher/rules/sources.rs`:
  - `parse_domain_rules_and_set_tags()` 应用同一 helper,覆盖 `qname`/`cname` 的 `&file`;
  - 新增文件加载测试。
- `src/plugin/provider/dynamic_domain_set/storage.rs`、`tests.rs`:
  - `read_rule_file()` 在 `canonicalize_rule()` 前应用 helper,空结果跳过;
  - 新增规则文件行内注释测试并验证 `regexp:` 不被截断。
- 文档(中英文同步):
  - `website/docs/plugin-reference/provider/domain.mdx` 及英文 i18n:补充 `domain_set.exps/files` 与 `dynamic_domain_set` 文件格式的行内注释说明;
  - `website/docs/plugin-reference/matcher/{request,response}.mdx` 及英文 i18n:补充 `qname`/`cname` 文件引用的行内注释说明。

## 影响面

- **配置 / API schema**:无变化;不新增字段,无需迁移。
- **DNS 协议 / 热路径**:无协议行为变化;所有处理只在初始化/reload 的规则加载阶段执行,请求匹配路径零改动。
- **兼容性**:
  - `domain:foo#bar` 此前会插入永不命中的 `foo#bar` 规则,现在解析为 `domain:foo`,属预期修复;
  - `regexp:` 行为与 v1.8.0 保持一致,含 `#` 的合法正则不会被破坏;
  - `ip_set`(已按任意 `#` 截断)、`hosts`、`redirect`、`ros_route`、`ros_address_list`、`adguard_rule` 行为均不变;
  - matcher 内联配置 `rules` 的空白分词逻辑不变,本次支持范围是整行输入(`domain_set.exps`)与 `&file` 规则文件。
- **遗留事项**:`full/domain/keyword` 中残留的非法内容(如 `domain:foo bar`)仍未校验报错,属既有行为;可在后续独立 PR 中增加带 `file '...', line N` 上下文的校验。

## 测试与校验

| 命令 | 结果 |
|---|---|
| `cargo +nightly fmt --all --check` | 通过 |
| `cargo +nightly clippy --all-targets --all-features -- -D warnings` | 通过(仅既有 `Cargo.toml` `tar` unused dependency manifest 警告) |
| `cargo test` | lib 1353 passed / 0 failed / 4 ignored;feature_gating 5 passed;plugin_integration 117 passed |

新增测试:

| 用例 | 位置 |
|---|---|
| `test_strip_domain_rule_inline_comment_by_rule_kind` | `src/core/rule_matcher/domain.rs` |
| `test_strip_domain_rule_inline_comment_preserves_regexp` | `src/core/rule_matcher/domain.rs` |
| `test_domain_set_inline_comments_and_regexp_preservation` | `src/plugin/provider/domain_set.rs` |
| `file_domain_rules_support_inline_comments` | `src/plugin/matcher/rules/sources.rs` |
| `read_file_strips_inline_comments_and_preserves_regexp` | `src/plugin/provider/dynamic_domain_set/tests.rs` |

## 提交

| 提交(本分支) | 内容 |
|---|---|
| `f44d6b33` | feat(domain_set): support inline comments in domain rule files(含单测与中英文文档) |

## 关联

- Closes: #495
- 设计文档:`pr-doc/design/design-domain-set-inline-comments.md`(`learning-doc` 分支)
