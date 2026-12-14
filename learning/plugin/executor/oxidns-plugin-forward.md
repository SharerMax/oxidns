# OxiDNS `forward` 插件实现解析

> 分析基线：上游 v1.8.0 分支（`8fbfdaf5`，2026-12-14）· 同步 2026-12-15。
> 代码位置：`src/plugin/executor/forward/`，响应分类复用 `src/core/response.rs`，上游抽象复用 `src/infra/network/upstream/`。
> 生态位概述见 `../oxidns-plugin.md`；本文只描述 v1.8.0 实际行为。

## 1. 插件定位

`forward` 是一个 **executor 插件**，是 OxiDNS 的"出口"：把（可能已被前面插件改写过的）请求转发给配置的上游解析器，把响应写回 `DnsContext`。它不使用 `with_next` 包裹模型（`with_next()` 保持默认 `false`），只通过返回 `ExecStep::Next` / `ExecStep::Stop` 影响序列链走向——前者让链继续（典型用途是转发后继续跑 `cache` 写入、`ipset` 等副作用插件），后者直接短路。

```yaml
# config.yaml 的最小形态
- tag: forward
  type: forward
  args:
    upstreams:
      - addr: "223.5.5.5"

- tag: main_sequence
  type: sequence
  args:
    - exec: $forward
    - exec: accept
```

核心能力：

| 能力 | 实现位置 |
|---|---|
| 单上游直连转发 | `single.rs:61-108` |
| 多上游并发扇出（随机起点 + 固定 fanout） | `concurrent.rs:64-101`、`114-168` |
| 4 种并发响应选择模式（fastest/balanced/prefer_positive/consensus） | `selection.rs:234-389` |
| 查询感知的响应分类（正/负/别名/其他） | 复用 `core/response.rs:63-142` |
| 5 种上游协议（UDP/TCP/DoT/DoQ/DoH） | `infra/network/upstream/` |
| quick setup（`forward 1.1.1.1 8.8.8.8 short_circuit=true`） | `config.rs:101-118`、`factory.rs:95-147` |
| 插件级 + 逐上游两级指标（含 bogus 丢弃计数） | `metrics.rs` |
| 成功后短路（`short_circuit`） | `single.rs:111-119`、`concurrent.rs:105-112` |
| bogus 应答 IP 过滤（inline IP/CIDR + 规则文件，可选启用） | `config.rs:29-57`、`bogus.rs:21-106`、`selection.rs:113-132` |
| 失败日志带上游 tag/addr | `single.rs:93-100`、`concurrent.rs:140-145`、`mod.rs:30-35` |

注意：`forward_edns0opt`（`src/plugin/executor/forward_edns0opt.rs`）是独立插件，处理 EDNS0 OPT 透传，与 `forward` 无代码耦合。

## 2. 代码地图

| 文件 | 行数 | 职责 |
|---|---:|---|
| `mod.rs` | 38 | 模块声明、公共导出、`is_timeout_error` 判定、`upstream_log_name` 日志身份 |
| `config.rs` | 175 | `ForwardConfig` 解析、校验、`concurrent` 钳制、quick setup 参数解析、`bogus_answer_ips` 反序列化、默认上游构造 |
| `factory.rs` | 152 | `ForwardFactory` 注册、单/多上游分支、`BogusAnswerFilter` 构建、`UpstreamBuilder` 调用 |
| `single.rs` | 120 | `SingleDnsForwarder`：单上游直连实现（含 bogus 丢弃） |
| `concurrent.rs` | 169 | `ConcurrentForwarder`：多上游并发实现 + `JoinSet` 任务编排 + 失败汇总 |
| `bogus.rs` | 262 | `BogusAnswerFilter`：IP/CIDR/规则文件编译、应答地址匹配、相关单测 |
| `selection.rs` | 445 | `ResponseSelectionMode` 枚举、`SelectionState`/`SelectionOutcome` 状态机、4 种选择算法、bogus 前置丢弃 |
| `metrics.rs` | 326 | `ForwardMetrics`/`UpstreamMetrics` 原子计数器（含 bogus）+ `MetricSource` 导出 |
| `tests.rs` | 1217 | 配置解析、工厂分支、4 种选择模式、bogus 过滤、指标行为的单元测试 |

运行时结构：

| 结构 | 关键点 |
|---|---|
| `ForwardConfig` | `upstreams: Vec<UpstreamConfig>`（必填非空）+ `concurrent: Option<usize>` + `response_selection`（默认 `balanced`）+ `bogus_answer_ips: Option<Value>`（缺省不启用过滤）+ `short_circuit: bool`（默认 `false`）（`config.rs:17-42`） |
| `BogusAnswerFilter` | `ip_rules: Option<IpPrefixMatcher>`；`from_value` 启动期编译 inline 规则与 `&file` 规则文件，空规则集报错（`bogus.rs:21-58`、`66-106`） |
| `SingleDnsForwarder` | `tag` + `Box<dyn Upstream>` + `short_circuit` + `bogus` + `Arc<ForwardMetrics>`（`single.rs:25-39`） |
| `ConcurrentForwarder` | `tag` + `active_concurrent: usize`（创建期固定）+ `Vec<Arc<dyn Upstream>>` + `short_circuit` + `response_selection` + `bogus` + `Arc<ForwardMetrics>`（`concurrent.rs:25-42`） |
| `SelectionState<'a>` | 选择过程累积状态：question、`filter`、`metrics`、正/负答案槽位、投票计数、最后错误/超时标记、`bogus_dropped`（`selection.rs:69-86`） |
| `SelectionOutcome` | 单轮并发选择结果：`selected` / `last_error` / `timed_out` / `bogus_dropped`（`selection.rs:58-67`） |
| `SelectedResponse` | `message: Message` + `disposition: Option<ResponseDisposition>`（Fastest 模式恒为 `None`）（`selection.rs:52-56`） |
| `ForwardMetrics` | 插件级 8 个计数器 + 按上游索引对齐的 `Vec<UpstreamMetrics>`（每个上游 7 个计数器），全部 `Relaxed` 原子（`metrics.rs:17-26`、`50-62`） |

常量（`config.rs:12`、`selection.rs:19-21`）：

| 常量 | 值 | 含义 |
|---|---|---|
| `MAX_CONCURRENT_QUERIES` | 32 | 扇出上限（`config.rs:12`） |
| `BALANCED_NEGATIVE_GRACE` | 100ms | balanced 模式负答案宽限期（`selection.rs:19`） |
| `CONSENSUS_NEGATIVE_VOTES` | 2 | consensus 模式负答案所需同型票数（`selection.rs:20`） |
| `NEGATIVE_RESPONSE_RANK` | 2 | 负答案的响应排名（`selection.rs:21`） |
| `MAX_CNAME_HOPS` | 16 | 响应分类的 CNAME 链深度上限（`core/response.rs:18`） |

## 3. 配置与工厂创建路径

`ForwardFactory` 通过 `#[plugin_factory("forward")]` 静态注册（`factory.rs:25`），声明了 `create`（完整 YAML args）和 `quick_setup`（CLI/API 内联表达式）两条创建路径。

```mermaid
flowchart TD
    F["ForwardFactory::create<br/>parse_forward_config"] --> P{"args 存在且<br/>反序列化为 ForwardConfig?"}
    P -->|"否"| E1["Err: plugin 错误"]
    P -->|"是"| V["validate_forward_config<br/>upstreams 非空 + 逐个 validate_addr"]
    V -->|"失败"| E1
    V -->|"通过"| BO["BogusAnswerFilter::from_value<br/>编译 inline IP/CIDR + 加载规则文件"]
    BO -->|"失败"| E1
    BO --> B{"upstreams.len() == 1?"}
    B -->|"是"| S["SingleDnsForwarder<br/>Box&lt;dyn Upstream&gt; + bogus"]
    B -->|"否"| C["resolve_active_concurrent<br/>clamp(1..=32) 且 ≤ 上游数"]
    C --> C2["逐个 build_upstream → Arc&lt;dyn Upstream&gt;"]
    C2 --> C3["ConcurrentForwarder<br/>response_selection + bogus 按配置"]
    S --> M["upstream_metric_names<br/>tag 或 raw_addr，重复加 #idx"]
    C3 --> M
    M --> U["UninitializedPlugin::Executor"]
```

要点：

- `args` 整体缺失或反序列化失败直接报错（`config.rs:59-67`）；`upstreams` 为空或地址非法报错（`config.rs:69-86`）。
- `concurrent` 缺省为 1，钳制到 `1..=32` 且不超过上游数（`config.rs:92-99`）——即**多上游配置默认也是串行查询**，只有显式配置 `concurrent ≥ 2` 才并发扇出。
- `bogus_answer_ips` 是**可选**字段：既可为单个字符串（逗号/空白分隔），也可为字符串列表；元素支持 IP、CIDR 和 `&file` 规则文件，但不支持 `$provider` 引用；显式 `null` 与空白串会报错；**省略该字段则完全不扫描 answer 段**（`config.rs:29-57`、`bogus.rs:26-106`、`factory.rs:37-40`）。
- 上游构建走 `UpstreamBuilder::with_upstream_config`（`factory.rs:150-152`），地址解析、协议探测、bootstrap、代理全部在初始化期完成，请求热路径只做查询。
- **quick setup 例外**：多上游 quick setup 的 `concurrent` 传 `Some(MAX_CONCURRENT_QUERIES)`（`factory.rs:135-138`），即 `forward 223.5.5.5 8.8.8.8` 形式默认全量并发（仍被上游数钳制），与 YAML 路径默认 1 不同；quick setup 使用 `BogusAnswerFilter::default()`，不启用 bogus 过滤。
- quick setup 参数支持尾缀循环剥离：`forward 1.1.1.1 8.8.8.8 short_circuit=true` → 两个上游 + 短路；非法值（如 `short_circuit=yes`）报错（`config.rs:101-152`）。quick setup 的上游只用默认 `UpstreamConfig`（`config.rs:154-175`），不支持 bootstrap/代理/bogus 等字段。

## 4. 生命周期

```mermaid
flowchart LR
    F["ForwardFactory::create / quick_setup<br/>构建 Upstream 与 BogusAnswerFilter<br/>（含探测/bootstrap/代理）"] --> I["Plugin::init"]
    I --> I1["register_metric_source"]
    I1 --> R["运行期：execute"]
    R --> D["Plugin::destroy"]
    D --> D1["unregister_metric_source"]
```

生命周期极简：没有后台任务、没有延迟初始化、没有 reload 钩子。所有可能失败的工作（地址解析、连接池建立、bootstrap 配置、bogus 规则编译）都在工厂创建期完成，`init` 只注册指标源，`destroy` 注销指标源（`single.rs:47-55`、`concurrent.rs:50-58`）。

## 5. 请求主路径

### 5.1 单上游：`SingleDnsForwarder::execute`

```mermaid
sequenceDiagram
    participant Q as sequence 链
    participant F as SingleDnsForwarder
    participant M as ForwardMetrics
    participant U as Upstream（池化）

    Q->>F: execute(context)
    F->>M: record_query_start() / record_upstream_start(0)
    F->>U: query(request.clone())
    Note over U: QueryDeadline = timeout（默认 5s）<br/>inner_query 或 deadline.run 兜底
    alt Ok(res) 且 bogus 命中
        U-->>F: res
        F->>M: record_upstream_success(0) / record_bogus_answer(0) / record_error
        Note over F: debug 日志带 tag/addr/answer_ip
        F-->>Q: Err("discarded bogus answer from upstream ...")
    else Ok(res) 正常
        U-->>F: res
        F->>M: record_success / record_upstream_success
        F->>Q: context.set_response(res)<br/>+ completion_step()
    else Err(e)
        U-->>F: e
        F->>M: record_error(timeout = 字符串含 "timeout")<br/>record_upstream_error
        Note over F: warn 日志带 upstream_log_name = tag(addr) 或 raw_addr
        F-->>Q: Err(DnsError::plugin)
    end
    Note over F,Q: completion_step：<br/>short_circuit ? Stop : Next
```

要点：

- 单上游路径**不做响应分类**——`disposition` 概念不存在，`forward_incomplete_alias_selected_total` 恒不增长（`tests.rs:422`）。
- **bogus 分支**（`single.rs:66-84`）：上游确实应答，因此保留 `forward_upstream_success_total` 与延迟计数，但应答地址命中 `bogus_answer_ips` 时丢弃该应答，同时记 `forward_bogus_answer_total` 与逐上游 `forward_upstream_bogus_total`，插件级记一次 `error_total`；debug 日志带 `plugin_tag`、`upstream`（`raw_addr`）、`question`、`answer_ip`（`bogus.rs:45-52`、`single.rs:73-79`）。
- 请求体 `request.clone()` 一份；响应 Message 通过 `context.set_response` 移入上下文。
- 失败时直接返回 `Err`，sequence 引擎收到 `Err` 会中断整条链（`chain.rs:196-228`），后续 `exec` 不再执行，请求以失败上抛给 server。失败 warn 日志用 `upstream_log_name()` 输出 `tag(addr)` 或裸 `addr`（`mod.rs:30-35`、`single.rs:93-100`）。

### 5.2 多上游：`ConcurrentForwarder::execute`

```mermaid
sequenceDiagram
    participant Q as sequence 链
    participant F as ConcurrentForwarder
    participant J as JoinSet
    participant S as select_response
    participant M as ForwardMetrics

    Q->>F: execute(context)
    F->>M: record_query_start()
    F->>F: start_idx = rand(0..total)
    loop i in 0..active_concurrent
        F->>J: spawn((start_idx+i) % total 号上游查询)
    end
    J->>M: 每任务自记 upstream start/success/error(+timeout)；失败 warn 带 upstream_log_name
    F->>S: select_response(join_set, active_concurrent, question, mode, filter, metrics)
    Note over S: question：Fastest 模式传 None（不分类）<br/>其余模式传 request.first_question()<br/>bogus 应答在分类前丢弃并即时计数
    S-->>F: SelectionOutcome{selected, last_error, timed_out, bogus_dropped}
    alt Some(selected)
        F->>M: disposition == IncompleteAlias ? record_incomplete_alias_selected
        F->>M: record_success
        F->>Q: context.set_response + completion_step()
    else None
        F->>M: record_error(timed_out)
        Note over F: err 合并 transport error 与 bogus 丢弃数<br/>bogus_dropped == 0 时才输出 warn
        F-->>Q: Err("forward plugin 'TAG' failed across all<br/>concurrent upstreams: ...")
    end
```

要点：

- **随机起点轮转**：`start_idx = rand::rng().random_range(0..total_upstreams)`，第 i 个任务查 `(start_idx + i) % total_upstreams` 号上游（`concurrent.rs:125-131`）。这是唯一的负载分散机制——没有健康检查、权重或失败降级；每个上游每轮至多被查询一次，失败不重试。
- 每个上游任务在子任务内部自记 `upstream` 级指标，主任务只记插件级指标（`concurrent.rs:133-146`）；失败 warn 同样带上游 tag/addr（`mod.rs:30-35`）。
- 任务数固定为 `active_concurrent`（创建期钳制后 ≤ 上游数），不会按失败情况动态补发。
- `JoinError`（子任务 panic/取消）被当作普通错误记录，不算 timeout（`selection.rs:166-168`、`414-417`）。
- **失败文案合并 bogus 信息**（`concurrent.rs:76-87`）：若有传输错误且丢弃数 > 0，追加 `also dropped N bogus answer(s)`；若无传输错误但丢弃数 > 0，报 `all responses contained bogus addresses (N dropped)`；两者都无才是 `"no upstream response"`。完整错误带插件 tag（`concurrent.rs:97-100`），且仅当 `bogus_dropped == 0` 时输出 warn——避免策略性丢弃被误报为故障（`concurrent.rs:89-96`）。

## 6. 并发响应选择（selection.rs）

### 6.1 响应分类基础

选择算法依赖 `core/response.rs::classify_response` 把每个响应映射为 `ResponseDisposition`，再映射为四档排名（`selection.rs:438-445`）：

| ResponseDisposition | 排名 | ResponseClass | 判定要点（`core/response.rs:63-142`） |
|---|---:|---|---|
| `CompletePositive` | 4 | Positive | 请求的 RR 类型存在于 QNAME 或 CNAME 链末端 |
| `IncompleteAlias` | 3 | Other* | 只证明了别名存在（如 CNAME 有但末端无 A 记录），未证明最终答案 |
| `DefinitiveNegative(kind)` | 2 | Negative | NXDomain；或 NoError 且（空 answers 或 negative SOA）→ NxDomain/NoData |
| `Other` | 1 | Other | 响应 question 不匹配、非 NoError/NXDomain rcode、CNAME 冲突/循环、Chaos 类记录等 |

> *`IncompleteAlias` 的 `ResponseClass` 是 `Other`，**不投负票**——只有 `DefinitiveNegative` 才计入 `negative_votes`/`nxdomain_votes`/`nodata_votes`（`selection.rs:139-147`、`222-231`）。

分类遍历 CNAME 链最多 16 跳，冲突别名（同一 owner 两个不同 target 且无请求类型记录）和链环都判为 `Other`；请求 RR 与冲突别名同 owner 时 RR 胜出。

### 6.2 状态机的汇总规则

`SelectionState`（`selection.rs:69-232`）维护两个答案槽位：

- **正答案槽** `best_response`：仅当新响应排名 ≥ 当前排名时替换（同级后者覆盖前者）；
- **负答案槽** `best_negative_response`：每个负响应直接覆盖（保留最后一个），同时按 `NxDomain`/`NoData` 分别计票。

最终裁决 `take_selected_response`（`selection.rs:170-183`）：

```mermaid
flowchart TD
    A["best_response_rank ≥ 2?<br/>（Positive 或 IncompleteAlias 存在）"] -->|"是"| B["返回 best_response"]
    A -->|"否（None 或仅 Other）"| C{"best_negative 存在？"}
    C -->|"是"| D["返回 best_negative<br/>（负答案胜过 Other）"]
    C -->|"否"| E["返回 best_response（Other）<br/>可能为 None"]
```

即优先级为 **Positive / IncompleteAlias > DefinitiveNegative > Other**。

**bogus 前置丢弃**：`discard_if_bogus`（`selection.rs:113-132`）在分类之前运行；命中规则的应答不会成为候选、不会投票、不会进入排名槽位，也不会启动负答案宽限期。丢弃在发生的那一刻就记两级指标并累加 `bogus_dropped`，因此即便后续 `abort_all()` 取消其余任务，计数也不会丢（`record_response` 在 `selection.rs:134-159`，`SelectionOutcome` 的 `finish*` 在 `194-220`）。

### 6.3 四种选择模式

```mermaid
flowchart TD
    M["select_response"] -->|"Fastest"| F1["select_fastest"]
    M -->|"Balanced（默认）"| F2["select_balanced"]
    M -->|"PreferPositive"| F3["select_prefer_positive"]
    M -->|"Consensus"| F0{"active_concurrent &lt; 2?"}
    F0 -->|"是"| F3
    F0 -->|"否"| F4["select_consensus"]
```

**Fastest**（`selection.rs:256-285`）——第一个到达的**非 bogus** 成功响应立即胜出，`abort_all()` 取消其余任务；transport 错误永远不"胜出"。bogus 应答走 `discard_if_bogus` 后 `continue`（`selection.rs:266-268`），继续等下一个任务。完全不分类响应（question 传 `None`），因此别名指标也不适用。

**Balanced**（默认，`selection.rs:307-356`）——用 `tokio::select!` 在"等下一个响应"与"100ms 负答案宽限期"之间竞争：

```mermaid
flowchart TD
    L["select! 等待"] -->|"join_next 到响应"| H["completed += 1"]
    H --> C{"响应类别？<br/>bogus 已被丢弃"}
    C -->|Positive| W["abort_all → 返回正槽（finish_success）"]
    C -->|Negative| N{"全部任务已完成？"}
    N -->|"是"| FIN["finish：按 6.2 裁决"]
    N -->|"否"| G{"首个负票？<br/>negative_votes == 1"}
    G -->|"是"| R["重置宽限计时器 = now+100ms"]
    G -->|"否"| L
    R --> L
    C -->|Other| O{"全部完成？"}
    O -->|"是"| FIN
    O -->|"否"| L
    L -->|"宽限期到（须 negative_votes > 0）"| W2["abort_all → finish_success<br/>（此时正槽为空或仅 Other，实际返回负槽）"]
    L -->|"join_set 空且全部完成"| FIN
```

要点：

- 宽限计时器在**第一个负答案到达时**启动，后续负答案不重置；100ms 内等不到 Positive 就带负答案返回。
- 守卫条件 `if state.negative_votes > 0`（`selection.rs:350`）保证没有负票时计时器永不触发。
- IncompleteAlias 属于 `Other`，不触发宽限、不会提前返回，balanced 会继续等正答案（`tests.rs:620`、`643`）。
- 全部任务完成（`completed >= active_concurrent`）时无条件立即裁决，不再等宽限。
- 宽限期返回走 `finish_success()`，会清掉 `last_error`/`last_timeout`——即使此前的错误被负答案"救回"，也不再计为插件级失败。

**PreferPositive**（`selection.rs:287-305`）——正答案立即胜出；负答案与其他响应都继续等待，直到全部任务完成后统一裁决。是最保守、通常最慢的模式，但最大化"宁缺毋滥"。

**Consensus**（`selection.rs:358-389`）——正答案立即胜出；**同型**负票（NXDomain 或 NoData 任一计数）达到 2 时 `abort_all` 并返回负答案：

```mermaid
flowchart TD
    L["等下一个响应"] --> C{"响应类别？<br/>bogus 已被丢弃"}
    C -->|Positive| W["abort_all → 返回正槽"]
    C -->|Negative| V{"nxdomain_votes ≥ 2<br/>或 nodata_votes ≥ 2？"}
    V -->|"是"| W2["abort_all → finish_negative_success<br/>（只取负槽，忽略 IncompleteAlias）"]
    V -->|"否"| L
    C -->|Other| L
    L -->|"全部完成"| FIN["finish：按 6.2 裁决"]
```

要点：

- 票型分歧（1 × NXDomain + 1 × NoData）不算共识，继续等（`tests.rs:807`）。
- CNAME-only 响应（无 SOA）不是负票（`tests.rs:837`）；CNAME + negative SOA 判 NoData，是负票（`tests.rs:894`）。
- `finish_negative_success` 只取负槽：即便已收到 IncompleteAlias，共识负答案仍胜出（`tests.rs:774`）。
- fanout < 2 时直接退化为 PreferPositive（`selection.rs:365-368`）。

四种模式的取舍总结：

| 模式 | 正答案 | 负答案 | 延迟特征 | 典型场景 |
|---|---|---|---|---|
| `fastest` | 第一个胜出 | 第一个胜出 | 最低 | 追求极速，接受偶发误判 |
| `balanced`（默认） | 立即胜出 | 等首个负票后 100ms 宽限 | 低 | 通用默认 |
| `prefer_positive` | 立即胜出 | 等全部完成 | 最高 | 上游质量参差，宁慢勿错 |
| `consensus` | 立即胜出 | 同型 2 票即返回 | 中 | 多上游交叉验证，防单点污染 |

## 7. 上游查询与协议

`Upstream` trait（`infra/network/upstream/traits.rs:17-111`，`query_with_deadline` 在 `:63`）对 forward 暴露的契约非常窄：

```mermaid
flowchart TD
    Q["upstream.query(message)"] --> D["QueryDeadline::new(timeout)<br/>timeout 默认 5s"]
    D --> HD{"handles_query_deadline？<br/>（池化实现 = true）"}
    HD -->|"是"| IQ["inner_query(message, deadline)<br/>实现方自管超时"]
    HD -->|"否"| RUN["deadline.run(inner_query)<br/>超时兜底 → timeout_error"]
```

`UpstreamConfig` → `ConnectionInfo` 的转换（`upstream/config.rs:364-534`）在工厂创建期完成，要点：

| 协议 | scheme | 默认端口 |
|---|---|---|
| UDP | `udp://` 或无前缀裸地址 | 53 |
| TCP | `tcp://` / `tcp+pipeline://` | 53 |
| DoT | `tls://` / `tls+pipeline://` | 853 |
| DoQ | `quic://` / `doq://` | 853 |
| DoH | `https://` / `doh://` / `h3://`（强制 HTTP/3） | 443 |

- **bootstrap 与 dial_addr 互斥**：`dial_addr`（直连 IP，保留 SNI）优先，配置了 `dial_addr` 时 `bootstrap` 被忽略并告警；主机名既无 `bootstrap` 也无 `dial_addr` 时回退到 outbound profile 的 resolver，最后才依赖系统解析器。
- **SOCKS5 代理**：本地 `socks5` 字段优先于 outbound profile；仅 TCP/DoT/DoH(h2) 生效，UDP/DoQ/DoH(h3) 配置了也会被忽略。
- 连接复用由池层（`pool/`、`pooled.rs`）负责，`idle_timeout`/`max_conns`/`min_conns` 控制池行为；`enable_pipeline` 支持 TCP/DoT 单连接多路并发。

forward 插件自身对协议无感知——它只持有 `Box<dyn Upstream>` / `Arc<dyn Upstream>` 并调用 `query()`。

## 8. 可观测性

两级指标（`metrics.rs:163-262`），labels 均含 `plugin_tag`：

| 指标 | 级别 | 说明 |
|---|---|---|
| `forward_query_total` | 插件 | execute 调用次数 |
| `forward_success_total` | 插件 | 成功设置响应次数 |
| `forward_error_total` / `forward_timeout_total` | 插件 | 失败/超时次数 |
| `forward_incomplete_alias_selected_total` | 插件 | 选择算法选中 IncompleteAlias 的次数（仅选择感知的并发模式） |
| `forward_bogus_answer_total` | 插件 | 应答地址命中 `bogus_answer_ips` 而被丢弃的上游响应数（单/多上游都计） |
| `forward_latency_count` / `forward_latency_sum_ms` | 插件 | 延迟统计（count+sum，自算均值） |
| `forward_upstream_query_total` 等 7 项 | 上游 | 同构的逐上游计数，含 `forward_upstream_bogus_total` |

- 上游 label 值取 upstream `tag`，缺省用 `raw_addr`；重复时追加 `#<idx>` 保证序列唯一（`metrics.rs:265-282`）。名称集合启动期固定，符合指标层低基数约束。
- `record_bogus_answer(idx)` 在丢弃**发生的那一刻**同时递增插件级 `bogus_answer_total` 与对应上游的 `bogus_total`，因此取消选择也不会丢计数（`metrics.rs:144-151`、`selection.rs:117-132`）。
- 全部为 `Relaxed` 原子，热路径零锁；时间源统一走 `AppClock::elapsed_millis()`。
- `init` 注册、`destroy` 注销 `MetricSource`（`single.rs:47-55`、`concurrent.rs:50-58`）。

## 9. 错误处理语义

- **timeout 判定靠字符串匹配**：`is_timeout_error` 检查错误文本的小写形式是否包含 `"timeout"`（`mod.rs:23-25`），用于拆分 `error_total` 与 `timeout_total`。上游错误文案变化会误分类（见第 12 节）。
- **失败即失败**：单上游 Err、多上游全失败都返回 `Err(DnsError::plugin(...))`。sequence 引擎传播该错误并中断链（`chain.rs:196-228`）——forward 之后排队的 `accept`、cache 写入等都不会执行。
- **bogus 丢弃是策略性失败**：单上游命中 bogus 直接返回 Err，并保留上游 success/latency、记 bogus 与插件级 error（`single.rs:66-84`）；并发路径下若最终仍有其他应答被选中则记 success，bogus 丢弃只进入 `bogus_dropped` 与两级指标，且 `bogus_dropped > 0` 时不输出失败 warn（`concurrent.rs:76-100`）。
- **部分成功不是失败**：只要选择算法返回了任一响应（哪怕全部上游中只有 1 个成功），就计 `success_total`；`last_error` 信息只保留在日志里。
- **`finish_success` 吞错误**：balanced 宽限期命中、任何模式的正答案提前返回路径都会清空 `last_error`/`last_timeout`，插件级指标只记成功（`selection.rs:204-220`）。

## 10. 测试覆盖（tests.rs）

| 测试组 | 代表用例 |
|---|---|
| 配置校验 | 空 upstreams 拒绝、非法 addr 拒绝、域名上游地址不解析也接受（`tests.rs:229-260`） |
| 配置解析 | `short_circuit` / `response_selection` 默认值与显式值、`bogus_answer_ips` 接受（`tests.rs:273-315`、`925`） |
| quick setup | `short_circuit` 尾缀解析、非法值报错、多上游接受（`tests.rs:261-339`） |
| concurrent 钳制 | 默认 1、上限为上游数、上限 32（`tests.rs:340-357`） |
| 单上游行为 | 成功设响应、short_circuit 返回 Stop、错误/超时指标、不适用别名指标（`tests.rs:358-443`） |
| 并发行为 | 成功短路、NoError 胜过早期 SERVFAIL、无优选时返回最后非优选 rcode（`tests.rs:445-572`） |
| Fastest | 早期 NXDomain 直接返回（`tests.rs:573`） |
| Balanced | 负答案后短暂等待、CNAME-only 后等完整答案、CNAME-only 胜过负答案兜底（`tests.rs:597-669`） |
| PreferPositive | 迟到正答案胜出、CNAME-only 相关边界（`tests.rs:670-742`） |
| Consensus | 2 票返回、票型分歧等待、CNAME-only 不计票、CNAME+SOA 计 NoData（`tests.rs:743-918`） |
| bogus 过滤 | `bogus_answer_ips` 配置校验、空规则拒绝；单/多上游丢弃、Fastest/Consensus/Balanced 跳过、取消时计数保留、全 bogus 与混合错误文案（`tests.rs:919-1217`；`bogus.rs:108-262`） |

测试通过 mock `Upstream`（可控延迟/rcode/错误注入/应答 IP，`tests.rs:40-162`）覆盖选择算法的时序行为，不依赖真实网络。

## 11. 设计要点与热路径考量

- **创建期重、热路径轻**：地址探测、bootstrap、代理、连接池、bogus 规则编译都在 `create` 完成；热路径只有 `request.clone()`（每任务一份）、JoinSet spawn、原子计数。
- **bogus 过滤是 opt-in 且前置**：未配置 `bogus_answer_ips` 时 `BogusAnswerFilter::ip_rules` 为 `None`，`bogus_answer_ip` 立即返回（`bogus.rs:45-52`），answer 段零扫描；配置后则在分类前丢弃，避免 bogus 应答污染候选、投票与宽限期。
- **`#[hotpath::measure]`** 标注两个 `execute`（`single.rs:60`、`concurrent.rs:63`），纳入性能剖析。
- **无重试、无健康检查**：fanout 内每个上游至多尝试一次；失败上游与成功上游在下一轮查询中概率均等。可用性靠多上游并发 + 选择模式兜底。
- **abort_all 收敛**：任何"提前返回"路径（正答案、宽限期、共识达成）都先 `abort_all()`，避免僵尸任务继续占用连接池；bogus 计数在丢弃时即时落账，不受取消影响。
- **克隆换隔离**：JoinSet 任务各自持有 `Message` 克隆与 `Arc` 克隆，无共享可变状态，选择状态集中在主任务的 `SelectionState`。
- **资源上限显式**：fanout ≤ 32（`MAX_CONCURRENT_QUERIES`，`config.rs:12`），连接池默认 ≤ 64（`ConnectionInfo::DEFAULT_MAX_CONNS_SIZE`，`upstream/config.rs:312`），pipeline 单连接默认负载 ≤ 64（`DEFAULT_MAX_CONNS_LOAD`，`upstream/config.rs:311`），CNAME 分类 ≤ 16 跳，防放大。

## 12. 观察与潜在问题

1. **错误消息与实际不符**：`args` 缺失时的报错文案为 "requires 'concurrent' and 'upstreams' configuration"（`config.rs:60-62`），但 `concurrent` 实际是可选字段且缺省 1；该文案只在 `args` 整体缺失时触发，容易误导排障。
2. **timeout 判定脆弱**：`is_timeout_error` 靠错误字符串包含 `"timeout"`（`mod.rs:23-25`）。上游实现若改用 "deadline exceeded" 等措辞，超时会被误计入普通 `error_total` 而非 `timeout_total`。更稳妥的做法是让错误类型携带结构化的超时标志（`QueryDeadline::timeout_error()` 已有类型化路径可利用）。
3. **quick setup 与 YAML 默认行为不一致**：多上游 quick setup 默认全量并发（`factory.rs:135-138`），YAML 路径默认 `concurrent: 1`（串行）。两者都会被文档读者按"默认 1"预期理解，quick setup 的隐式高扇出容易被忽略。
4. **balanced 宽限与共识阈值硬编码**：100ms 宽限期（`selection.rs:19`）与 2 票共识（`selection.rs:20`）不可配置，跨地域高延迟部署无法调优。
5. **随机起点无粘性**：每次查询独立随机选起点，同一客户端的连续查询可能命中不同上游；没有会话亲和或"上次最快的上游优先"记忆。
