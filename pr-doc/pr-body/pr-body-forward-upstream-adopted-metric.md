# PR:feat(forward): add per-upstream adopted response metric

**目标分支**:svenshi/oxidns `v1.8.0`
**来源分支**:SharerMax/oxidns `feat/forward-upstream-adopted-metric`(2 个提交,基于 `origin/v1.8.0` @ `8fbfdaf5`)
**关联 Issue**:[#483](https://github.com/svenshi/oxidns/issues/483)
**设计记录**:`learning-doc` 分支 `pr-doc/design/design-forward-upstream-adopted-metric.md`

## 摘要

并发 forward 会把同一个查询 fan-out 到多个上游,但只采用其中一个应答。现有 `forward_upstream_success_total` 统计的是"上游成功回包",包含落败应答和 bogus 丢弃的应答,无法判断某个上游的回答实际被采用的比例。issue 中的真实数据(两个上游各 1939 次查询,成功率 82% 与 58%)正说明它是可靠性/应答率指标,不是选择结果指标。

本 PR 新增逐上游 counter:

```text
forward_upstream_adopted_total{plugin_tag, upstream}
```

定义:forward 查询成功选出应答时,按被选中应答的实际来源上游递增 1。用于回答"每个查询最终采用了谁的回答"。

设计记录见 `pr-doc/design/design-forward-upstream-adopted-metric.md`(`learning-doc` 分支)。

## 行为语义

- **每次成功查询恰好记一次**:与插件级 `record_success` 一一对应;同一 `plugin_tag` 下逻辑不变量为 `sum(forward_upstream_adopted_total) == forward_success_total`。
- **覆盖全部选择模式**:`fastest`、`balanced`、`prefer_positive`、`consensus` 都按实际选中的应答归属。
- **`IncompleteAlias` / `Other` 被选中时也计入**:它们确实被作为 forward 返回结果选中。
- **bogus 丢弃不计入**:`bogus_answer_ips` 在候选之前丢弃应答,不会成为选中项。
- **失败查询不计入**:全部上游失败或全部应答被丢弃时不递增任何上游 adopted。
- **单上游同样计入**:单上游正常成功记上游 0;单上游命中 bogus 时仍保留上游 `success_total`/延迟,但 adopted 不递增。
- **`consensus` 口径说明**:该模式正向应答首个到达即胜出,负向应答只就 `NXDomain` / `NoData` 类别投票,不比较应答内容;adopted 表示被选择算法采用,不等价于"答案更正确"。

比率口径:以 `forward_query_total` 为分母得到整体采用率(全部上游之和 = 插件成功率);以 `forward_success_total` 或所有上游 `forward_upstream_adopted_total` 之和为分母得到胜出份额(合计 100%)。

## 实现

- `src/plugin/executor/forward/selection.rs`:
  - `SelectedResponse` 增加 `upstream_idx: usize`;
  - `SelectionState` 将候选以 `(idx, Message)` 成对保存,`record_response` 原有覆盖分支同步带上来源索引,避免索引与消息不同步;
  - `take_selected_response` / `take_negative_response` 将索引带入结果;
  - `select_fastest` 在首个非 bogus `Ok` 应答上写入 `idx`。
- `src/plugin/executor/forward/concurrent.rs`:在 `execute` 的成功选中分支调用 `record_upstream_adopted(selected.upstream_idx)`;不放在 spawn 子任务中,避免把落败上游计入。
- `src/plugin/executor/forward/single.rs`:正常成功分支调用 `record_upstream_adopted(0)`;bogus 分支不调用。
- `src/plugin/executor/forward/metrics.rs`:
  - `UpstreamMetrics` 增加 `adopted_total: AtomicU64`;
  - 新增索引保护的 `record_upstream_adopted(idx)` helper;
  - `collect()` 导出 `forward_upstream_adopted_total`,复用既有 `plugin_tag` / `upstream` 标签和 `upstream_metric_names` 去重逻辑,无新增基数;
  - 上游 `success_total` / `adopted_total` / `bogus_total` 字段保持私有,测试通过 `#[cfg(test)]` 计数访问方法断言,不扩大生产代码可见性。
- `src/plugin/executor/forward/tests.rs`:覆盖四种选择模式、负向 grace、负向共识最后一票、`IncompleteAlias`、bogus 跳过/全部 bogus、单上游正常与 bogus、`sum(adopted) == success_total` 不变量;`metrics.rs` 增加按上游导出测试。

## 影响面

- **配置 / API schema**:无变化;服务端 `/api/metrics` 仅新增一条 counter 序列。
- **兼容性**:纯增量指标,不改现有指标名称、标签和选择算法;插件 reload 后计数器随 metrics 重建归零,与既有 forward counter 一致。
- **热路径**:成功查询最多增加一次 `AtomicU64::fetch_add(Ordering::Relaxed)`;失败/落败路径无新增操作;不增加分配、锁或响应扫描。
- **文档与 WebUI**:
  - 更新中英文 `website/docs/api/metrics.mdx` 指标列表;
  - 更新中英文 `website/docs/plugin-reference/executor/resolution.mdx` 指标说明与统计口径;
  - 更新 WebUI forward 指标标签/help(`webui/lib/plugin-definitions/executor.ts` 与 `zh-CN` / `en-US` locale)。未新增面板或卡片逻辑。

## 测试与校验

| 命令 | 结果 |
|---|---|
| `cargo test forward --lib` | 83 passed / 0 failed(含新增归属测试与指标导出测试) |
| `cargo test` | lib 1340 passed / 4 ignored;feature_gating 5 passed;plugin_integration 117 passed |
| `cargo +nightly fmt --all --check` | 通过 |
| `cargo +nightly clippy --all-targets --all-features -- -D warnings` | 通过(仅有既有 Cargo.toml `tar` unused dependency manifest 警告) |

WebUI `npm run typecheck` 未执行:当前环境缺少 `webui/node_modules`。本次 WebUI 改动仅新增 metric label/help 字符串键,不涉及组件或类型逻辑。

## 提交

| 提交(本分支) | 内容 |
|---|---|
| `e58b5f33` | feat(forward): add per-upstream adopted response metric |
| `67259e70` | refactor(forward): keep upstream metric fields private |

## 已知事项与回退

- 这是纯增量指标,无配置/持久化迁移;回退只需还原该分支提交。
- 持续流量下 `collect()` 非原子读取多个 counter,某个 scrape 快照中 `sum(adopted)` 与 `forward_success_total` 可能出现瞬时偏差;单查询逻辑不变量始终成立,线上应使用 `rate()` 聚合并容忍正常采集抖动。
