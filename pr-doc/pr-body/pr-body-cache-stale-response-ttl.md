# PR:feat(cache): add stale_response_ttl for stale lazy cache replies

**目标分支**:svenshi/oxidns `v1.8.0`
**来源分支**:SharerMax/oxidns `feat/cache-stale-response-ttl`(1 个提交,基于 `origin/v1.8.0` @ `b1e27539`)
**关联 Issue**:无
**设计记录**:`learning-doc` 分支 `pr-doc/design/design-cache-stale-response-ttl.md`
**创建命令**:

```bash
gh pr create \
  --repo svenshi/oxidns \
  --head SharerMax:feat/cache-stale-response-ttl \
  --base v1.8.0 \
  --title "feat(cache): add stale_response_ttl for stale lazy cache replies" \
  --body-file pr-doc/pr-body/pr-body-cache-stale-response-ttl.md
```

## 摘要

cache 插件开启 lazy cache 后,stale 回包的 TTL 目前硬编码为 `min(lazy_cache_ttl, 条目原始 TTL)`。能发生 stale 命中的条目必然满足 `lazy_cache_ttl > 原始 TTL`,所以该值恒等于条目原始 TTL:`lazy_cache_ttl` 控制不了它,也没有任何配置能控制它。

本 PR 新增可选配置 `stale_response_ttl`,专门决定 stale 回包记录的 TTL;`lazy_cache_ttl` 继续只负责开启 lazy cache 与条目保留时间:

- lazy cache 启用时,`stale_response_ttl` 默认 **30 秒**(RFC 8767 §4 推荐值,与 Unbound `serve-expired-reply-ttl` 默认一致);
- 设置后 stale 回包的所有记录(Answer / Authority / Additional)统一使用该 TTL,不按条目原始 TTL 裁剪;
- 必须大于 0;未配置 `lazy_cache_ttl` 时该配置不生效。

## 行为示例

| 场景 | 配置与条目 | stale 回包 TTL(v1.8.0 → 本 PR) |
|---|---|---|
| 默认 | `lazy_cache_ttl: 300`,原始 TTL 120,未设 `stale_response_ttl` | 120 → 30 |
| 覆盖 | 同上,`stale_response_ttl: 45` | 120 → 45 |
| 短 TTL 记录 | `lazy_cache_ttl: 300`,原始 TTL 10,未设 `stale_response_ttl` | 10 → 30 |
| 未开启 lazy cache | `lazy_cache_ttl` 未设,`stale_response_ttl: 30` | 不产生 stale 回包(配置生效,记录一条 warning) |
| 非法取值 | `stale_response_ttl: 0` | — → 配置校验失败 |
| fresh 命中 | 任意 | 剩余 fresh TTL(不变) |
| 条目保留时间 | 任意 | `max(原始 TTL, lazy_cache_ttl)`(不变) |

## 实现

- `src/plugin/executor/cache/mod.rs`:
  - 新增常量 `DEFAULT_STALE_RESPONSE_TTL = 30` 与 `CacheConfig.stale_response_ttl: Option<u32>`;
  - `stale_reply_ttl()` 改为 `stale_response_ttl.unwrap_or(DEFAULT_STALE_RESPONSE_TTL)`,移除 `min(lazy_cache_ttl, item.ttl)` 计算;
  - `validate_cache_config` 新增"必须大于 0"校验;
  - `CacheFactory::build_cache` 在只设置了 `stale_response_ttl` 时记录一条带插件 tag 的 warning(每个实例启动/重载各一次,`create` 与 `quick_setup` 共用);
  - stale 命中的 debug 日志追加 `ttl=` 字段;
  - 修正 `lazy_cache_ttl` 字段与实际行为不符的 Rust 文档注释。
- WebUI:
  - `webui/lib/plugin-definitions/executor.ts`:新增字段(`type: "number"`、`default: 30`、`advanced: true`);
  - `webui/lib/plugin-definitions-advanced.test.ts`:高级字段清单快照登记新字段;
  - `webui/lib/plugin-definitions/docs.ts` 与 `webui/lib/i18n/locales/{zh-CN,en-US,ru-RU}/{docs,plugin-defined}.ts`:新增字段文档与标签,并改写 `lazy_cache_ttl` 的说明。
- 文档(中英文同步):
  - `website/docs/plugin-reference/executor/resolution.mdx` 及英文 i18n:示例增加 `stale_response_ttl: 30`,新增配置项小节,改写 `lazy_cache_ttl` 说明(不再声称其决定 stale 回包 TTL);
  - `website/docs/performance.md` 及英文 i18n:补充 stale 回包 TTL 的说明。

## 影响面

- **配置 schema**:新增可选字段 `stale_response_ttl`,现有配置无需修改即可启动。
- **行为变更(请留意)**:已启用 `lazy_cache_ttl` 的配置,其 stale 回包 TTL 从"条目原始 TTL"变为默认 30 秒。原始 TTL 大于 30 的记录,stale 回包被客户端持有的时间缩短;原始 TTL 小于 30 的记录则升高到 30(不按原始 TTL 裁剪)。需要其它取值可显式配置 `stale_response_ttl`。建议在发布说明中注明。
- **DNS 协议 / 热路径**:仅 stale 命中的回包 TTL 发生变化;fresh 命中、条目保留时间、后台刷新写回不变。热路径只在 stale 分支增加一次 `Option` 读取。
- **持久化 / API / 指标**:dump 格式不变(stale 回包 TTL 不写入条目);cache 管理 API 与指标无变化。
- **兼容性**:`CacheConfig` 未开启 `deny_unknown_fields`,配置回滚到旧二进制时该键被静默忽略,stale 回包 TTL 回到旧行为。
- **特性与平台**:无 feature 或 cfg 变化,`minimal` bundle 不受影响。

## 测试与校验

| 命令 | 结果 |
|---|---|
| `cargo +nightly fmt --all --check` | 通过 |
| `cargo +nightly clippy --all-targets --all-features -- -D warnings` | 通过(仅既有 `Cargo.toml` `tar` unused dependency manifest 警告) |
| `cargo test` | lib 1382 passed / 0 failed / 4 ignored;feature_gating 5 passed;plugin_integration 118 passed |
| `pnpm typecheck`、`pnpm lint`(webui) | 通过 |
| `pnpm test`(webui) | 28 个文件 / 282 个用例通过 |
| `node scripts/check-content.mjs`(website) | 通过 |

新增测试(均在 `src/plugin/executor/cache/mod.rs`):

| 用例 | 验证内容 |
|---|---|
| `lazy_cache_hit_returns_stale_response_with_default_stale_ttl` | 未设置时回包 TTL 为 30 |
| `stale_response_ttl_overrides_stale_reply_ttl` | 设置 45 时回包 TTL 为 45 |
| `stale_response_ttl_is_not_capped_by_original_ttl` | 原始 TTL 10、设置 60 时回包 TTL 为 60 |
| `stale_response_ttl_does_not_affect_fresh_hit_or_retention` | fresh 命中仍返回剩余 TTL,保留窗口不变 |
| `stale_hit_through_executor_returns_configured_stale_ttl` | 经 `execute_with_next` 端到端返回配置的 TTL |
| `validate_config_rejects_zero_stale_response_ttl` | 0 被校验拒绝 |
| `validate_config_accepts_stale_response_ttl_without_lazy_cache_ttl` | 只设 `stale_response_ttl` 时校验通过 |
| `validate_config_accepts_stale_response_ttl_with_lazy_cache_ttl` | 两者都设时校验通过 |
| `stale_response_ttl_without_lazy_cache_ttl_is_ignored_with_warning` | 只设时构建成功并记录 warning |
| `stale_response_ttl_with_lazy_cache_ttl_does_not_warn` | 两者都设时不记录 warning |
| `parse_cache_config_reads_stale_response_ttl` | YAML 字段可被正确解析 |

## 提交

| 提交(本分支) | 内容 |
|---|---|
| `f5912289` | feat(cache): add stale_response_ttl for stale lazy cache replies(含单测、WebUI 定义与三语资源、中英文文档) |

## 关联

- 设计文档:`pr-doc/design/design-cache-stale-response-ttl.md`(`learning-doc` 分支)
- 参考:RFC 8767 §4(stale 应答中过期记录的 TTL 必须大于 0,推荐 30 秒);Unbound `serve-expired-reply-ttl`
