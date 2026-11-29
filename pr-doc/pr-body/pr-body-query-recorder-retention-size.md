# PR:feat(query-recorder): support retention_size record-count limit

**目标分支**:svenshi/oxidns `v1.8.0`(issue #446 所在里程碑)
**来源分支**:SharerMax/oxidns `feat/query-recorder-retention-size`(7 个提交,基于 `upstream/v1.8.0` @ `31a011af`)
**创建命令**:

```bash
gh pr create \
  --repo svenshi/oxidns \
  --head SharerMax:feat/query-recorder-retention-size \
  --base v1.8.0 \
  --title "feat(query-recorder): support retention_size record-count limit" \
  --body-file pr-doc/pr-body/pr-body-query-recorder-retention-size.md
```

---

## 摘要

实现 #446:为 `query_recorder` 新增可选配置 `retention_size`(records 表最大持久化条数),与 `retention_days` 构成双阈值,**任一超限即触发清理**。

问题:OpenWrt 等内存/闪存受限设备上,`retention_days` 下限锁死 1 天(实测 200+ MB),清理周期最细 1 小时(峰值仍有一个小时的写入量)。用户目前只能每天手动清空、调试时临时启用。

方案要点:

1. **双阈值保留**——周期清理扩展为先按时间过期(`created_at_ms < cutoff`,现状),再按条数裁剪(重算 `COUNT(*)`,删除最旧超额,保留最新);
2. **writer 线程内联强制**——每次实际写入后检查条数,超限立即开始裁剪(单次至多一个删除批次;大超额随写入逐步收敛,一次性收敛与空间回收由周期清理兜底;空 flush 与空闲周期唤醒跳过,空闲实例零 COUNT),使小上限成为与流量速率无关的**硬上界**;`retention_size` 缺省 = 不限制,旧行为逐字节不变;
3. **可观测性**——空间回收日志拆分 `deleted_expired` / `deleted_overflow`,受限设备可确认哪个阈值在生效。

## 合入基线

分支从 `upstream/v1.8.0`(`31a011af`)直接切出。基线在最新 nightly 的 `fmt --check` 下有两个文件的注释换行漂移(`pool/reuse.rs`、`matcher/edns0opt.rs`,与本特性无关),已通过合并既有分支 `fix/v1.8.0-fmt`(提交 `4abc93db`)解决,保持 fmt 门禁绿色;该提交内容与本分支 nightly fmt 产物逐字节一致。若 reviewer 希望本 PR 不含 fmt 修正,可将该 merge 拆出另行处理。

## 提交

| 提交(本分支) | 内容 |
|---|---|
| `90ae9ef2` | Merge branch 'fix/v1.8.0-fmt'(第二父 `4abc93db` style: fix rustfmt drift on v1.8.0 baseline) |
| `6f814963` | feat(query-recorder): support retention_size record-count limit |
| `80498d8d` | docs(query-recorder): document retention_size in webui and website |
| `e154dc81` | perf(query-recorder): skip size-limit check on empty flushes |
| `8cd6c86b` | feat(query-recorder): show retention_size in plugin detail summary |
| `8dbab8b7` | docs(query-recorder): clarify retention_size convergence wording |
| `147228fb` | docs(query-recorder): recommend tmpfs for storage-constrained devices |

## 变更明细

**Rust**(`src/plugin/executor/query_recorder/`):

- `model.rs`:`QueryRecorderConfig` / `ResolvedRecorderConfig` 新增 `retention_size: Option<u64>`;
- `mod.rs`:`resolve_config` 解析并校验(`Some(0)` 报错"at least 1");周期任务闭包构造 `CleanupPolicy { cutoff_ms(触发时计算), max_records }` 调用 `cleanup`;
- `backend.rs`:新增 `CleanupPolicy`;`WriterCommand::Cleanup` 携带 policy;`WriterThreadContext.retention_size` 透传 writer 线程;`RecorderBackend::cleanup(policy)`;`log_space_reclaim` 增加 `deleted_expired` / `deleted_overflow`(manual 路径填 0);
- `store.rs`:
  - 新增 `CleanupScope::{OlderThan(i64), Oldest(usize), All}`,`delete_batch` 统一按 `created_at_ms,id` 升序选批(`Oldest` 内部限幅 `min(n, CLEANUP_BATCH_SIZE)`),同一事务内回收孤儿字典;
  - `run_cleanup` 双阶段:时间循环 → 条数循环(每轮重算 COUNT 自校准)→ 既有空间回收不变;
  - 新增 `enforce_size_limit`:挂钩 `flush_pending_coordinated` 末尾,仅在实际写入记录的 flush 后执行(空 flush / 空闲 Timeout 跳过,条数只随写入增长;flush 守卫分块释放后再取 `write_access`,无死锁);超限删除一批 + `wal_checkpoint(PASSIVE)`(忽略结果);失败仅 `warn!`,不中断 writer;`retention_size: None` 时零开销;
  - `flush_pending_coordinated` 改收 `&WriterThreadContext`(参数数控制,避免 clippy `too_many_arguments`);
  - 新增 `record_count` / `excess_records`(i64→usize 饱和钳制)辅助。
- `api.rs` / `tests.rs` / `v2_tests.rs`:既有构造点补 `retention_size: None`,`cleanup(i64::MAX)` 调用点迁移到 `CleanupPolicy`;新增 5 个用例(见测试)。

**WebUI**(`webui/`):

- `lib/plugin-definitions/executor.ts`:`query_recorder` configSchema 在 `retention_days` 后新增 `retention_size`(number,非必填,无 default,`example: "1000"`);
- `lib/plugin-definitions/docs.ts` + `lib/i18n/locales/{zh-CN,en-US}/{docs,plugin-defined}.ts`:字段 label / description / docs 串(含 i18n 覆盖审计要求的 example 条目)。
- `components/plugins/kinds/query-recorder.tsx` + `lib/i18n/keys.ts` + `locales/{zh-CN,en-US}/webui.ts`:详情页摘要新增"保留条数"项;缺省渲染显式的"不限制/No limit"占位(缺省 = 无上限,不是运行时默认值,不复用"默认值"标签)。

**Website**(`website/`):

- `docs/plugin-reference/executor/observability.mdx` 与英文 i18n 副本:配置示例、`#### retention_size` 小节(生效时机、`retention_size: 1` 近似"仅内存 tail"用法)、行为说明(大库收缩等待周期清理、写入放大);
- `docs/scenarios.md` 与英文副本:recorder 示例补充 `retention_size: 1000`。
- 行为说明(中英)新增存储受限设备建议:`path` 指向内存盘(tmpfs,通常是 `/tmp`)实现零闪存写入、重启即清,配合较小 `retention_size` 约束常驻内存,调试结束后停用插件。

## 影响面

- **配置与 WebUI**:新增可选 `args.retention_size`(缺省不限制,`0` 启动报错);WebUI 表单与 locale 同步;**默认配置行为逐字节不变**;无 schema/`SCHEMA_VERSION`/meta 变更,无 quick_setup 变化。
- **协议语义**:无 DNS 协议行为变化。
- **热路径**:`DnsContext` 请求路径零改动,`enqueue` 逻辑不变;全部新增逻辑位于后台 writer 线程与周期任务;`retention_size` 缺省时 writer 零新增开销。
- **磁盘行为**:启用后稳态占用 ≈ `retention_size` 条对应记录量;在大库上启用时文件收缩仍需等待下一次周期清理的 incremental vacuum;稳态删除与写入的磁盘操作量相当(环形缓冲固有代价,文档明示)。`retention_size` 是条数约束,不是字节预算。
- **统计/历史 API**:小上限下历史与统计覆盖随之减小,属预期(受限设备以 SSE 实时流为主);`memory_tail` 与磁盘阈值完全独立,回放体验不变。
- **跨平台**:纯 SQLite/线程逻辑,无平台分支代码。

## 测试

| 命令 | 结果 |
|------|------|
| `cargo test` | 1431 passed / 0 failed / 4 ignored(lib 1310、feature_gating 5、plugin_integration 116) |
| `cargo +nightly clippy --all-targets --all-features -- -D warnings` | 通过 |
| `cargo +nightly fmt --all --check` | 通过(含合入的 `fix/v1.8.0-fmt`) |
| `pnpm vitest run`(webui 全量) | 273 passed / 0 failed(27 文件,含 i18n 覆盖审计) |
| `pnpm typecheck` / `pnpm lint`(webui) | 通过 |

新增用例:

| 用例 | 位置 |
|---|---|
| `count_retention_scope_deletes_oldest_records` | `store/v2_tests.rs` |
| `size_retention_cleanup_trims_to_limit_and_keeps_newest` | `store/v2_tests.rs` |
| `size_and_time_thresholds_combine_in_one_cleanup_pass` | `store/v2_tests.rs` |
| `test_query_recorder_retention_size_enforced_after_flush` | `tests.rs` |
| `test_resolve_config_rejects_zero_retention_size` | `tests.rs` |

> 门禁说明:`rust-ci` / `docs-ci` / `webui-ci` 的 `push`/`pull_request` 均只覆盖 `main` 与 `release/*`,目标是 `v1.8.0` 的 PR 不会触发任何工作流,以上门禁全部本地执行。`cargo::unused_dependencies` 对 `tar` 的 warning 为 v1.8.0 基线既有问题。

## 关联

- Closes: #446(方案与维护者在 issue 中的确认一致:新增 `retention_size` 与 `retention_days` 配合,任一阈值触发清理)
- 设计文档:`pr-doc/design/design-query-recorder-retention-size.md`(`learning-doc` 分支),含与 `design-query-recorder-storage-budget.md` 的决策差异论证(内联强制反转早期"仅周期清理"决策)、被拒方案(含实现期否决的滞回方案)、行为矩阵与回退说明。
