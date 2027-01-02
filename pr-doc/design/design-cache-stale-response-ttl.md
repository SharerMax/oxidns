# 设计:cache 插件新增 `stale_response_ttl` 配置 stale 回包 TTL

状态:已实现(`feat/cache-stale-response-ttl`,提交 `f5912289`),已推送至 `fork/feat/cache-stale-response-ttl`
需求来源:本地需求评估(无关联 issue):lazy cache 命中时的回包 TTL 无法配置,需与 `lazy_cache_ttl` 的保留时间语义解耦
基线:`origin/v1.8.0` @ `b1e27539`
范围:`src/plugin/executor/cache/mod.rs`;`webui/lib/plugin-definitions/{executor,docs}.ts`、`webui/lib/plugin-definitions-advanced.test.ts`、`webui/lib/i18n/locales/{zh-CN,en-US,ru-RU}/{docs,plugin-defined}.ts`;`website/docs/plugin-reference/executor/resolution.mdx`、`website/docs/performance.md` 及英文 i18n 副本
关联设计:`design-response-question-case-echo.md`(同样修改 `try_cache_hit`;其新增单测与本次改写的 `lazy_cache_hit_*` 单测相邻,两者都合入时测试模块可能出现邻近冲突,保留双方即可)

## 0. 背景与诉求

v1.8.0 的 lazy cache 语义(`src/plugin/executor/cache/mod.rs`):

| 环节 | v1.8.0 行为 |
|---|---|
| 开关 | `lazy_cache_ttl: Option<u32>` 一旦设置,即对"完整正响应"(`CompletePositive`)启用 lazy cache;负响应与 `IncompleteAlias` 不参与 |
| 条目保留 | `update_cache_entry` 与后台刷新写回:`expire_at = now + max(原始 TTL, lazy_cache_ttl) * 1000`;fresh 窗口仍为 `now + 原始 TTL * 1000` |
| stale 回包 TTL | `stale_reply_ttl()` 返回 `min(lazy_cache_ttl, item.ttl)` |
| stale 命中 | `fresh_until <= now < expire_at` 时返回 stale 回包,并由 `try_start_lazy_refresh` 触发后台刷新(同 key 去重,5 秒超时) |

**关键发现:stale 回包 TTL 实际上无法配置。**

- stale 窗口存在的充要条件是 `lazy_cache_ttl > 原始 TTL`;否则 `expire_at == fresh_until`,fresh 窗口结束后条目直接过期,不会产生 stale 命中。
- 因此凡能 stale 命中的条目都满足 `min(lazy_cache_ttl, item.ttl) == item.ttl`,stale 回包 TTL 恒等于条目原始 TTL。持久化恢复的条目同理:dump/load 只搬运 `ttl` 与 `remaining_ttl_ms`,`expire_at - fresh_until` 保持不变。
- 文档中"`lazy_cache_ttl` 决定 stale 回包 TTL"只对单测里手工构造的条目成立。

由此带来的问题:

1. 原始 TTL 越长的域名,stale 回包被客户端持有越久。例如原始 TTL 3600、`lazy_cache_ttl: 7200` 时,stale 回包会让客户端再缓存 1 小时,后台刷新得到的新答案迟迟无法到达客户端。
2. 与业界做法不一致:
   - RFC 8767 §4 要求 stale 应答中过期记录的 TTL 必须大于 0,推荐 30 秒;§6 提醒过短的 TTL 会让尊重 TTL 的客户端频繁重查。
   - Unbound 把这件事拆成两个选项:`serve-expired-ttl`(过期后保留多久,默认 86400)与 `serve-expired-reply-ttl`(stale 回包 TTL,默认 30)。
   - CoreDNS 的 `serve_stale` 则统一返回 TTL 0。
3. `CacheConfig.lazy_cache_ttl` 的 Rust 文档注释写的是"Optional override TTL for newly cached responses ... replaces computed positive/negative TTL",与实际行为不符。

诉求:

- 新增 `stale_response_ttl`,专门配置 lazy cache 命中时回包记录的 TTL;
- `lazy_cache_ttl` 专注于 lazy cache 条目的保留时间。

## 1. 核心决策

| 决策点 | 结论 | 理由 |
|---|---|---|
| stale 回包 TTL 的来源 | 新增 `stale_response_ttl: Option<u32>`,命中时从配置推导,不写入缓存条目 | 与保留时间解耦;重载后对新旧条目立即生效,持久化格式不变 |
| 默认值 | lazy cache 启用时默认 30 秒(`DEFAULT_STALE_RESPONSE_TTL`) | RFC 8767 §4 推荐值,与 Unbound `serve-expired-reply-ttl` 默认一致;接受对现有用户的行为变更,并在提交与 PR 中明确标注 |
| 是否按原始 TTL 裁剪 | 不裁剪,所有 stale 回包记录统一为该固定值 | "设多少客户端拿多少",与 Unbound 一致;裁剪会让短 TTL 记录回到 1~5 秒的 stale TTL,正是 RFC 8767 §6 警示的情形;且会重新引入与原始 TTL 的耦合 |
| `lazy_cache_ttl` 语义 | 不变:仍是开关,并决定保留时间 `max(原始 TTL, lazy_cache_ttl)` | 避免静默改变现有配置;加法语义(原始 TTL + lazy)留作独立改动 |
| 未设 `lazy_cache_ttl` 时 | 忽略 `stale_response_ttl`,在 `CacheFactory::build_cache` 记录一条带插件 tag 的 warning | 与同插件 `dump_interval` 缺 `dump_file` 时静默忽略的先例一致,再补一条告警避免"以为开了 stale 实际没开";不在 `validate_cache_config` 报错 |
| 告警位置 | `CacheFactory::build_cache` | `create` 与 `quick_setup` 两条路径共用;此处才有 tag;每个实例仅在启动/重载各触发一次;`validate_cache_config` 保持纯校验 |
| 取值校验 | `stale_response_ttl` 必须大于 0 | RFC 8767 要求大于 0;与其它 TTL 配置项一致 |
| 日志 | stale 命中的 debug 日志追加 `ttl=` 字段 | 便于核对实际回包 TTL;tracing 宏在未启用 DEBUG 时不求值格式化参数 |
| WebUI | 字段 `type: "number"`、`default: 30`、`advanced: true`;不做条件显示 | `ConfigField.visibleWhen` 仅支持 `equals`,无法表达"`lazy_cache_ttl` 已设置" |
| 用户文档 | 只说明"未配置 `lazy_cache_ttl` 时不生效",不提及 warning 日志 | 文档描述配置语义即可,日志属于实现细节 |
| 负响应 / IncompleteAlias | 不参与 | 保持 v1.8.0:仅完整正响应有 stale 窗口 |

**被拒方案**

- *把 `lazy_cache_ttl` 改为 stale 窗口时长(原始 TTL + lazy)*:Unbound `serve-expired-ttl` 式的加法语义能解决"长 TTL 域名没有 stale 窗口"的已知局限,但会静默改变现有配置的行为;应作为独立 PR 并在发布说明中注明。
- *未设置时保持旧行为 `min(lazy_cache_ttl, 原始 TTL)`*:完全向后兼容,但现有用户继续得到等于原始 TTL 的 stale 回包,问题依旧。最终选择默认 30,并在提交与 PR 中标注行为变更。
- *按原始 TTL 裁剪(`min`)*:重新引入与原始 TTL 的耦合;对短 TTL 记录会产生 RFC 8767 §6 警示的极小 stale TTL。
- *缺 `lazy_cache_ttl` 时配置校验报错*:第一版实现采用报错;评审决定改为忽略并记录 warning,与同插件既有先例一致,也避免模板化配置在开关 lazy cache 时被迫同时删两处。
- *把 stale 回包 TTL 持久化进缓存条目*:不必要;命中时读取配置即可,且修改配置后立即生效。
- *新增指标*:无需;现有 `cache_hit_total{kind="stale"}` 已覆盖 stale 命中统计。

## 2. 最终语义

| 配置项 | 职责 | 未设置时 |
|---|---|---|
| `lazy_cache_ttl` | 开启 lazy cache,决定条目保留时间 `max(原始 TTL, lazy_cache_ttl)`(语义不变) | 不开启 lazy cache |
| `stale_response_ttl` | stale 命中时写入回包所有记录(Answer / Authority / Additional)的 TTL,固定值 | `30` |

行为示例:

| 场景 | 配置与条目 | stale 回包 TTL |
|---|---|---|
| 默认 | `lazy_cache_ttl: 300`,原始 TTL 120,未设 `stale_response_ttl` | 30 |
| 覆盖 | 同上,`stale_response_ttl: 45` | 45 |
| 短 TTL 记录 | `lazy_cache_ttl: 300`,原始 TTL 10,未设 `stale_response_ttl` | 30(不按原始 TTL 裁剪) |
| 未开启 lazy cache | `lazy_cache_ttl` 未设,`stale_response_ttl: 30` | 不产生 stale 回包;启动/重载时记录 warning |
| 非法取值 | `stale_response_ttl: 0` | 配置校验失败 |
| fresh 命中 | 任意 | 剩余 fresh TTL(不变) |

行为细节:

- TTL 通过 `Message::clone_with_id_and_record_ttl` 统一写入 Answer / Authority / Additional;EDNS 与独立签名记录保持原样,与 fresh 命中路径一致。
- 仅影响 stale 命中的回包。fresh 命中(按剩余 TTL)、条目保留时间、后台刷新写回、持久化格式均不变。
- 未开启 `short_circuit` 时,stale 命中后执行链继续向下,下游产生的新响应仍不回写本缓存(由后台刷新负责更新),与 v1.8.0 相同。
- 原始 TTL 已不短于 `lazy_cache_ttl` 的条目仍没有 stale 窗口,这是 `lazy_cache_ttl` 既有语义,本次不改。

## 3. 架构与实现

### 3.1 配置与校验

`src/plugin/executor/cache/mod.rs`:

```rust
// Default TTL (seconds) written into the records of stale lazy cache replies.
const DEFAULT_STALE_RESPONSE_TTL: u32 = 30;

pub struct CacheConfig {
    /// Optional lazy cache retention (seconds) for complete positive responses.
    /// ...(同时修正了 v1.8.0 中错误的注释)
    lazy_cache_ttl: Option<u32>,

    /// Optional TTL (seconds) written into every record of a stale response.
    ///
    /// Ignored, with a warning, unless `lazy_cache_ttl` is set. Defaults to
    /// `DEFAULT_STALE_RESPONSE_TTL` and is not capped by the original TTL of
    /// the cached entry.
    stale_response_ttl: Option<u32>,
    ...
}
```

- `validate_cache_config` 只新增一条规则:`stale_response_ttl` 必须大于 0。
- `parse_cache_config`、`parse_cache_quick_setup` 的默认字面量以及测试中的 `default_test_config` 补上该字段。
- quick setup 仍只支持 `short_circuit`,不新增 token。

### 3.2 命中路径

```rust
#[inline]
fn stale_reply_ttl(&self) -> u32 {
    self.config
        .stale_response_ttl
        .unwrap_or(DEFAULT_STALE_RESPONSE_TTL)
}
```

`try_cache_hit` 的 stale 分支:

```rust
let reply_ttl = self.stale_reply_ttl();
let resp = Self::restore_cached_message(&item.value, context.request.id(), reply_ttl);
context.set_response(resp);

debug!(
    "cache hit: domain={}, type={:?}, class={:?}, do={}, cd={}, ecs={}, kind=stale, ttl={}",
    ..., reply_ttl
);
```

- `stale_reply_ttl` 不再需要 `item`,签名去掉参数;v1.8.0 的 `min(lazy_cache_ttl, item.ttl)` 计算整体移除。
- 热路径影响仅限 stale 分支的一次 `Option` 读取;非 lazy 配置不会进入该分支(`expire_at == fresh_until`,条目在 fresh 窗口结束时即被 `TtlCache` 判定过期)。
- `compute_expire_time`、`update_cache_entry` 与后台刷新写回逻辑未改动,`lazy_cache_ttl` 继续只决定保留时间。

### 3.3 告警

```rust
impl CacheFactory {
    fn build_cache(&self, tag: String, cache_config: CacheConfig) -> Result<UninitializedPlugin> {
        if cache_config.stale_response_ttl.is_some() && cache_config.lazy_cache_ttl.is_none() {
            warn!(
                plugin = %tag,
                "cache stale_response_ttl is ignored because lazy_cache_ttl is not set"
            );
        }
        ...
```

- 沿用本模块既有告警风格(`warn!(plugin = %tag, ...)`)。
- 每个实例在启动/重载时各触发一次,不在请求路径上。

### 3.4 测试

新增两个测试辅助函数:

- `insert_stale_entry(cache, domain, original_ttl)`:写入一个真实的 stale 条目(原始 TTL 在 1 秒前耗尽、保留窗口仍开放)。`domain` 是响应中使用的 FQDN,缓存 key 经 `normalize_domain_key` 归一化(去掉尾点)。第一版辅助函数直接用 FQDN 当 key,导致查不到条目,4 个新测试失败,已修正。
- `capture_warn_logs(action)`:用 `tracing_subscriber::fmt` + 自定义 `MakeWriter` 捕获 WARNING 级日志,与 `query_summary.rs` 的测试写法一致,用于断言告警是否产生。

| 用例 | 验证内容 |
|---|---|
| `lazy_cache_hit_returns_stale_response_with_default_stale_ttl` | 未设置时回包 TTL 为 `DEFAULT_STALE_RESPONSE_TTL`,请求 ID 正确回显,stale 指标计数(替代 v1.8.0 的 `lazy_cache_hit_returns_stale_response_with_lazy_ttl`) |
| `stale_response_ttl_overrides_stale_reply_ttl` | 设置 45 时回包 TTL 为 45 |
| `stale_response_ttl_is_not_capped_by_original_ttl` | 原始 TTL 10、设置 60 时回包 TTL 为 60 |
| `stale_response_ttl_does_not_affect_fresh_hit_or_retention` | 经 `update_cache_entry` 写入后:保留窗口仍为 `max(ttl, lazy) - ttl`,fresh 命中仍返回剩余 TTL |
| `stale_hit_through_executor_returns_configured_stale_ttl` | 经 `execute_with_next`(`short_circuit`)端到端返回 `ExecStep::Stop` 与配置的 TTL |
| `validate_config_rejects_zero_stale_response_ttl` | 0 被校验拒绝 |
| `validate_config_accepts_stale_response_ttl_without_lazy_cache_ttl` | 只设 `stale_response_ttl` 时校验通过 |
| `validate_config_accepts_stale_response_ttl_with_lazy_cache_ttl` | 两者都设时校验通过 |
| `stale_response_ttl_without_lazy_cache_ttl_is_ignored_with_warning` | `build_cache` 成功,且日志包含告警文本与插件 tag |
| `stale_response_ttl_with_lazy_cache_ttl_does_not_warn` | 两者都设时不产生告警 |
| `parse_cache_config_reads_stale_response_ttl` | YAML 中的字段可被正确解析 |

### 3.5 WebUI 与文档同步

| 位置 | 改动 |
|---|---|
| `webui/lib/plugin-definitions/executor.ts` | `lazy_cache_ttl` 之后新增 `stale_response_ttl`(`type: "number"`、`default: 30`、`advanced: true`) |
| `webui/lib/plugin-definitions-advanced.test.ts` | "高级字段清单"快照登记新字段(该测试要求新增的高级字段显式登记,否则失败) |
| `webui/lib/plugin-definitions/docs.ts`、`webui/lib/i18n/locales/{zh-CN,en-US,ru-RU}/docs.ts` | 新增字段文档;改写 `lazy_cache_ttl` 的说明,不再声称其决定 stale 回包 TTL |
| `webui/lib/i18n/locales/{zh-CN,en-US,ru-RU}/plugin-defined.ts` | 新增字段 label / description |
| `website/docs/plugin-reference/executor/resolution.mdx` 及英文副本 | 示例增加 `stale_response_ttl: 30`;新增配置项小节;改写 `lazy_cache_ttl` 说明 |
| `website/docs/performance.md` 及英文副本 | "过期缓存 / Serve stale responses" 建议补充 stale 回包 TTL 的说明 |

无需修改:`config*.yaml`、README、`tests/plugin_integration.rs`、cache 管理 API、发布说明(上游在发版时统一维护)。

注意:四个 `docs.ts` 在基线上本身不是 prettier 干净的(整文件运行 prettier 会无关地重排 `edns0opt` 段落),本次只手工编辑目标条目,未对整文件运行 prettier。

## 4. 兼容性与影响面

- **YAML 配置**:新字段可选,现有配置无需修改即可启动。
- **行为变更(需在 PR 与发布说明中标注)**:已启用 `lazy_cache_ttl` 的配置,其 stale 回包 TTL 从"条目原始 TTL"变为默认 30 秒。原始 TTL 大于 30 的记录,stale 回包被客户端持有的时间缩短;原始 TTL 小于 30 的记录则升高到 30(因不按原始 TTL 裁剪)。如需其它取值可显式配置 `stale_response_ttl`。
- **持久化**:dump 格式不变;stale 回包 TTL 不写入条目。配置回滚到旧二进制时,`CacheConfig` 未开启 `deny_unknown_fields`,该键被静默忽略,stale 回包 TTL 回到旧行为。
- **API / 指标**:cache 条目列表中的 `ttl` 仍为条目原始 TTL,`remaining_ttl` 仍指向 `expire_at`;无新增指标或标签。
- **热路径**:仅 stale 分支增加一次 `Option` 读取;fresh 命中、未命中与写回路径无变化。
- **特性与平台**:无 feature 或 cfg 变化,`minimal` bundle 不受影响。
- **关闭/重载顺序**:无变化;告警只在插件构建阶段产生。

## 5. 测试与验证

验证命令与结果(在 `feat/cache-stale-response-ttl` 上):

| 命令 | 结果 |
|---|---|
| `cargo +nightly fmt --all --check` | 通过 |
| `cargo +nightly clippy --all-targets --all-features -- -D warnings` | 通过(仅既有 `Cargo.toml` `tar` unused dependency manifest 警告) |
| `cargo test` | lib 1382 passed / 0 failed / 4 ignored;feature_gating 5 passed;plugin_integration 118 passed |
| `pnpm typecheck`、`pnpm lint`(webui) | 通过 |
| `pnpm test`(webui) | 28 个文件 / 282 个用例通过 |
| `node scripts/check-content.mjs`(website) | 通过 |
| `pnpm build`(webui)、`docusaurus build`(website) | 未运行 |

说明:本机未安装 `just`,`just check` 按 `justfile` 中的三条命令逐条手动执行。

## 6. 验收标准

- 未设置 `stale_response_ttl` 时,lazy cache 的 stale 回包 TTL 为 30;
- 显式设置时所有 stale 回包记录使用该值,且不按条目原始 TTL 裁剪;
- fresh 命中仍返回剩余 TTL,条目保留时间与后台刷新行为不变;
- `stale_response_ttl` 为 0 时配置校验失败;未配置 `lazy_cache_ttl` 时被忽略并记录一条 warning;
- 持久化格式、cache 管理 API 与指标无变化;
- 格式化、clippy 与全量测试通过,WebUI typecheck / lint / test 通过;
- 中英文文档与 WebUI 定义、三语资源同步,且文档中不再声称 `lazy_cache_ttl` 决定 stale 回包 TTL。
