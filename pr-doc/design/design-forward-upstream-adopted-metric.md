# 设计:forward 逐上游 adopted 响应计数指标

状态:待评审,设计方案
需求来源:[issue #483](https://github.com/svenshi/oxidns/issues/483)
基线:`origin/v1.8.0` @ `8fbfdaf5`
范围:`src/plugin/executor/forward/{selection,concurrent,single,metrics,tests}.rs`、`website/docs/api/metrics.mdx`、`website/docs/plugin-reference/executor/resolution.mdx`、英文 i18n、`webui/lib/plugin-definitions/executor.ts`、WebUI locale
取代:无(首版)

## 0. 背景与诉求

并发转发模式下,每个查询会 fan-out 到多个上游,选择算法只采用其中一个应答,其余上游的应答会被本地丢弃。现有指标无法回答"某个上游的回答实际被采用了多少"的问题:

- `forward_upstream_query_total`:因为 fan-out,每个上游都等于插件查询总数;
- `forward_upstream_success_total`:统计"上游成功回包",包含落败应答和被 bogus 过滤掉的应答;
- `forward_success_total`:只有插件级聚合,没有上游归属;
- 延迟指标无法代表被选中概率:不同选择模式会因响应分类、负向投票、grace 窗口等因素改变结果。

issue 中的真实数据(一个 forward 插件、consensus、两个上游)显示两个上游 `query_total` 都是 1939,成功率分别是 82% 和 58%,两者相加约 140%。这两个百分比是"每个上游对该查询的应答率",不是"该上游答案被采用的比例",现有 counter 也无法反推出 winner。

诉求:新增一个逐上游计数器,统计"该上游的应答被本 forward 插件选中作为返回结果"的次数。

### 当前代码已具备的基础

在 v1.8.0 中,并发子任务已经返回 `(selected_idx, Result<Message>)`:

- `concurrent.rs:133-155`:任务内部以 `selected_idx` 记录上游指标并返回 `(selected_idx, result)`;
- `selection.rs:234-241`:`select_response` 接收 `JoinSet<(usize, Result<Message>)>`;
- `selection.rs:134`:`record_response(idx, response)` 已拿到上游索引。

真正缺失的是:

1. 选择状态在保存最佳候选时丢弃了 `idx`;
2. `SelectedResponse` 没有上游索引字段;
3. `ForwardMetrics` 没有 adopted 计数器;
4. 单上游路径 `single.rs` 没有对应的埋点调用。

因此实际改动范围比 issue 中的草图更小,也不需要改 spawn 返回类型。

## 1. 核心决策

| 决策点 | 结论 | 理由 |
|---|---|---|
| 指标形态 | 逐上游 counter `forward_upstream_adopted_total{plugin_tag, upstream}` | 符合 Prometheus 惯例:只导出 counter,比例由 PromQL 计算 |
| 标签集合 | 复用 `plugin_tag` + `upstream`,不新增标签 | `upstream` 标签值由既有 `upstream_metric_names` 生成,配置规模决定基数,满足低基数约束 |
| 记账位置 | `execute` 的成功选中分支,每次成功查询记一次 | 与 `record_success` 一一对应;避免在各选择模式返回分支重复/遗漏埋点 |
| 索引保存方式 | `SelectionState` 将 `(idx, Message)` 绑定保存 | 从结构上避免索引与消息不同步;`>=` 覆盖与负向"最后写入者获胜"语义自动跟随 |
| 单上游 | 显式记录 `record_upstream_adopted(0)`,bogus 分支不记录 | 不显式埋点时 counter 恒为 0;bogus 应答虽计入上游 `success_total`,但未返回客户端,不应算 adopted |
| `IncompleteAlias` | 计入 adopted | 该应答确实被选中并作为 forward 结果返回 |
| bogus 丢弃 | 不计入 adopted | 在成为候选前即被丢弃,不可能被选中 |
| 失败查询 | 不计入 adopted | 与 `forward_success_total` 保持逻辑不变量 |
| 比例指标 | 不新增 ratio/gauge | 遵循 Prometheus 惯例;reload 后 counter 重置由 `rate()` 处理 |
| consensus 语义 | 指标度量"被选择算法采用",不等价于答案正确性 | 当前 `consensus` 仅对负向类别计数,正向应答首个到达即胜出,不比较应答内容 |

**被拒方案**

- *用 `forward_upstream_success_total` 近似*:fan-out 下它是可靠性指标,包含落败和 bogus 回包,成功率之和可远超 100%。
- *由延迟推导 adoption*:快上游可能在负向共识中落败,慢上游可能胜出,延迟不等于采用。
- *在子任务里记录 adopted*:会统计所有成功回包的上游而非胜出者。
- *在各 `select_*` 返回分支分别记录*:选中路径分散在 `fastest`、`balance grace`、`finish*` 等多处,容易重复或遗漏;集中在 `execute` 更简单。
- *记录 response class 标签*:会增加序列基数,超出本 issue 范围;`incomplete_alias_selected_total` 与 bogus 指标已能部分区分。
- *依赖 query_recorder 日志统计*:丢失每查询选择上下文且需要解析成本,原生 counter 更直接。

## 2. 指标契约

| 项目 | 定义 |
|---|---|
| 指标名 | `forward_upstream_adopted_total` |
| 类型 | Counter |
| 标签 | `plugin_tag`、`upstream` |
| `upstream` 标签值 | 复用 `upstream_metric_names`:优先配置 tag,否则配置地址;重名时已有 `#<index>` 去重逻辑 |
| 递增时机 | forward 查询成功选出应答时,按被选中应答的来源上游递增 1 |
| 不递增场景 | 查询失败、全部上游失败、全部应答被 bogus 丢弃、未选中的上游 |

**help 文案:**

> Total forward queries whose response from this upstream was selected as the answer returned by the forward plugin.

不写成"最终返回客户端"的绝对表述:`short_circuit: false` 时后续 executor 仍可能改写响应,该指标度量的是 forward 插件自身选出的应答来源。

**中文文档表述:**

> 该上游的应答被 forward 插件选中作为本次查询返回结果的次数。

### PromQL 口径

需要区分两个比例,避免"各上游加总不为 100%"的误解:

```promql
# 1) 整体采用率(占该 forward 插件总查询的比例;全部上游之和 = forward 成功率)
sum by (upstream) (rate(forward_upstream_adopted_total{plugin_tag="forward"}[5m]))
  / scalar(sum(rate(forward_query_total{plugin_tag="forward"}[5m])))

# 2) 胜出份额(占所有被采用应答的比例;全部上游之和 = 100%)
sum by (upstream) (rate(forward_upstream_adopted_total{plugin_tag="forward"}[5m]))
  / scalar(sum(rate(forward_success_total{plugin_tag="forward"}[5m])))
```

## 3. 总体设计与数据流

### 并发路径(改后)

```text
ConcurrentForwarder::execute
  ├─ record_query_start()
  ├─ query_upstreams()
  │    └─ JoinSet<(usize, Result<Message>)>  [现状已存在,不改]
  │         └─ select_response()
  │              └─ SelectionState
  │                   ├─ record_response(idx, msg)  ← 现在同时保存 idx 与 msg
  │                   └─ take_*() → SelectedResponse { message, disposition, upstream_idx }
  │
  └─ if let Some(selected):
       ├─ record_incomplete_alias_selected() [条件触发]
       ├─ record_upstream_adopted(selected.upstream_idx)  ← 新增
       ├─ context.set_response(selected.message)
       └─ record_success(start_ms)
```

### 单上游路径(改后)

```text
SingleDnsForwarder::execute
  ├─ Ok(res) 且非 bogus:
  │    ├─ context.set_response(res)
  │    ├─ record_success(start_ms)
  │    ├─ record_upstream_success(0, start_ms)
  │    └─ record_upstream_adopted(0)  ← 新增
  ├─ Ok(res) 但 bogus:
  │    └─ 保持现有 error 分支,不记 adopted
  └─ Err(e):
       └─ 不记 adopted
```

### 关键设计决策

**索引随选中候选一起保存,并由 `execute` 统一记账。**

不在 `select_*` 的各个返回分支里分别记 adopted,原因是:

- `select_fastest`、`select_balanced`、`select_prefer_positive`、`select_consensus`、`finish*` 有多条选中路径,逐处埋点容易重复或遗漏;
- `execute` 中 `outcome.selected == Some(_)` 恰好等价于"本次查询成功选出应答",与 `record_success` 一一对应;
- 子任务内部不能记 adopted,否则会记录落败者。

## 4. 详细改动

### 4.1 `src/plugin/executor/forward/selection.rs`

**1) `SelectedResponse` 增加上游索引:**

```rust
#[derive(Debug)]
pub(super) struct SelectedResponse {
    pub(super) message: Message,
    pub(super) disposition: Option<ResponseDisposition>,
    /// 该应答来自 forward 配置中的第几个上游(与 ForwardMetrics 下标对齐)。
    pub(super) upstream_idx: usize,
}
```

**2) 候选状态把 `idx` 与 `Message` 绑定保存**,从结构上避免索引与消息不同步:

```rust
struct SelectionState<'a> {
    ...
    best_response: Option<(usize, Message)>,
    best_response_rank: Option<u8>,
    best_response_disposition: Option<ResponseDisposition>,
    best_negative_response: Option<(usize, Message)>,
    best_negative_disposition: Option<ResponseDisposition>,
    ...
}
```

`record_response` 中原有赋值同步带上 `idx`:

```rust
// 负向分支
self.best_negative_response = Some((idx, response));
self.best_negative_disposition = Some(disposition);

// 正向/其它分支:注意与 >= 的"后写入者覆盖"语义保持完全一致
if self.best_response_rank.is_none_or(|best_rank| response_rank >= best_rank) {
    self.best_response = Some((idx, response));
    self.best_response_rank = Some(response_rank);
    self.best_response_disposition = Some(disposition);
}
```

`take_selected_response` / `take_negative_response` 将索引带入结果:

```rust
self.best_response
    .take()
    .map(|(upstream_idx, message)| SelectedResponse {
        message,
        disposition: self.best_response_disposition.take(),
        upstream_idx,
    })
```

`take_negative_response` 同理。

**3) `select_fastest` 补充索引:**

```rust
return SelectionOutcome {
    selected: Some(SelectedResponse {
        message: response,
        disposition: None,
        upstream_idx: idx,
    }),
    ...
};
```

`finish` / `finish_success` / `finish_negative_success` 都通过 `take_*` 构造结果,无需单独改。`select_response` 与 `JoinSet` 签名保持不变。

**注意覆盖语义:**`response_rank >= best_rank` 表示同等级后到的应答会覆盖先到的;负向应答也是 `best_negative_response = Some(...)` 直接覆盖。adopted 归属必须跟随实际被保存的那条消息,因此索引更新必须放在与消息赋值同一个分支内,不能独立更新。

### 4.2 `src/plugin/executor/forward/concurrent.rs`

只在 `execute` 的选中分支增加一次调用:

```rust
if let Some(selected) = outcome.selected {
    if selected.disposition == Some(ResponseDisposition::IncompleteAlias) {
        self.metrics.record_incomplete_alias_selected();
    }
    let upstream_idx = selected.upstream_idx;
    self.metrics.record_upstream_adopted(upstream_idx);
    context.set_response(selected.message);
    self.metrics.record_success(start_ms);
    return Ok(self.completion_step());
}
```

`query_upstreams` 无需修改。

### 4.3 `src/plugin/executor/forward/single.rs`

成功且非 bogus 的分支增加 `record_upstream_adopted(0)`:

```rust
context.set_response(res);
self.metrics.record_success(start_ms);
self.metrics.record_upstream_success(0, start_ms);
self.metrics.record_upstream_adopted(0);
```

**bogus 分支不增加该调用。**原因:该分支仍会保留 `record_upstream_success(0, ...)` 和延迟计数(上游确实回包了),但应答被丢弃且查询返回错误,并未"被采用"。这也说明 issue 中"单上游 adopted 自然等于 `success_total`"在配置了 `bogus_answer_ips` 且命中时并不成立,必须显式区分。

### 4.4 `src/plugin/executor/forward/metrics.rs`

**1) `UpstreamMetrics` 新增字段并初始化为 0:**

```rust
pub(super) struct UpstreamMetrics {
    name: String,
    ...
    adopted_total: AtomicU64,
    ...
}
```

`adopted_total` 与 `success_total` / `bogus_total` 一样保持私有,测试通过 `#[cfg(test)]` 计数访问方法断言,不扩大生产代码可见性。

**2) 新增索引保护 helper:**

```rust
#[inline]
pub(super) fn record_upstream_adopted(&self, idx: usize) {
    if let Some(up) = self.upstreams.get(idx) {
        up.adopted_total.fetch_add(1, Ordering::Relaxed);
    }
}
```

**3) `collect()` 在逐上游循环中导出:**

```rust
sink.emit(MetricSample::counter(
    "forward_upstream_adopted_total",
    "Total forward queries whose response from this upstream was selected as the answer returned by the forward plugin.",
    &labels,
    up.adopted_total.load(Ordering::Relaxed),
));
```

沿用 `plugin_tag` / `upstream` 标签构造逻辑,不改变 `upstream_metric_names`。

## 5. 选择模式下的归属行为

| 模式 / 场景 | 选中应答 | adopted 归属 |
|---|---|---|
| `fastest` | 首个非 bogus 的 `Ok` 应答 | 对应 `idx`;若先到 bogus 被跳过,归后续真实应答来源 |
| `balanced` | 首个正向应答;或 negative grace 到期后的负向应答;或全部完成后按 rank 选优 | 实际存入 `best_response` / `best_negative_response` 的上游 |
| `prefer_positive` | 首个正向应答;无正向则等待全部完成后按 rank 选优 | 同上 |
| `consensus`(正向) | 首个正向应答立即胜出 | 该正向上游 |
| `consensus`(负向) | `NXDomain` 或 `NoData` 达到两票后选 `best_negative_response`(最后写入者) | 第二条达成共识的负向应答来源;不是所有投票者都计数 |
| `IncompleteAlias` 被选中 | 作为 `Other` rank=3 候选被选中 | 归属该来源上游,同时现有 `incomplete_alias_selected_total` 递增 |
| 全部失败 / 全部 bogus | 无选中 | 所有上游 adopted 不递增,插件 `error_total` 递增 |
| 单上游普通成功 | 唯一上游应答 | 上游 0 +1 |
| 单上游 bogus 丢弃 | 无选中,返回错误 | adopted 不变(上游 `success_total` 仍 +1) |

补充说明:`consensus` 只对负向应答类别计数,不比较多个正向应答内容;adopted 表示"被选择算法采用",不等价于"答案更正确"。文档中应明确这一点。

## 6. 一致性与语义边界

### 逻辑不变量

对同一 `plugin_tag`:

```text
sum(forward_upstream_adopted_total) == forward_success_total
```

每条成功的 forward 查询恰好使一个上游的 adopted +1;失败查询不增加 adopted。

**采集时序说明:**`collect()` 逐条读取多个原子计数器,在持续流量下某个 scrape 快照中 `sum(adopted)` 与 `forward_success_total` 可能出现瞬时偏差(各自读取时刻不同),这是独立 counter 的正常现象;单元测试在无并发情况下应严格断言相等,线上使用 rate 聚合即可。

### 分母与解读

- 不能用 `forward_upstream_success_total` 反推 adopted,它包含落败回包和 bogus 回包;
- 以 `forward_query_total` 为分母得到的是整体采用率,所有上游之和等于插件成功率,不一定为 100%;
- 以 `forward_success_total` 或 `sum(adopted)` 为分母才是胜出份额,合计 100%;
- 该指标与延迟、success、bogus 指标配合使用:adopted 接近 0 但 success 高的上游说明它持续参与 fan-out 争抢但几乎不赢,是调整上游顺序/裁剪上游的信号。

## 7. 测试方案

测试集中在 `src/plugin/executor/forward/tests.rs` 与 `metrics.rs` 单测。

### 7.1 选择归属测试

| 用例 | 构造 | 断言 |
|---|---|---|
| `fastest` 基础归属 | u0 立即 NXDOMAIN,u1 延迟 20ms 正向 | adopted 为 `[1, 0]`,`success_total = 1` |
| `fastest` 跳过 bogus | u0 立即 bogus A,u1 延迟 20ms 真实 A | adopted 为 `[0, 1]`,bogus `[1, 0]` |
| `balanced` 正向打断负向 grace | u0 立即 NXDOMAIN,u1 20ms 正向 | adopted 为 `[0, 1]`(正向胜出) |
| `balanced` 仅负向 grace 到期 | u0 NXDOMAIN 立即,u1 慢响应/或单负向 | adopted 归属实际负向来源 |
| `balanced` IncompleteAlias 压过负向回退 | u0 CNAME-only 立即,u1 NXDOMAIN 20ms | adopted 为 `[1, 0]`,`incomplete_alias_selected_total = 1` |
| `prefer_positive` 迟到正向胜出 | u0 立即 NXDOMAIN,u1 200ms 正向 | adopted 为 `[0, 1]` |
| `consensus` 负向两票 | u0 NXDOMAIN 0ms,u1 NXDOMAIN 20ms,u2 正向 200ms | adopted 为 `[0, 1, 0]`,选中 u1 的负向应答 |
| `consensus` 负向未达成 | u0 NXDOMAIN,u1 NoData,u2 正向 | 按最终 rank 选优,adopted 与响应内容来源一致 |
| 全部失败 | 两个上游均返回错误 | adopted 全 0,`success_total = 0` |
| 全部 bogus | 两个上游均 bogus A | adopted 全 0,每上游 bogus 各 +1 |
| 选中 IncompleteAlias | `balanced`/`consensus` 选中 CNAME-only | adopted 归属正确且 incomplete 指标同步 +1 |
| 不变量 | 每个成功用例 | `sum(adopted_total) == success_total` |

> 说明:现有 `test_metrics()` 默认提供 `u0`/`u1` 两个上游;`consensus` 三上游测试按现有做法构造三元素 `ForwardMetrics`。

### 7.2 单上游测试

- 正常成功:`upstreams[0].adopted_total = 1`,`success_total = 1`;
- 命中 bogus:`upstreams[0].adopted_total = 0`,`upstreams[0].success_total = 1`,插件 `error_total = 1`。

### 7.3 指标导出测试

在 `metrics.rs` 现有 `CollectSink` 测试基础上:

- 调用 `record_upstream_adopted(0)` 两次、`record_upstream_adopted(1)` 一次;
- 断言 `forward_upstream_adopted_total` 按 `upstream` 标签导出 `("u0", 2)`、`("u1", 1)`;
- 断言未命中的上游也导出 0 值序列,标签包含 `plugin_tag` 与 `upstream`。

### 7.4 质量门

- 聚焦测试:`cargo test forward`(或对应模块过滤);
- 提交前按仓库要求执行 `just check`;
- 若同步修改 WebUI 定义,再执行对应 WebUI typecheck/lint 脚本(取自 `webui/package.json`)。

## 8. 文档与表示层同步

虽然 issue 说明不需要 WebUI/dashboard 改动,但按 `docs/ai/change-impact-matrix.md`,指标契约变更需要同步以下表示层,工作量很小:

1. **API 指标文档**
   - `website/docs/api/metrics.mdx`
   - `website/i18n/en/docusaurus-plugin-content-docs/current/api/metrics.mdx`
   - 增加 `forward_upstream_adopted_total` 列表项。

2. **forward 插件参考**
   - `website/docs/plugin-reference/executor/resolution.mdx`
   - `website/i18n/en/docusaurus-plugin-content-docs/current/plugin-reference/executor/resolution.mdx`
   - 在逐上游指标列表增加该项,并说明:语义、单上游同样计入、bogus 丢弃不计入、两个 PromQL 比例口径。

3. **WebUI 指标标签/help**
   - `webui/lib/plugin-definitions/executor.ts`:`metricLabels` / `metricHelp` 增加 `forward_upstream_adopted_total`;
   - `webui/lib/i18n/locales/zh-CN/plugin-defined.ts`
   - `webui/lib/i18n/locales/en-US/plugin-defined.ts`
   - 不新增卡片或 dashboard 逻辑。

配置 schema、README、示例配置无需修改。

## 9. 性能、兼容性与风险

### 性能

- 成功路径最多增加一次 `AtomicU64::fetch_add(Ordering::Relaxed)`;
- 失败/落败路径零新增操作;
- `collect()` 每个上游多一条 counter 样本,随既有逐上游循环遍历,无额外分配;
- 不进入响应分类或选择循环的内部数据结构额外路径,`select_fastest` 也不做额外扫描。

### 兼容性

- 纯增量指标,不改配置、不改 API 结构、不改现有指标名称/标签;
- 插件 reload 后计数器随 `ForwardMetrics` 重建而从 0 开始,与现有所有 forward counter 行为一致,Prometheus `rate()` 可处理重置;
- 旧仪表盘不受影响;新仪表盘可按 `plugin_tag` + `upstream` 消费。

### 主要风险与缓解

| 风险 | 缓解 |
|---|---|
| 索引与选中 Message 不同步导致归属错位 | 将 `(idx, Message)` 绑定存储,同一分支赋值;用覆盖语义测试覆盖 |
| 单上游漏埋点 | `single.rs` 成功路径显式调用并加正常/bogus 双测试 |
| 把 bogus 回包误算为 adopted | 单上游 bogus 分支不调用;多上游由 `discard_if_bogus` 提前返回,候选状态不含 bogus |
| 误用分母导致"比例之和不等于 100%" | 文档与 help 明确两个口径并给出 PromQL 示例 |
| 持续流量下 scrape 快照不变量瞬时偏差 | 逻辑不变量按单查询成立,文档说明采集非原子,不做硬性报警断言 |
| 误解 consensus 语义 | 文档写明 consensus 仅对负向类别投票,adopted 表示选择结果而非答案质量 |

## 10. 交付范围与验收标准

### 预计改动文件

- `src/plugin/executor/forward/selection.rs`
- `src/plugin/executor/forward/concurrent.rs`
- `src/plugin/executor/forward/single.rs`
- `src/plugin/executor/forward/metrics.rs`
- `src/plugin/executor/forward/tests.rs`
- 上述文档与 WebUI 同步文件

### 验收清单

- [ ] `forward_upstream_adopted_total{plugin_tag, upstream}` 在 `/api/metrics` 导出;
- [ ] 四种选择模式 + 单上游均正确归属;
- [ ] 选中 `IncompleteAlias` 计数;
- [ ] bogus 丢弃、全部失败、落败上游均不计数;
- [ ] 单上游 bogus 场景 adopted 为 0 而 upstream success 为 1;
- [ ] 测试覆盖 `sum(adopted) == forward_success_total` 不变量;
- [ ] `cargo test forward` 与 `just check` 通过;
- [ ] 中英文指标文档、WebUI 标签/help 同步完成。

整体评估:该改动不触碰选择算法与热路径结构,核心是把已经存在于 `JoinSet` 结果的 `idx` 贯穿到 `SelectedResponse` 并在唯一的成功出口记账,风险低、收益明确。
