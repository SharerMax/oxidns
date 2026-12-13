# OxiDNS `load_balance` 插件实现解析

> 分析基线：main v1.7.1（`ad2046d3`）· 2026-11-14。当前分支 `learning-doc`（`460de4ed`，2026-12-11）中本文涉及的文件与基线逐字节一致。
> 代码位置：`src/plugin/executor/load_balance/`（`mod.rs` 140 行、`selection.rs` 173 行、`config.rs` 70 行、`metrics.rs` 65 行、`tests.rs` 225 行，均含测试）。
> 注册方式：`#[plugin_factory("load_balance")]`（`mod.rs:77`）；模块声明无 feature 门控（`src/plugin/executor/mod.rs:60`），因此 minimal / standard / full bundle 都会编译并注册它。`src/build_info.rs:235` 的断言只校验默认构建的清单里确有此类型。
> 生态位概述见 `../oxidns-plugin.md`，sequence 的编排语义见 `oxidns-plugin-sequence.md`；本文展开 `load_balance` 自身。
> 本文只描述当前代码实际行为；边界与注意点集中在第 12 节。

## 1. 插件定位

`load_balance` 是一个 **executor 插件**：每次调用从配置好的候选执行器中**选一个**，把同一个 `DnsContext` 交给它执行；不做健康检查、不重试、不改 DNS 报文。它回答的是"这条解析链走哪个分支"，而不是"哪个上游最快/最健康"。

```yaml
- tag: balance_main
  type: load_balance
  args:
    strategy: weighted_random        # round_robin（默认）| random | weighted_random
    executors:
      - exec: seq_dns_a
        weight: 3
      - exec: seq_dns_b
        weight: 1
```

职责边界（`mod.rs:4-12`）：

| 能力 | 归属 | 与本插件的关系 |
|---|---|---|
| 上游并发 / 竞速 / 超时切换 | `forward`、`fallback` | 不参与；本插件只选择**一个**目标执行一次 |
| 按延迟优选 A/AAAA 记录 | `ip_selector` | 不参与；那是响应整形器 |
| 双栈互斥 | `prefer_ipv4` / `prefer_ipv6` | 不参与；它们改写记录类型而非分流链 |
| 按域名/客户端分流 | `sequence` + matcher/provider | 不参与；`load_balance` 是无条件分发 |
| 每次调用选一条完整子链执行 | **本插件** | 目标通常是 `sequence`，把整套中间件包在里面 |

```mermaid
flowchart LR
    Q["请求进入 sequence 主链"] --> B["load_balance 节点<br/>选一个分支索引"]
    B --> T1["分支 A: 完整 sequence<br/>ECS -> cache -> forward"]
    B --> T2["分支 B: 完整 sequence<br/>ECS -> cache -> forward"]
    B --> T3["分支 C: 单个 executor<br/>black_hole / mark / ..."]
    T1 --> M["分支写 context 与 response"]
    T2 --> M
    T3 --> M
    M --> N["返回 Next / Stop<br/>交回外层链"]
```

设计上的三条硬约束：

1. **只选一次、只跑一个**：`execute()` 里一次 `select()`、一次 `execute_with_next(..., None)`（`mod.rs:62-65`），没有重试循环。
2. **目标必须自行完整**：传给目标的 continuation 是 `None`，所以 `cache` / `ecs_handler` / `fallback` 这类包裹式插件必须和自己的下游一起写在目标 `sequence` 里。
3. **启动期完成解析**：目标 tag 在 `create()` 里解析成 `Arc<dyn Executor>`，请求期只有数组下标、原子计数和一次动态分发。

## 2. 代码地图

| 文件 | 行数 | 职责 |
|---|---:|---|
| `mod.rs` | 140 | `LoadBalance` 实例、`Plugin`/`Executor` 实现、工厂注册、依赖声明与 `create()` |
| `selection.rs` | 173 | `Strategy`、`Selector`（轮询游标 / 随机 / 权重前缀和）及其 4 个单测 |
| `config.rs` | 70 | YAML 解析与字段校验（非空、tag 形态、去重、权重范围） |
| `metrics.rs` | 65 | 每目标两个原子计数器，`MetricSource` 实现 |
| `tests.rs` | 225 | 5 个单元测试：配置校验、子调用/上下文、错误传播、取消、指标 |

运行时结构（`mod.rs:35-40`、`selection.rs:20-27`、`metrics.rs:8-19`）：

| 结构 | 关键点 |
|---|---|
| `LoadBalance` | `targets: Vec<Arc<dyn Executor>>` + `selector: Selector` + `metrics: Arc<LoadBalanceMetrics>` |
| `Selector` | `strategy`、`count`、`cursor: AtomicUsize`、`cumulative_weights: Vec<u64>`、`total_weight: u64`；仅加权随机时构造前缀和数组 |
| `Strategy` | `round_robin`（默认）/ `random` / `weighted_random`，serde snake_case |
| `Config` / `TargetConfig` | `strategy` 默认 `round_robin`；`executors` 必填且非空；每项 `exec: String`、`weight: u32`（默认 1） |
| `LoadBalanceMetrics` | 插件 tag + 按目标排列的 `TargetMetrics{executor, selected, errors}`；两个 `AtomicU64` |

## 3. 配置与校验

| 字段 | 默认 | 校验 | 代码位置 |
|---|---|---|---|
| `strategy` | `round_robin` | 只能是三种枚举值；未知值 serde 报错 | `selection.rs:11-18`、`config.rs:14-15` |
| `executors` | 必填 | 必须是序列且非空；字符串形式（如 `[first]`）解析失败 | `config.rs:16,43-45` |
| `executors[].exec` | 必填 | 非空、无空白字符、不以 `$` 开头、同一实例内不重复 | `config.rs:47-61` |
| `executors[].weight` | `1` | `u32` 且 > 0；负数、小数、超 32 位都拒绝 | `config.rs:22-24,62-66` |
| 前缀和总量 | — | `checked_add` 溢出即报错（实际需要极多分支才会触发） | `selection.rs:38-44` |

几点容易忽略的语义：

- **不支持 quick setup**：`exec` 不允许 `$` 前缀，也不允许空白；工厂没有实现 `get_quick_setup_dependency_specs()`。要写复杂分支就定义独立的 `sequence` 插件。
- **未知字段不会报错**：`Config` 没有 `deny_unknown_fields`，拼错的键（例如 `strategies:`）会被静默忽略，策略退回默认值。这与 `ip_selector` 的严格校验不同。
- **校验分两层**：依赖图分析只看"结构上像 tag"的 `exec` 字符串（`mod.rs:81-107`）；格式/范围校验发生在 `create()` 的 `Config::parse()`。因此 `oxidns check`（`config::validate_file` → `analyze_configuration`，`src/config/mod.rs:51-57`）能抓到"目标不存在/类别不对/自引用/成环"，但**抓不到** `weight: 0`、重复 tag、非法策略——这些要到启动时才失败。

## 4. 启动、依赖注入与生命周期

```mermaid
sequenceDiagram
    participant CFG as 配置
    participant REG as PluginRegistry
    participant F as LoadBalanceFactory
    participant C as PluginInitContext
    participant P as LoadBalance 实例
    participant MET as 全局指标注册表
    CFG->>F: get_dependency_specs
    F->>REG: 为每个 executors[i].exec 声明 executor 依赖<br/>field = args.executors[i].exec
    REG->>REG: 图校验 + 拓扑排序
    F->>F: create: Config::parse 校验字段
    F->>F: Selector::new 构建游标/前缀和
    loop 每个目标
        F->>C: executor(field, tag)
        C->>REG: 查实例并核对类别
        REG-->>F: 目标的 Arc 句柄
    end
    F->>F: 构建 LoadBalanceMetrics<br/>并组装 LoadBalance
    REG->>P: Plugin::init
    P->>MET: register_metric_source
    Note over P: 运行期：targets 由 runtime 持有
    REG->>P: Plugin::destroy
    P->>MET: unregister_metric_source(tag)
```

- 依赖声明用 field 路径 `args.executors[i].exec`（`mod.rs:99`），所以"缺插件/类别错"的错误信息能指回具体那一项；集成测试 `test_load_balance_dependency_validation`（`tests/plugin_integration.rs:6736`）覆盖四类错误：目标不存在、目标是 matcher、自引用、经 `sequence` 形成的环。
- `context.executor(field, tag)` 不仅查 tag，还校验类别是 executor（`src/plugin/registry/mod.rs:461-479`）。
- **目标实例的所有权属于 runtime**：`load_balance` 只存 `Arc`，`destroy()` 只注销自己的指标源（`mod.rs:52-55`）。单测里的 `Stub::destroy()` 甚至故意 `panic!` 来断言不会被分支插件误销毁（`tests.rs:68-70`）。
- `init()` 只注册指标源，`create()` 已做完所有可能失败的解析；没有后台任务、没有 context 克隆。

## 5. 选择算法

```mermaid
flowchart TD
    A["execute: selector.select"] --> B{"strategy"}
    B -- round_robin --> R1["读取 AtomicUsize 游标"]
    R1 --> R2["下一个索引 = 当前+1 或回绕到 0"]
    R2 --> R3{"CAS 成功?"}
    R3 -- 是 --> OUT["返回当前索引作为选择结果"]
    R3 -- 否, 游标被抢走 --> R1
    B -- random --> S1["rand::rng().random_range(0..count)"]
    S1 --> OUT
    B -- weighted_random --> W1["ticket = random_range(0..total_weight)"]
    W1 --> W2["在 cumulative_weights 上 partition_point<br/>返回第一个大于 ticket 的索引"]
    W2 --> OUT
```

**round_robin**（`selection.rs:70-88`）：

- 游标从 0 开始，第一次选择返回第 0 项，之后 1、2、…、回绕；**忽略 weight**（`selection.rs:106-113` 的测试用权重 `9,1,2` 验证输出仍是 `0,1,2,0,1,2,...`）。
- 用 `compare_exchange_weak` 循环推进，两个 Relaxed 操作，无锁无分配。并发下每个请求拿到不同的"选择序号"，完成顺序不受保证（`selection.rs:116-138`：8 线程 × 300 次，三个目标各 800 次，精确均衡）。
- 取消或分支报错也消耗这个序号——选择已经发生。

**random**（`selection.rs:65`）：`rand::rng()` 线程本地生成器 + `random_range(0..count)`，每项等概率；`count > 0` 由配置校验保证。

**weighted_random**（`selection.rs:33-45,66,90-93`）：

- 构造期把 `u32` 权重逐项累加成 `u64` 前缀和；`total_weight` 指数量级上限是 `u64::MAX`，实际不会溢出。
- 每次 `random_range(0..total_weight)` 抽一张"票"，`partition_point(|limit| limit <= ticket)` 找到第一个大于票号的前缀和下标，等价于 O(log n) 的区间查找。
- 例如权重 `[2,1,1]` → 前缀和 `[2,3,4]`，票 0/1 → 目标 0，票 2 → 目标 1，票 3 → 目标 2（`selection.rs:158-165`）。
- 只保证概率，不保证短期精确配比；集成测试 9 次轮询得到每分支恰好 3 次，是因为用的是 round_robin（`tests/plugin_integration.rs:6972-6976`）。

## 6. 请求执行语义

```mermaid
flowchart TD
    A["selector.select 得到 index"] --> B["selected[index] += 1<br/>Relaxed"]
    B --> C["targets[index].execute_with_next(context, None)"]
    C --> D{"返回"}
    D -- "Next 或 Return" --> E["LoadBalance 返回 Next<br/>外层链继续"]
    D -- Stop --> F["LoadBalance 返回 Stop<br/>外层链立即结束"]
    D -- "Err" --> G["errors[index] += 1<br/>原样返回 Err"]
    G --> H["sequence 上报错误<br/>RequestHandle 最终 SERVFAIL"]
    E --> I["不检查 response / RCODE<br/>无响应也算正常完成"]
    F --> I
```

核心代码只有十几行（`mod.rs:58-74`），但语义密度很高：

| 子调用结果 | `load_balance` 对外结果 | 外层 sequence 行为 |
|---|---|---|
| `Next` | `Next` | 继续执行后面的节点 |
| `Return` | **归一化为 `Next`** | 继续执行后面的节点（子链的 `return` 不会结束外层链） |
| `Stop` | `Stop` | 当前链立即结束（子链的 `accept` / `reject`、cache 短路会传出来） |
| `Err` | `Err`（计数 +1） | 错误继续上抛，最终 SERVFAIL；**不尝试其他分支** |

其他细节：

- `selected` 在执行**之前**增加，所以被取消的请求也计入；`errors` 只在返回 `Err` 时增加，正常返回但没写 response **不算错误**。
- 同一个 `DnsContext` 直接交给目标：request、response、marks、attrs、缓存命中写回都保留（单测 `subcall_flow_and_context_are_preserved`，`tests.rs:135-162`）。
- `#[hotpath::measure]` 标记在 `execute()` 上（`mod.rs:60`）。

## 7. 与 sequence 的协作

`load_balance` 的 `with_next()` 是默认 `false`，所以在 `sequence` 里是一个普通 `Executor` 节点：`ChainProgram` 调用它的 `execute()`，拿到 `Next` 就把 pc 加 1（`src/plugin/executor/sequence/chain.rs:182-231`）。它既不接收、也不传递外层 continuation。

```mermaid
sequenceDiagram
    participant C as 调用方
    participant S as seq_main
    participant B as balance_main
    participant N as seq_next
    participant R as seq_return
    participant T as seq_stop
    C->>S: execute
    S->>S: mark 1
    S->>B: execute
    B->>B: 轮询选中第 1 项
    B->>N: execute_with_next(ctx, None)
    N-->>B: Next（mark 11）
    B-->>S: Next
    S->>S: mark 99
    S-->>C: Next
    Note over B,R: 下一次选择命中 seq_return
    B->>R: execute_with_next(ctx, None)
    R-->>B: Return（mark 22，后面的 mark 77 不执行）
    B-->>S: Next（Return 被归一化）
    S->>S: mark 99
    S-->>C: Next
    Note over B,T: 再下一次命中 seq_stop
    B->>T: execute_with_next(ctx, None)
    T-->>B: Stop（mark 33 + accept）
    B-->>S: Stop
    S-->>C: Stop（mark 99 不执行）
```

上面对应集成测试 `test_load_balance_nested_sequence_control_flow_and_reload_reset`（`tests/plugin_integration.rs:6793-6842`）：四轮选择 `11 / 22 / 33 / 11`，外层 `mark 99` 只在非 Stop 轮出现，`mark 77` 从未出现；循环两遍构建两个 runtime，验证重载后游标重置、重新从第一项开始。

### 7.1 包裹式插件的正确位置

```mermaid
flowchart LR
    subgraph OK["正确: 目标是一条完整子链"]
        direction LR
        A1["ecs_handler"] --> A2["cache"] --> A3["forward"]
        BAL1["load_balance"] --> A1
    end
    subgraph BAD["错误: 目标只有包裹式插件"]
        direction LR
        B1["load_balance"] --> B2["cache 单独作为目标"]
        B2 -. "next 为 None, 没有下游可包" .-> BX["行为不完整"]
    end
```

因为 `execute_with_next(context, None)` 不提供下游（`mod.rs:65`），`cache` / `ecs_handler` / `ip_selector` / `fallback` 放在目标 `sequence` 内部时才能包住自己的下游节点。模块文档与用户文档都明确写了这条约束（`mod.rs:8-9`、`website/docs/plugin-reference/executor/control-flow.mdx` 的"执行语义"小节）。

## 8. 上下文与 DNS 语义

集成测试 `test_load_balance_ecs_cache_isolation_and_fallback`（`tests/plugin_integration.rs:6844-6995`）用真实 UDP 上游验证了两个重要性质：

```mermaid
flowchart TD
    A["请求带 ECS 10.0.0.1/24"] --> B["链首 ecs_handler 剥离 ECS"]
    B --> C["load_balance 轮询"]
    C --> D1["分支 1: 预设 ECS 192.0.2.0/24<br/>独立 cache + 共享 forward"]
    C --> D2["分支 2: 预设 ECS 198.51.100.0/24<br/>独立 cache + 共享 forward"]
    C --> D3["分支 3: 预设 ECS 203.0.113.0/24<br/>独立 cache + 共享 forward"]
    D1 --> E["上游回显客户端 ECS 对应的 IP"]
    D2 --> E
    D3 --> E
    E --> F["9 次请求 = 每分支 3 次<br/>各分支缓存互不污染"]
    G["另一个 load_balance 指向坏 forward"] --> H["fallback 捕获 Err 并走备用链<br/>error 指标 +1"]
```

- 每个分支可以有自己的 `ecs_handler` + `cache`，也可以共享一个按 ECS 做 key 的 cache（`ecs_in_key: true`）；轮询发生在缓存**之前**，所以分支缓存命中也会计入 `selected`。
- 客户端自己的缓存不经过本插件，指标里的次数不等于真实链路流量比例。
- 分支不写响应也不会被当作失败；DNS RCODE 不参与选择或计数。

## 9. 可观测性

`LoadBalanceMetrics` 在 `create()` 里构建，在 `Plugin::init()` 里注册，`destroy()` 里按 tag 注销（`mod.rs:48-55`、`117-135`）。全局注册表按 tag 去重后追加（`src/infra/observability/metrics.rs:124-140`），通过 `/metrics` 输出 Prometheus 文本（`src/api/metrics.rs:34-36`）。

| 指标 | 类型 | 标签 | 含义 |
|---|---|---|---|
| `load_balance_selected_total` | counter | `plugin_tag`, `executor` | 分支被选中的次数，**包括随后被取消的执行** |
| `load_balance_error_total` | counter | `plugin_tag`, `executor` | 选中分支返回 `Err` 的次数；无 response 不算 |

示例（集成测试 `tests.rs:203-225` 的真实渲染结果）：

```text
load_balance_selected_total{plugin_tag="balance_main",executor="seq_first"} 3
load_balance_error_total{plugin_tag="balance_error",executor="forward_broken"} 1
```

`executor` 标签取配置里的 `exec` 字符串，不是解析后实例的 tag；两者在本插件里本来就要求相等（必须是普通 tag）。

## 10. 性能与并发

| 项 | 实现 | 影响 |
|---|---|---|
| 轮询 | `AtomicUsize` + CAS 循环，两个 `Relaxed` 操作 | O(1)、无锁、无分配；并发安全且严格均衡 |
| 随机 | 线程本地 `rand::rng()` + `random_range` | O(1)，每次调用有 RNG 成本 |
| 加权随机 | 构造期前缀和，请求期 `partition_point` | O(log n)；前缀和只读、无需锁 |
| 目标调用 | `Arc<dyn Executor>` 一次动态分发 | 无法内联；与 sequence 节点调用同构 |
| 指标 | 两个 Relaxed `AtomicU64` fetch_add | 最终一致，不参与正确性判断 |
| 初始化之外 | 无任务、无 context 克隆、无注册表查询 | 热路径只做选择和一次 await |

`Selector::new()` 只在 `create()` 里跑一次（`mod.rs:115-118`），权重前缀和、目标数组、指标数组都是启动期分配好的。`execute()` 标了 `#[hotpath::measure]`，属于仓库认可的热点函数。

## 11. 测试盘点

单元测试（9 个）：

| 测试 | 覆盖点 |
|---|---|
| `selection.rs::round_robin_wraps_and_ignores_weights` | 回绕顺序、权重被忽略、前缀和数组为空 |
| `selection.rs::concurrent_round_robin_is_balanced` | 8 线程并发各 300 次，三目标精确均衡 |
| `selection.rs::random_selection_is_bounded_and_single_target_always_wins` | 三种策略的索引边界；单目标必中 |
| `selection.rs::weighted_intervals_follow_exact_weights` | 权重 `[2,1,1]` 的票号区间；`u32::MAX` 累加为 `u64` |
| `tests.rs::defaults_and_invalid_configs` | 默认值与 13 类非法配置 |
| `tests.rs::subcall_flow_and_context_are_preserved` | `Next/Return/Stop` × 有无 response 的归一化与上下文保留 |
| `tests.rs::errors_propagate_without_trying_another_target` | 错误原样传播、不切换分支、错误计数 |
| `tests.rs::cancellation_consumes_one_selection` | 取消也算一次选择；后续选择推进到下一目标 |
| `tests.rs::metrics_render_and_unregister` | 指标文本与销毁后注销 |

集成测试（`tests/plugin_integration.rs`，4 个）：

| 测试 | 覆盖点 |
|---|---|
| `test_load_balance_dependency_validation` | 缺失 / 类别错 / 自引用 / 经 sequence 成环 |
| `test_load_balance_invalid_fields_fail_startup` | 10 类非法字段在 `plugin::init` 阶段失败 |
| `test_load_balance_nested_sequence_control_flow_and_reload_reset` | 嵌套 sequence 的 `Next/Return/Stop`，重载游标重置 |
| `test_load_balance_ecs_cache_isolation_and_fallback` | 真实 UDP 上游、ECS 分支隔离、双缓存模式、fallback 错误计数、指标注销 |

按需运行：

```bash
cargo test --lib plugin::executor::load_balance
cargo test --test plugin_integration load_balance
```

## 12. 边界与注意点

1. **没有故障转移**：目标返回 `Err` 就原样上抛；要容错需在外层套 `fallback`（集成测试里的 `balance_error → fallback` 就是这个用法）。
2. **包裹式插件不能单独做目标**： continuation 是 `None`，必须把 `cache` / `ecs_handler` / `fallback` 等和下游一起放进目标 `sequence`。
3. **未知配置字段被静默忽略**：没有 `deny_unknown_fields`，拼错键不会报错，策略会回退到 `round_robin`。
4. **`oxidns check` 覆盖不到字段级错误**：图分析只收 `exec` 字符串，`weight` / 策略 / 重复 tag / 格式错误要到 `create()` 才暴露。
5. **依赖声明只取"结构上合法"的 tag**：`executors` 不是数组或 `exec` 不是字符串时，图分析视作没有依赖，错误推迟到启动；好处是不会把字段路径错误误报成"缺插件"。
6. **随机策略可能连续命中同一个目标**：没有"避免重复"机制；轮询才提供严格轮换。
7. **取消也算选择**：`selected` 在 await 之前自增，指标不能解释为"成功次数"；配合 `error_total` 才能看出失败比例。
8. **权重影响范围有限**：只有 `weighted_random` 用 weight；`round_robin` 和 `random` 完全忽略它，容易误以为配置生效。
9. **实例级游标，非全局**：每个 `load_balance` 实例独立轮询；重载或重建 runtime 后从第一项重新开始。
10. **指标标签取配置字符串**：不是运行时实例的 tag；由于 `exec` 必须是普通 tag，两者实际一致。

## 13. 使用速查

```yaml
# 1) 两条完整解析链之间轮询（最常用）
- tag: balance_main
  type: load_balance
  args:
    executors:
      - exec: seq_dns_a
      - exec: seq_dns_b

# 2) 3:1 加权随机
- tag: balance_main
  type: load_balance
  args:
    strategy: weighted_random
    executors:
      - exec: seq_dns_a
        weight: 3
      - exec: seq_dns_b
        weight: 1

# 3) 分支内部包住中间件
- tag: seq_dns_a
  type: sequence
  args:
    - exec: $ecs_a
    - exec: $cache_a      # 这里才包住下游
    - exec: $forward_a
- tag: balance_main
  type: load_balance
  args:
    executors: [{exec: seq_dns_a}, {exec: seq_dns_b}]

# 4) 需要容错时把整个 load_balance 放进 fallback
- tag: fallback_main
  type: fallback
  args:
    primary: balance_error
    secondary: seq_backup
    threshold: 1000
```

检查清单：

- [ ] 每个 `exec` 是已定义的 executor tag，不带 `$`、不含空白、不重复。
- [ ] 包裹式插件位于目标 `sequence` 内部，而不是单独作为目标。
- [ ] 用 `weight` 时 `strategy` 必须是 `weighted_random`。
- [ ] 需要"失败换一条链"时外面套 `fallback`，本插件不会自动重试。
- [ ] 指标看 `load_balance_selected_total` + `load_balance_error_total`，并记住 selected 含取消。

## 14. 文档与界面表示对照

| 表示 | 位置 | 与代码是否一致 |
|---|---|---|
| 用户手册 | `website/docs/plugin-reference/executor/control-flow.mdx`（`load_balance` 小节） | 一致：三种策略、字段默认值、`Return→Next`、`Stop` 传播、无 continuation、重载重置、取消计数均已写明 |
| 英文翻译 | `website/i18n/en/.../plugin-reference/executor/control-flow.mdx` | 同上 |
| WebUI 表单 | `webui/lib/plugin-definitions/executor.ts`（`kind: "load_balance"`） | 一致：策略下拉三项、`executors` 数组必填、指标标签 `plugin_tag` / `executor` |
| 指标文档 | `website/docs/api/metrics.mdx` | 两个计数器名称与代码一致 |
| 构建清单 | `src/build_info.rs:235` | 断言 minimal bundle 含 `load_balance`，与无 feature 门控一致 |

唯一值得留意的表述差异：用户手册写"目标不能重复"，代码确实拒绝重复，但拒绝发生在 `create()` 而非依赖图分析阶段；`oxidns check` 不会报这一项。
