# 设计:query_recorder retention_size 条数上限保留

- 状态:已实现(`feat/query-recorder-retention-size`,基于 `upstream/v1.8.0`,已合并上游 `origin/v1.8.0`);含评审后修复/性能提交,见 §9;已 pushed 的早期基线在 fork 上,本轮最终态未在本文档提交时假定已 push
- 需求来源:svenshi/oxidns#446「[Feature] query_recorder: 允许配置持久化条目数」;维护者在 issue 中确认方向为「新增 `retention_size` 与 `retention_days` 配合,任一阈值达到即触发清理」
- 基线:upstream/v1.8.0 @ `31a011af`(v1.8.0 里程碑)
- 范围:`src/plugin/executor/query_recorder/{model,mod,backend,store,persistence,api,tests,v2_tests}.rs`、`webui/lib/plugin-definitions/`、webUI locale(en/zh)、`website/docs/plugin-reference/executor/observability.mdx`、`website/docs/scenarios.md` 及英文 i18n
- 关联:[design-query-recorder-storage-budget.md](design-query-recorder-storage-budget.md) —— 早期综合存储预算设计;本设计落地其「条数上限」切片,并按 issue #446 的场景要求**反转**了该设计对「每次 flush 后做上限检查」的否决(见 §2)

## 0. 背景与诉求

`query_recorder` 当前的保留控制只有时间维度的 `retention_days`(默认 7,最小 1),由周期任务按 `cleanup_interval_hours`(最小 1 小时)对 `created_at_ms` 过期记录分批删除。在 OpenWrt 等内存/闪存受限设备上存在两个问题:

- **下限锁死在 1 天**。issue 实测 1 天记录需 200+ MB,超出路由器承受能力;用户目前只能每天手动清空、调试时临时启用。
- **清理粒度最细 1 小时**。即使缩短保留期,峰值占用 = 一个清理周期内的写入量(按 issue 数据 ≈ 8–10 MB/小时),对 16 MB 级 flash 仍可能超预算,且周期粒度不可再调。

诉求:在不动请求热路径、不改 schema 的前提下,提供**磁盘条数上限**,让受限设备能用小上限精确约束占用,同时保留 `memory_tail` 的实时流回放体验。

## 1. 需求语义澄清

issue 提出两个方案:① 新增 `retention_size` 与 `retention_days` 配合;② 允许 `retention_days: 0`,仅靠 `memory_tail` 保留内存条目。维护者只确认了方案 ①。

关于方案 ② 的澄清:`memory_tail` 是独立的内存环形缓冲(服务 SSE `stream?tail=n` 回放),与磁盘清理本就无关。`retention_days: 0` 并不能实现"零磁盘写入"——记录仍需落盘再删。而 **`retention_size: 1` 已能表达"磁盘几乎只留占位、靠内存 tail 观察实时记录"** 的语义,因此不放开 `days = 0`,避免两个零值语义重叠(见 §8 被拒方案)。

## 2. 核心决策

| 决策点 | 结论 | 理由 |
|---|---|---|
| 命名 | `retention_size`(记录条数) | 与 issue 及维护者确认一致;单位在文档中明确为"条",避免误读为字节 |
| 阈值组合 | `retention_days` ∧ `retention_size`,任一超限触发 | 维护者确认;时间与容量两个维度互补 |
| 缺省语义 | `retention_size` 缺省 = 不限制(`None`) | 不新增条数清理;全部新能力 opt-in;不影响 branch 其他修复 |
| **上限执行点** | **writer 线程内联(每次 flush 后检查裁剪)+ 周期任务兜底** | 软上限(仅周期清理)的峰值 = 一个 `cleanup_interval_hours` 的写入量,对 flash 设备仍可能超预算且周期不可调细;issue 要求的是硬上界。内联执行在 writer 线程上,请求热路径零影响 |
| 内联工作有界性 | 每个非空 flush 至多 `ceil(wrote_records / CLEANUP_BATCH_SIZE)` 个删除批次(每批 ≤ 1000),不做 vacuum | 删除工作量与本批写入量同阶;即使 `batch_size > 1000` 也在每次 flush 后收敛到上限;空间回收(vacuum)归周期清理独占,内联只做 `wal_checkpoint(PASSIVE)` |
| record id 单调性 | 用既有 `meta` 表记录 `last_record_id`,显式分配 `records.id` | 等价于应用层的 `AUTOINCREMENT` 高水位:count-based eviction / expiry / clear 删除当前 max id 后不再复用 id;不改表结构、不 bump `SCHEMA_VERSION` |
| tail 中已 evicted 的详情 | `load_record_detail` 在 SQLite miss 时回退到 per-tag in-memory tail | live/SSE/`stream?tail=n` 可见的 `RecordDetail` 必须仍可打开;SQLite 仍是持久化真源 |
| `days = 0` | 不支持(维持最小 1 校验) | `retention_size: 1` 可表达该语义;两个零值语义重叠徒增文档与校验复杂度 |
| 字节上限 | 不做 | issue 明确是条目数;`CleanupPolicy` 结构已为未来 `retention_bytes` 预留扩展位 |
| retention 计数 | 维护 per-tag `meta.record_count`,与 inserts/deletes 同事务更新 | 只读取 O(1) `record_count`,不每次 `COUNT(*)` 全扫；缺失 / 损坏时一次性 repair |
| schema | 表结构无变更(`SCHEMA_VERSION` 仍 v2) | `meta` 是既有 key/value 表,新增 `last_record_id` + `record_count`.行属持久化数据,不新增列/表/索引 |

**与 storage-budget 设计的决策差异**:该设计曾否决「每次 flush 后做上限检查」,理由是回收成本进写路径、违背"上限在清理周期生效"的软上限语义。本设计反转该决策,依据是需求差异:storage-budget 面向通用容量治理(允许短暂超限),issue #446 面向 flash 设备的**硬预算**(1 小时窗口的写入量本身就是问题)。成本上,内联检查读取已维护的 `record_count`,只删 `min(excess, 1000)`.最旧超额行；每 flush 批次数与写入条数同阶；删除与写入的磁盘操作量与软上限方案相当。

**被拒方案**

- *允许 `retention_days: 0`*:见 §1,`retention_size: 1` 已覆盖;避免语义重叠。
- *仅周期清理执行条数上限(软上限)*:峰值 = 1 小时写入量,对 16 MB 级 flash 仍可能超预算;且 `cleanup_interval_hours` 最小 1,用户无法调细。
- *滞回(超限一个 batch 才裁剪)*:设计期引入,实现期否决——集成测试暴露稳态上界变成 `retention_size + batch_size`,`retention_size` 不再是精确约束,测试断言也失去确定性;改为「超限即裁剪」后上界精确、语义更简,单批限幅已提供有界性。
- *空 flush 也执行 COUNT(review 修复,提交 `e154dc81`)*:初版在每次 flush 后无条件检查,review 指出空闲 Timeout flush 使启用特性的实例每秒约 5 次无谓 COUNT。已改为仅非空 flush 触发;最终态任何 flush 都不 `COUNT(*)`,只读 `meta.record_count`(见 §4.4)。
- *纯内存计数器替代 `COUNT(*)`*:只保存在 writer 内存会丢失 restart / legacy repair,且 insert/delete/clear + crash 边界都要同步；最终改为持久化 per-tag `meta.record_count`,同事务维护,正常路径 O(1),只在缺失 / 损坏时 repair 用一次 `COUNT(*)`.
- *KeepNewest(`id NOT IN ... LIMIT retention_size`)*:`bf5012fd`.中试过用 SQL 直接求"保留最新 N"来去掉 `COUNT(*)`,但 `NOT IN` 会物化 `retention_size`.ID,`OFFSET`.probe + `ORDER BY` 也会 O(cap);`31bc9019`.改为 `record_count` + `Oldest(excess)`,只处理 bounded overflow。
- *字节级上限(`retention_bytes`)*:未在需求内,接口已预留。
- *`persist: false` 内存-only 模式*:可彻底消除 flash 写入,但改变统计/历史 API 的可用性承诺,作为独立后续特性评估。

## 3. 配置契约

```yaml
- tag: recorder_main
  type: query_recorder
  args:
    path: "./data/query-recorder-main.sqlite"
    memory_tail: 1024
    retention_days: 7        # 不变:最小 1,默认 7
    retention_size: 1000     # 新增:最多保留的持久化记录条数;可选,缺省 = 不限制;最小 1
```

- `retention_size` 为 `Option<u64>`;`Some(0)` 启动报错 `retention_size must be at least 1`(与 `retention_days` 校验风格一致)。
- 不校验 `memory_tail ≤ retention_size`(两者独立);文档建议典型受限设备组合 `memory_tail: 256` + `retention_size: 500~2000`。
- 限额逐 recorder 生效:表按 tag 前缀隔离(`table_names`),多 recorder 共享同一 SQLite 文件互不影响。

## 4. 后端设计

### 4.1 策略与信号流(`backend.rs`)

```rust
pub(super) struct CleanupPolicy {
    pub(super) cutoff_ms: i64,           // 周期任务在触发时计算,无漂移
    pub(super) max_records: Option<u64>, // None = 不限制
}
```

- `WriterCommand::Cleanup` 由 `cutoff_ms: i64` 扩展为携带 `CleanupPolicy`;`RecorderBackend::cleanup(policy)` 同步签名。
- `WriterThreadContext` 增加 `retention_size: Option<u64>`,writer 线程全程可读;周期任务闭包捕获同一值。

### 4.2 清理范围抽象(`store.rs`)

```rust
pub(super) enum CleanupScope {
    OlderThan(i64), // created_at_ms < cutoff(时间保留,现状)
    Oldest(usize),  // 最旧 N 条(条数保留);内部限幅 min(n, CLEANUP_BATCH_SIZE)
    All,            // 手动清空复用
}
```

`delete_batch` 统一按 `created_at_ms, id` 升序选批、删除、并在同一事务内回收孤儿 traces/question_sets;三种范围收敛语义一致:**保留最新**。

### 4.3 周期清理双阈值(`run_cleanup`)

```text
checkpoint → 记录 before →
阶段 1  时间:loop delete_batch(OlderThan(cutoff)) → deleted_expired
阶段 2  条数:loop { meta.record_count → excess = retained - max_records
                     → delete_batch(Oldest(excess clamped to 1000)) → deleted_overflow }
        (每轮读取 maintained count;delete_batch 同事务扣减;
         excess == 0 或删除无进展时终止)
→ reclaim_database_space(增量 vacuum + freelist 校验,现状不变)
→ CleanupResult { deleted_records = expired + overflow, deleted_expired, deleted_overflow, space }
```

时间先于条数;两者任一为空则跳过对应阶段。`deleted_records` 保持总数语义,既有测试断言不变。

### 4.4 writer 线程内联强制(`enforce_size_limit`)

- 挂钩点:`flush_pending_coordinated` 末尾,**仅在实际写入记录的 flush 后执行**(空 flush / 空闲 Timeout 跳过——条数只会因写入增长;启动时已超限的库由首条到达的写入或周期清理收敛,无语义缺口)。覆盖 Insert 批满 / 非空 Timeout / Disconnected / 测试 Flush 路径;coord 的 read/write 守卫分块作用域,flush 守卫先释放再取 `write_access`,无死锁。
- `record_count`.来源:`insert_batch`.同事务 `+k`,`delete_batch`.同事务 `-n`;`n`.来自 `DELETE ... RETURNING`.实际返回行数。`ClearHistory` / expiry / eviction.不绕过。
- 先读 per-tag `meta.record_count`,计算 `excess = retained.saturating_sub(max_records)`,**O(1);无超额直接返回,不取写锁**。
- 每批写入的实际条数 `wrote_records` 从 `flush_pending_coordinated` 传入;最多执行 `max_batches = wrote_records.div_ceil(CLEANUP_BATCH_SIZE)` 个删除批次。每轮 `excess` → `delete_batch(Oldest(excess))`;`Oldest`.内部 `batch_limit = min(excess, CLEANUP_BATCH_SIZE=1000)`.`excess == 0` 或删除无进展时提前退出。有删除才做 `PRAGMA wal_checkpoint(PASSIVE)`(忽略结果;PASSIVE 对并发 reader 无阻塞)。
- **正确性锁**(`4596be78`):每个删除批次取 `write_access`,整批内排除 reader;因 reader 操作是多段 SELECT 且无 read transaction,不能只共享 `read_access`,否则孤儿字典可在 records SELECT 与 questions/traces SELECT 之间被删 / id 复用。批间释放锁,不恢复"整轮独占";最长连续阻塞 = 单批 ≤1000.
- **SQL 优化**(`bf5012fd` `COUNT`→`KeepNewest` 中间态,`31bc9019`.终态):不用 `COUNT(*)`,不 `OFFSET retention_size`,不 `NOT IN`.重建 retained ID 集合;`baff82c9`.用 `DELETE ... RETURNING`.减少逐行 DELETE;实际只读取 / 删除 bounded overflow。
- **启动 / legacy repair**:writer 线程 `ensure_record_count`.已 seed;key 缺失 / 负数 / 非数字 / 旧库时,repair 做一次 `SELECT COUNT(*)`.并写回,不是每 flush `COUNT(*)`.正常路径 `read_record_count_key`.O(1)。key 已是数字但被外部写错不会每次重新校验。
- **计数原子性**:`record_count`.与 records inserts/deletes 同 `tx`,失败整批回滚；dictionary-only 回收不影响计数。
- 失败仅 `warn!`,不中断 writer 循环(与周期清理「失败只告警」容错语义一致)。
- `retention_size` 为 `None`.时 inline retention check 零开销;空 flush.也不调用 enforce。`meta.record_count`.基础维护仍然发生。
- 稳态行为:每个 flush 批新增 k 条、最多删除 `ceil(k/1000)` 批(≤ 约 k 条),即使 `batch_size > 1000` 也在每次写入后收敛到 `retention_size`,不再把超额留到周期清理。首次在大库上启用时,文件收缩仍需等待周期清理的空间回收(≤ 1 个 `cleanup_interval_hours`,文档明示)。

### 4.5 可观测性

`log_space_reclaim` 增加 `deleted_expired` / `deleted_overflow` 字段(periodic 路径拆分上报;manual 路径填 0),便于受限设备上确认哪个阈值在生效。

### 4.6 record id 单调性(`persistence.rs`)

- `records.id INTEGER PRIMARY KEY`,无 `AUTOINCREMENT`;原实现由 SQLite 默认 `max(rowid)+1` 分配,count-based eviction / expiry / clear 删除当前最大 id 后会复用该 id。
- `meta` 是既有 key/value 表(每 tag 一份);新增持久化 key `last_record_id`,保存该 tag 历史最高已分配 id(value 为十进制文本)。另一个 key `record_count`.保存当前 records 条数,与 inserts/deletes 同事务维护。
- `insert_batch` 在同一事务内取 `max(meta.last_record_id, MAX(records.id))`(后者兼容旧表 / key 缺失 / key 偏低),每条记录 `checked_add(1)` 显式写入 `records.id`,并在同事务 upsert `last_record_id`;失败回滚,已 committed 的 id 不回退复用。实现等价于应用层的 `AUTOINCREMENT` 高水位语义,但不改表结构、不依赖 `sqlite_sequence`,且仅保证进程内 per-tag 单 writer 的并发边界。
- `memory_tail` / SSE / `/records/{id}` 使用返回的同一 id。

### 4.7 已 evicted 行的详情回退(`store.rs::load_record_detail`)

- `GET /records/{id}` 仍优先查 SQLite;SQLite miss 时,按 id 从该 recorder 的 in-memory tail(`VecDeque<RecordDetail>`)查找并克隆完整详情(tail 由 writer 在 commit 后填入,含 `steps`)。
- 这使 `retention_size: 1` + 默认 `memory_tail: 1024` 下,已 evicted 但仍 live/replayed 可见的行可正常打开;不需要前端从 SSE payload 分支取详情。
- `ClearHistory` 清空 tail 后不再回退;id 单调保证 evicted id 不会指向另一条请求。

## 5. 行为矩阵

| 场景 | 结果 |
|---|---|
| 未配置 `retention_size` | 不做条数 eviction;`record_count`.仍维护,不新增条数阶段；branch 其他修复仍生效 |
| `retention_size: 1` | 磁盘仅保留最新 1 条 + 当前 flush 批滚动窗口;近似"仅内存 tail"用法 |
| 超额 > 单批上限(大库首启用) | 内联每 flush 最多 `ceil(wrote_records / 1000)` 批;稳态每次写入后即收敛,大库历史超额的完全收敛与空间回收仍由周期清理兜底 |
| `batch_size > 1000` | 每批写入 2048 条时执行 3 个有界删除批次,不会把 1048 / 2096 条残留留给周期清理 |
| 时间与条数同时超限 | 先按时间过期,再从 `record_count`.重算剩余超额裁剪;字典回收 `NOT EXISTS`.幂等 |
| `created_at_ms` 并列 / 完成顺序倒置 | 排序键 `created_at_ms, id` 不变;id 按写入顺序单调,后启动先完成的 query 可取小 id,但 id 不复用 |
| count-based eviction 删掉当前 max id | `meta.last_record_id` 保留高水位,下一条记录分配新 id,不再复用已 evicted id |
| 多 recorder 共享文件 | 表按 tag 隔离,限额与 id 高水位逐 recorder 生效;`write_access` 互斥维护操作 |
| 清理期间队列满 | 沿用 Cleanup 命令排队语义,不受影响(既有测试覆盖) |
| `memory_tail` | 与磁盘阈值完全独立,tail 可含已从磁盘删除的记录;这些行仍可通过 SSE/`stream?tail=n` 与 `/records/{id}` 查看详情 |
| 统计/历史 API | 只覆盖磁盘上的记录;小上限下统计价值下降,属预期(受限设备以实时流为主);详情 API 对 tail 中已 evicted 行有回退 |

## 6. 测试计划(已落地)

- `v2_tests.rs`:
  - `count_retention_scope_deletes_oldest_records`:`Oldest` 范围最旧优先、`Oldest(0)` 空操作、超大批次限幅、孤儿字典回收;
  - `size_retention_cleanup_trims_to_limit_and_keeps_newest`:尺寸清理精确收敛到上限、幸存者确为最新、共享字典因仍有引用而保留、freelist 归零;
  - `size_and_time_thresholds_combine_in_one_cleanup_pass`:双阈值组合,`deleted_expired`/`deleted_overflow` 拆分正确。
- `tests.rs`:
  - `test_query_recorder_retention_size_enforced_after_flush`:writer 线程集成——30 条入库后 flush 即收敛到 10 条、最旧记录先被删、`memory_tail` 不受影响(30 条全保留);
  - `test_resolve_config_rejects_zero_retention_size`:配置校验;
  - `test_query_recorder_retention_size_keeps_pace_with_large_batch`:`batch_size=2048` 连续两次满 flush 后 SQLite 都保持 10 条(评审后修复 `cbf66fb2`);
  - `test_query_recorder_tail_detail_fallback_after_retention_eviction`:完成顺序倒置 + `retention_size=1` 下,被 evicted 的 id 2 不在 SQLite 但 `/records/2` 详情可从 tail 返回(评审后修复 `12c8286e`)。
- `v2_tests.rs` 另含:
  - `count_eviction_never_reuses_record_ids`:完成顺序倒置 + count eviction 删除当前 max id 后,下一条记录拿新 id(评审后修复 `e1a99d80`);
  - `record_count_tracks_inserts_and_deletes`:`meta.record_count`.insert/delete 同步、持久化值核对;
  - `inline_eviction_waits_for_active_reader`:持有 reader 访问时 eviction 必须等待,释放后收敛(`4596be78`);
  - `count_retention_scope_deletes_oldest_records`.已从 `KeepNewest`.临时方案改回 `Oldest`.bounded-overflow 断言。
- `query_recorder` 聚焦测试最终 **59 passed**;全量门禁(最终态):`cargo test -- --test-threads=1` → lib 1339 + feature_gating 5 + plugin_integration 117 通过;`fmt --check`、`clippy -D warnings` 通过。早期 website/webui 门禁(webui vitest 273 + typecheck/lint + website docs sync)已落地。并行 `cargo test` 在负载下偶见与本特性无关的既有 flake(单跑均通过)。

## 7. 文档与 WebUI 同步(已落地)

- `webui/lib/plugin-definitions/executor.ts`:新增 `retention_size` 字段(number,非必填,无 default,`example: "1000"`);i18n 覆盖审计要求 example 也有 locale 条目,en/zh 均补齐。
- `webui/components/plugins/kinds/query-recorder.tsx`:详情页 `summaryItems` 在"保留天数"旁新增"保留条数"项;**缺省渲染独立的"不限制/No limit"占位**而非 `common.defaultValue`——缺省语义是"无上限",不是运行时默认值(初版同步遗漏该组件,review 指出后补齐,提交 `8cd6c86b`)。
- `webui/lib/plugin-definitions/docs.ts` + `webui/lib/i18n/locales/{zh-CN,en-US}/{docs,plugin-defined}.ts`:字段说明串。
- `website/docs/plugin-reference/executor/observability.mdx`(中)与英文 i18n 副本:配置示例、`#### retention_size` 小节、行为说明(生效时机、大库收缩等待、写入放大);评审后更正生效时机:按实际写入条数执行足够的有界删除批次,即使 `batch_size > 1000` 也在每次写入后收敛。
- `website/docs/scenarios.md`(中)与英文副本:recorder 示例补充 `retention_size: 1000`。
- `README*.md`、`config*.yaml`、`build_info.rs` 不涉及(无默认值变化、无新 feature、示例文件未含 query_recorder)。

## 8. 风险与边界

- **写入放大**:稳态下删除与写入的磁盘操作量相当(环形缓冲固有代价),与阈值粒度无关;持续高流量仍产生稳定写入。真正的零写入需要"内存-only"模式(§2 被拒,独立特性)。文档明示。
- **软硬上界语义**:本设计上界是精确的(条数),但文件体积还会包含页开销/字典/WAL,`retention_size` 不是字节预算——与 storage-budget 设计的 `max_database_bytes` 互补,后者属后续特性。
- **内联删除的互斥窗口**:每次超限 flush 持 `write_access` 最多 `ceil(wrote_records / 1000)` 个删除批次的事务时长,可能短暂延迟共享文件上其他 recorder 的维护;批次数与写入量同阶,影响可控。
- **PASSIVE checkpoint 依赖**:内联路径用 `execute_batch("PRAGMA wal_checkpoint(PASSIVE)")` 并忽略结果;rusqlite 未启用 `extra_check`,返回行的 PRAGMA 不会报错,WAL 由周期清理的 TRUNCATE 兜底。
- **类型边界**:`excess_records` 对 COUNT 负值/超 usize 做饱和钳制;`retention_size: u64::MAX` 等极端值经钳制后语义退化为"不裁剪",安全。
- **id 高水位的并发边界**:`meta.last_record_id` 是 per-tag 持久化状态,`checked_add(1)` 显式赋值保证 no reuse;进程内多 recorder 共享文件按 tag 隔离,由 `DatabaseCoordinator` 串行化。**同 tag 跨进程同时写**不在保证范围内(需要 SQLite `AUTOINCREMENT` migration 或外部 id allocator),与既有 `DatabaseCoordinator` 的进程内边界一致。
- **tail 详情回退**:`load_record_detail` 仅在 SQLite miss 时按 id 克隆 tail 中的完整 `RecordDetail`;`ClearHistory` 清 tail 后不再可查。tail 行本已通过 SSE/`stream?tail=n` 发出,回退只恢复其可检查性,不改变列表/统计(仍只覆盖 SQLite 行)。

## 9. 实施拆分(已执行)

单分支 `feat/query-recorder-retention-size`(基于 `upstream/v1.8.0`),提交:

1. `90ae9ef2` Merge branch 'fix/v1.8.0-fmt' —— 合入既有 nightly rustfmt 漂移修复(`4abc93db`,与特性无关,保持 fmt 门禁绿色);
2. `6f814963` `feat(query-recorder): support retention_size record-count limit` —— Rust 全部:配置、`CleanupPolicy`/`CleanupScope`、内联强制、周期任务、测试;
3. `80498d8d` `docs(query-recorder): document retention_size in webui and website` —— WebUI 定义、locale、网站文档(中英);
4. `e154dc81` `perf(query-recorder): skip size-limit check on empty flushes` —— 空 flush 零 COUNT;
5. `8cd6c86b` `feat(query-recorder): show retention_size in plugin detail summary` —— WebUI 摘要补"保留条数";
6. `8dbab8b7` / `147228fb` —— 收敛措辞澄清 + tmpfs 建议;
7. `e1a99d80` `fix(query-recorder): preserve unique record ids across eviction` —— `meta.last_record_id` + 显式 id,消除 count-based eviction 下的 id 复用;
8. `12c8286e` `fix(query-recorder): resolve details for tail-retained records` —— `load_record_detail` 的 in-memory tail fallback;
9. `cbf66fb2` `fix(query-recorder): enforce retention cap for large batches` —— 内联删除改为按写入条数执行多个有界批次,并同步中英文档;
10. `20513393` `perf(query-recorder): release locks between retention delete batches` —— 从整轮独占改为批级释放,再由 16 收紧锁类型;
11. `bf5012fd` `perf(query-recorder): trim records without COUNT(*) scans` —— `COUNT(*)`→`KeepNewest`.中间态（后由 16 取代，不是最终方案）;
12. `baff82c9` `perf(query-recorder): delete retention batches with RETURNING` —— `delete_batch`.单条 `DELETE ... RETURNING`,返回 id 给字典回收;
13. `5cec2c4f` `perf(query-recorder): trim reader connection pragmas` —— reader 精简 `journal_mode` / `synchronous`,保留 `query_only` / `foreign_keys` / 低内存设置;
14. `f7ab3a16` Merge upstream v1.8.0 (`origin/v1.8.0` @ `1f857410`) into `feat/query-recorder-retention-size`;
15. `4596be78` `fix(query-recorder): exclude readers from inline eviction` —— 每批 `write_access`.排除 reader,防止 shared dictionary race / id reuse;
16. `31bc9019` `perf(query-recorder): maintain count for bounded retention` —— `meta.record_count`,`Oldest(excess)`,`record_count`.同事务维护,去掉 per-flush `COUNT(*)`,避免 `KeepNewest`.materialize cap.

请求热路径声明:`DnsContext` 路径零改动,`enqueue` 逻辑不变;全部新增逻辑位于后台 writer 线程、周期任务与读取侧 detail fallback。

## 10. 回退

- 删除配置中的 `retention_size` 即回到现状;无表结构变更、无需数据迁移;
- `meta.last_record_id` 是兼容性的持久化数据:后续写入仍显式递增 id,即使移除配置也不会恢复 SQLite 默认 `max(rowid)+1`;若需彻底回到基线 id 编号,需另行清理该 key(非本设计回退步骤);
- `meta.record_count`.是兼容性的持久化数据:新版本仍维护它；回退旧二进制后它不再被读取 / 更新；回退新版本时 `ensure_record_count`.校验 key,有效则 O(1),需要时 repair 用一次 `COUNT(*)`.
- `retention_size`.缺省时不增加条数阶段；既有时间清理 / 手动清空的 retention 语义不变,branch 其他修复不因该 key 缺省而回退；tail fallback 仅在 SQLite miss 时生效,不影响有行时的结果。
