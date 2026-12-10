# PR:feat(query-recorder): support retention_size record-count limit

**目标分支**:svenshi/oxidns `v1.8.0`(issue #446 所在里程碑)
**来源分支**:SharerMax/oxidns `feat/query-recorder-retention-size`(基于 `upstream/v1.8.0`,已合并 `origin/v1.8.0` @ `1f857410`;含 id 单调、tail 详情、大批次、性能与并发评审修复)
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

1. **双阈值保留**——周期清理扩展为先按时间过期(`created_at_ms < cutoff`,现状),再按条数裁剪(读取 maintained `meta.record_count`,删除最旧超额,保留最新);
2. **writer 线程内联强制**——每次实际写入后检查条数,超限立即裁剪;删除批次数按本批实际写入条数计算(`ceil(wrote_records / 1000)`),即使 `batch_size > 1000` 也在每次写入后收敛到上限,空间回收仍由周期清理兜底;空 flush 与空闲周期唤醒跳过,空闲实例零查询。小上限成为与流量速率无关的**硬上界**;`retention_size` 缺省 = 不限制,不新增条数清理,不影响其他修复;
3. **可观测性**——空间回收日志拆分 `deleted_expired` / `deleted_overflow`,受限设备可确认哪个阈值在生效;
4. **record id 单调不复用**——用既有 `meta` 表记录 `last_record_id`,显式分配 `records.id`,等价于应用层 `AUTOINCREMENT` 高水位;count-based eviction / expiry / clear 删除当前 max id 后不再复用 id,保护 SSE/tail/WebUI 的 id 语义;
5. **tail 详情回退**——`GET /records/{id}` 在 SQLite miss 时回退到 in-memory tail,使 `retention_size: 1` 下被驱逐但仍 live/replayed 可见的记录仍能打开详情;
6. **可扩展到大 cap**——不用 `COUNT(*)`,不 `OFFSET retention_size`,不 `NOT IN`.materialize retained ID 集合；持久化 `record_count`,`Oldest(min(excess,1000))`.每批只处理 bounded overflow;`DELETE ... RETURNING`.减少逐行删除。每批 `write_access`.排除 reader,保护多段 SELECT + shared dictionary;批间释放。Reader 连接不再重复设置 `journal_mode` / `synchronous`,仍 `query_only`.核心不吃 `retention_size`.大小。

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
| `e1a99d80` | fix(query-recorder): preserve unique record ids across eviction |
| `12c8286e` | fix(query-recorder): resolve details for tail-retained records |
| `cbf66fb2` | fix(query-recorder): enforce retention cap for large batches(含中英文档同步) |
| `20513393` | perf(query-recorder): release locks between retention delete batches |
| `bf5012fd` | perf(query-recorder): trim records without COUNT(*) scans(KeepNewest 中间态,后由 `31bc9019`.取代) |
| `baff82c9` | perf(query-recorder): delete retention batches with RETURNING |
| `5cec2c4f` | perf(query-recorder): trim reader connection pragmas |
| `f7ab3a16` | Merge upstream v1.8.0 into `feat/query-recorder-retention-size` |
| `4596be78` | fix(query-recorder): exclude readers from inline eviction |
| `31bc9019` | perf(query-recorder): maintain count for bounded retention(最终 `record_count` + `Oldest`) |

## 变更明细

**Rust**(`src/plugin/executor/query_recorder/`):

- `model.rs`:`QueryRecorderConfig` / `ResolvedRecorderConfig` 新增 `retention_size: Option<u64>`;
- `mod.rs`:`resolve_config` 解析并校验(`Some(0)` 报错"at least 1");周期任务闭包构造 `CleanupPolicy { cutoff_ms(触发时计算), max_records }` 调用 `cleanup`;
- `backend.rs`:新增 `CleanupPolicy`;`WriterCommand::Cleanup` 携带 policy;`WriterThreadContext.retention_size` 透传 writer 线程;`RecorderBackend::cleanup(policy)`;`log_space_reclaim` 增加 `deleted_expired` / `deleted_overflow`(manual 路径填 0);
- `store.rs`:
  - `CleanupScope::{OlderThan(i64), Oldest(usize), All}`,`delete_batch`.统一按 `created_at_ms,id`.升序选批；`Oldest`.内部 `batch_limit = min(n, CLEANUP_BATCH_SIZE=1000)`;单条 `DELETE ... RETURNING`.拿 id 给孤儿字典 `NOT EXISTS`.回收；同一事务内 `meta.record_count -= returned_rows`.
  - `run_cleanup` 双阶段:时间循环 → 条数循环(每轮读 `record_count`,`excess`.→ `Oldest(excess)`,`delete_batch`.同事务扣减;`excess==0`.或无进展终止)→ 既有空间回收不变;
  - 新增 `enforce_size_limit`:挂钩 `flush_pending_coordinated` 末尾,仅在实际写入记录的 flush 后执行(空 flush / 空闲 Timeout 跳过;flush 守卫分块释放后再取 `write_access`,无死锁);`record_count`.O(1),无超额不取写锁,最多 `ceil(wrote_records / 1000)`.个有界删除批次,每批 `write_access`.排除 reader,批间释放,有删除才 `wal_checkpoint(PASSIVE)`;失败仅 `warn!`,不中断 writer;`retention_size: None`.时 inline retention check 零开销;`record_count`.基础维护仍在;
  - `load_record_detail`:SQLite miss 时回退到 per-tag in-memory tail(按 id 查找完整 `RecordDetail`,含 steps);SQLite 有行时仍以 DB 为真源;
  - `flush_pending_coordinated`.收 `&WriterThreadContext`,并传入 `wrote_records`;
  - `record_count`.helpers:`read_record_count_key`,`load_record_count`,`adjust_record_count`,`ensure_record_count`,`excess_records`.repair 做一次 `COUNT(*)`.仅处理 legacy / missing / corrupted / invalid `meta.record_count`,不是每次 `COUNT(*)`.
  - `run_writer_thread`.启动 `ensure_record_count`;reader 连接精简 `journal_mode` / `synchronous`,保留 `query_only` + `foreign_keys` + 低内存。
- `persistence.rs`:`insert_batch`.用 per-tag `meta.last_record_id` + `MAX(records.id)`.高水位,`checked_add(1)`.显式写入 `records.id`,同事务 upsert `last_record_id`,`record_count += inserted`;空 batch.提前返回。
- `api.rs` / `tests.rs` / `v2_tests.rs`:既有构造点补 `retention_size: None`,`cleanup(i64::MAX)` 调用点迁移到 `CleanupPolicy`;新增 8 个用例(见测试)。

**WebUI**(`webui/`):

- `lib/plugin-definitions/executor.ts`:`query_recorder` configSchema 在 `retention_days` 后新增 `retention_size`(number,非必填,无 default,`example: "1000"`);
- `lib/plugin-definitions/docs.ts` + `lib/i18n/locales/{zh-CN,en-US}/{docs,plugin-defined}.ts`:字段 label / description / docs 串(含 i18n 覆盖审计要求的 example 条目)。
- `components/plugins/kinds/query-recorder.tsx` + `lib/i18n/keys.ts` + `locales/{zh-CN,en-US}/webui.ts`:详情页摘要新增"保留条数"项;缺省渲染显式的"不限制/No limit"占位(缺省 = 无上限,不是运行时默认值,不复用"默认值"标签)。

**Website**(`website/`):

- `docs/plugin-reference/executor/observability.mdx` 与英文 i18n 副本:配置示例、`#### retention_size` 小节(生效时机、`retention_size: 1` 近似"仅内存 tail"用法)、行为说明(大库收缩等待周期清理、写入放大);评审后更正生效时机为"按实际写入条数执行有界删除批次,即使 `batch_size > 1000` 也在每次写入后收敛";
- `docs/scenarios.md` 与英文副本:recorder 示例补充 `retention_size: 1000`。
- 行为说明(中英)新增存储受限设备建议:`path` 指向内存盘(tmpfs,通常是 `/tmp`)实现零闪存写入、重启即清,配合较小 `retention_size` 约束常驻内存,调试结束后停用插件。

## 影响面

- **配置与 WebUI**:新增可选 `args.retention_size`(缺省不限制,`0` 启动报错);WebUI 表单与 locale 同步;**不新增条数上限**,不改变 `retention_days`.基础语义；无表结构/`SCHEMA_VERSION` 变更;既有 `meta` 表新增持久化 key `last_record_id`(id 高水位)+ `record_count`(records 条数),无 quick_setup 变化。
- **协议语义**:无 DNS 协议行为变化。
- **热路径**:`DnsContext` 请求路径零改动,`enqueue` 逻辑不变;新增逻辑位于后台 writer / API read 路径；`retention_size`.缺省时只跳过 inline 条数清理,`record_count`.基础维护与其它修复仍在。
- **磁盘行为**:启用后每次写入批次后稳态占用 ≈ `retention_size` 条对应记录量,即使 `batch_size > 1000`;在大库上启用时文件收缩仍需等待下一次周期清理的 incremental vacuum;稳态删除与写入的磁盘操作量相当(环形缓冲固有代价,文档明示)。`retention_size` 是条数约束,不是字节预算。
- **统计/历史 API**:小上限下历史与统计覆盖随之减小,属预期(受限设备以 SSE 实时流为主);`memory_tail` 与磁盘阈值完全独立,回放体验不变;`GET /records/{id}` 对仍在 tail 中的已驱逐行有详情回退,不改变列表/统计只覆盖 SQLite 行的语义。
- **record id**:per-tag 单调高水位保证 evicted / expired / cleared 的 id 不再复用;进程内多 recorder 共享 DB 按 tag 隔离,**同 tag 跨进程并发写不在保证范围**(需 `AUTOINCREMENT` migration 或外部 allocator)。
- **跨平台**:纯 SQLite/线程逻辑,无平台分支代码。

## 测试

| 命令 | 结果 |
|------|------|
| `cargo test -- --test-threads=1` | 1461 passed / 0 failed / 4 ignored(lib 1339、feature_gating 5、plugin_integration 117);并行 `cargo test` 偶见与本特性无关的既有 flake,单跑均通过 |
| `cargo test -p oxidns query_recorder` | **59 passed**(query_recorder filtered;部分 tests filtered out) |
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
| `count_eviction_never_reuses_record_ids` | `store/v2_tests.rs` |
| `test_query_recorder_retention_size_keeps_pace_with_large_batch` | `tests.rs` |
| `test_query_recorder_tail_detail_fallback_after_retention_eviction` | `tests.rs` |
| `record_count_tracks_inserts_and_deletes` | `store/v2_tests.rs` |
| `inline_eviction_waits_for_active_reader` | `store/v2_tests.rs` |

> 门禁说明:`rust-ci` / `docs-ci` / `webui-ci` 的 `push`/`pull_request` 均只覆盖 `main` 与 `release/*`,目标是 `v1.8.0` 的 PR 不会触发任何工作流,以上门禁全部本地执行。`cargo::unused_dependencies` 对 `tar` 的 warning 为 v1.8.0 基线既有问题。

## 关联

- Closes: #446(方案与维护者在 issue 中的确认一致:新增 `retention_size` 与 `retention_days` 配合,任一阈值触发清理)
- 设计文档:`pr-doc/design/design-query-recorder-retention-size.md`(`learning-doc` 分支),含与 `design-query-recorder-storage-budget.md` 的决策差异论证(内联强制反转早期"仅周期清理"决策)、被拒方案(含实现期否决的滞回方案)、行为矩阵与回退说明。
