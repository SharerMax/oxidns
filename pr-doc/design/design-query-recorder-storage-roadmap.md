# 设计:query_recorder 存储受限设备优化路线

状态:路线梳理(方向评估与优先级,未排期实施)
需求来源:issue #446(`retention_size`)落地后的后续方向梳理;目标场景为 OpenWrt 等内存/闪存受限设备
基线:upstream/v1.8.0 @ `8dbab8b7`(`retention_size` 已落地)
关联:[design-query-recorder-retention-size.md](design-query-recorder-retention-size.md)(已实现)、[design-query-recorder-storage-budget.md](design-query-recorder-storage-budget.md)(综合设计储备,切片状态见其文档头)
取代:无(路线文档,不取代单特性设计)

## 0. 结论速览

| 优先级 | 方向 | 前置条件 | 收益量级 |
|---|---|---|---|
| 1 | `path` 指向 tmpfs(零代码) | 无 | 零 flash 写入 |
| 2 | `record_mode` + `max_payload_bytes` + `journal_size_limit` | storage-budget §3.2/3.3/3.5 前半 | 写量降 1~2 个数量级 |
| 3 | `max_database_bytes` + `GET /stats/space` | storage-budget §3.4/3.5 | 字节级预算兜底 + 状态可见 |
| 4 | 内置捕获过滤/采样 | 新设计 | 按需砍掉不感兴趣流量的全链路开销 |
| 5 | v3 行打包 | storage-budget §3.6 | ~30–60 字节/行,最后手段 |
| 6 | `persist: false` 内存-only | 新设计 | 零写入 + 零删除,牺牲历史/统计 API |

优先级 2 先于 3 的理由:写入量是 flash 寿命的一阶因素,静态占用是二阶因素;先让"必须写盘的记录"变少,再谈"写盘的总量封顶"。

## 1. 零代码方案:tmpfs(第一优先)

OpenWrt 的 `/tmp` 即 tmpfs:把 `path` 配置为 `/tmp/query-recorder.sqlite`,今天就实现**零 flash 写入、重启即清**,与"调试时才开"的使用模式天然契合,不需要任何代码改动。

- 配套要点:`retention_size` 设小——文件常驻 RAM,tmpfs 占用即文件大小,两者是绝配;
- 代价:重启丢历史(调试场景无伤);RAM 占用由上限直接约束;
- 文档建议:插件参考与 scenarios 补一段"存储受限设备推荐"说明(tmpfs + 小上限 + 调试完关闭)。插件参考中英已补入(提交 `147228fb`)。

其余代码方向都是为"必须持久化"的场景准备的。

## 2. 写入量方向(flash 寿命)

### 2.1 `record_mode` 捕获分级(设计储备:storage-budget §3.2)

`full`(现状)/ `errors_only` / `counts_only` 三级。大多数流量是 NoError,`errors_only` 只对错误或 SERVFAIL 保留完整快照、其余降为标量列——写量降 1~2 个数量级,且保留调试核心价值(异常可见)。捕获决策在热路径 `execute_with_next` 做,`counts_only` 还能省掉整个 `Message` 克隆;`errors_only` 在热路径只新增一次枚举匹配。

### 2.2 `max_payload_bytes` 单条快照预算(设计储备:storage-budget §3.3)

DNSSEC 大响应、长 CNAME 链是体积尖子。按 签名→附加→权威→答案 的整节丢弃,`answer_count` 等标量列保持真实、截断可检测。与 `record_mode` 互补:前者管"留哪些查询",后者管"单条留多少"。

### 2.3 内置捕获过滤/采样(新方向,无设计储备)

`capture_filter`(qname/rcode/采样率):不感兴趣的查询**直接不入队**,把队列、序列化、SQLite 写、删除的全链路开销都省掉。与"多 recorder + matcher 组合"的既有替代方案相比,后者仍要过队列并承受"写后删"循环,内置过滤显著更省;热路径代价是一次轻量匹配,远低于落盘。

- 实施建议:先做采样(最低风险、零匹配语义争议),再做 qname/rcode 过滤;
- 与 `record_mode` 的边界:`record_mode` 是"按结果分级",过滤/采样是"按内容/概率丢弃",可叠加。

### 2.4 删除侧:结论性说明

`retention_size` 稳态下删除量 ≈ 写入量,这是环形缓冲的固有代价,**没有干净的消除办法**:滞回否决过(上界不精确)、内存计数器否决过(漂移风险 > 微秒级 COUNT 收益)。消除写入-删除对耦的正确位置是源头——2.1/2.3 让不感兴趣的记录根本不写,而不是删得更快。

## 3. 静态占用方向

### 3.1 `max_database_bytes` 字节级兜底(设计储备:storage-budget §3.4)

条数 ≠ 字节:大 DNSSEC 响应可以让"1000 条"也达到几十 MB。删除 + 逐轮 incremental_vacuum 观测真实进度,WAL 峰值已有观察护栏。`CleanupPolicy` 结构已为该阈值预留扩展位;与 `retention_size` 并存时维持"时间 → 条数 → 字节"的顺序。

### 3.2 `PRAGMA journal_size_limit`(设计储备:storage-budget §3.5 前半)

常驻 WAL 封顶(建议 16 MiB):常态 auto-checkpoint 已把 WAL 控制在 ~4 MiB,该值只封堵"活跃 reader 长时间阻塞 checkpoint"时的无界增长。一行 PRAGMA,随优先级 2 顺带落地。

### 3.3 v3 行打包(设计储备:storage-budget §3.6,最后手段)

flags 位掩码、IP 二进制存储、question_sets 去 `questions_json` 约 30–60 字节/行,仅对标量行有效。维持原设计的定位:**阶段一/二实测仍不达标才做**,且涉及表族升级(丢弃 v2 历史的取舍已在原文档论证)。

## 4. 可观测性(设计储备:storage-budget §3.5 后半)

`GET /stats/space`:`record_count` / `oldest_record_ms` / `database_bytes` / `wal_bytes` / 当前 limits / `payload_truncated_total` / `summary_only_total`。"该配多大上限"本身需要数据支撑,现在用户只能登路由器看文件。WebUI 详情页摘要有现成位置对接;`dropped_total`(队列满)已存在,补齐后存储状态完整可观测。

## 5. 明确不做

- **zstd 替代 zlib**:收益集中在"已决定保留"的 payload 上,新增依赖不值(storage-budget 已否决);
- **按天分库/轮转文件**:跨天查询与统计截断复杂化,与单文件 SQLite 契约冲突;
- **滞回/合并删除**:`retention_size` 精确上界 + 单批有界是当前语义基石(retention-size 设计 §2 已否决);
- **删除侧微优化**(计数器、批量合并):见 §2.4,收益不抵状态同步复杂度。

## 6. 与 storage-budget 设计的切片映射

| 本路线方向 | storage-budget 对应切片 | 状态 |
|---|---|---|
| 条数上限 | §3.4 `max_records` | **已实施**——以 `retention_size` 落地(#446),执行点反转为其否决的"每 flush 检查",论证见 retention-size 设计 §2 |
| 捕获分级 | §3.1/3.2 | 未实施,设计可直接使用 |
| payload 预算 | §3.3 | 未实施,设计可直接使用 |
| 字节上限 | §3.4 `max_database_bytes` | 未实施,接口已预留 |
| WAL 封顶 + /stats/space | §3.5 | 未实施 |
| v3 打包 | §3.6 | 未实施,最后手段 |
| 捕获过滤/采样 | — | 新方向,需补充设计 |
| `persist: false` | — | 新方向,按需评估 |

> 实施第 2 优先级时,storage-budget §3.1–3.3 是现成依据,仅需按 #446 后的新事实(`retention_size` 命名、内联强制已落地、`CleanupPolicy` 接口)微调执行点描述与配置字段命名(`max_records` → 不再需要,由 `retention_size` 承担)。
