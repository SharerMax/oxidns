# OxiDNS 代码架构解析

> 插件驱动的高性能 DNS 服务器 · Rust + Tokio 多线程运行时
>
> 基线:上游 v1.8.0 分支(`8fbfdaf5`,2026-12-14) · 同步日期:2026-12-15
>
> 规模:`src/` 下 305 个 Rust 源文件 · 5 个 workspace crate

本目录按七个章节组织架构解析,覆盖分层与模块、关键执行流程、插件目录、API 与配置、生命周期与嵌套语义,以及代码评审结论。流程图使用 Mermaid,便于在 Markdown 中阅读和 diff。

## 章节索引

| 文件 | 主题 | 内容 |
|------|------|------|
| [01-overview.md](01-overview.md) | 总览 | 核心请求路径、规模统计、Workspace 组成、Cargo 功能 Bundle |
| [02-architecture.md](02-architecture.md) | 架构与模块 | 分层架构、主要模块职责、`infra/network` 细分 |
| [03-flows.md](03-flows.md) | 关键执行流程 | 启动、DNS 热路径、配置热重载、自升级、服务安装与守护 |
| [04-plugins.md](04-plugins.md) | 插件目录 | 插件组合机制,Server / Matcher / Executor / Provider 清单 |
| [05-api-config.md](05-api-config.md) | API 与配置 | 管理 API 端点、`config.yaml` 顶层结构、校验要点、WebUI |
| [06-lifecycle.md](06-lifecycle.md) | 生命周期与嵌套 | 普通插件生命周期、sequence 生命周期与深度剖析、嵌套语义、限制、暗坑 |
| [07-review.md](07-review.md) | 代码评审 | P0–P3 评审结论、重构系列状态、已验证项、已知缺口 |

插件级实现解析见 `../plugin/`(插件系统总览)、`../plugin/executor/`、`../plugin/matcher/` 与 `../plugin/registry/`;待处理问题见 `../issues.md`。

## 建议阅读顺序

1. 先读 [01-overview.md](01-overview.md),建立请求路径与 crate 边界的整体印象。
2. 再用 [02-architecture.md](02-architecture.md) 对照目录结构理解分层约束。
3. [03-flows.md](03-flows.md) 覆盖启动、热路径与重载三条最重要的执行链。
4. 需要写配置或排查插件组合时查 [04-plugins.md](04-plugins.md) 与 [05-api-config.md](05-api-config.md)。
5. 修改 `sequence`、`cache`、`fallback` 等组合型插件前,务必读 [06-lifecycle.md](06-lifecycle.md)。
6. [07-review.md](07-review.md) 记录评审发现、修复状态与仍然存在的缺口。

## 维护说明

- 本目录是学习材料,不是行为契约。代码、配置与测试始终是事实来源。
- 更新内容时优先核对:`Cargo.toml` 特性图、`src/plugin/*/mod.rs` 注册目录、`src/build_info.rs`、`config*.yaml`,以及 `pr-doc/` 中的系列状态。
- 与 `learning/issues.md` 的编号保持一致(当前待处理:ISSUE-001、ISSUE-003、ISSUE-005;ISSUE-002 已由上游 #422 修复;ISSUE-004、ISSUE-006–009 的修复仅在对应分支,未进入 v1.8.0)。
- 评审与系列状态以 `pr-doc/` 为准:缓存系列四拆方案见 `pr-doc/pr-split-cache-hardening.md`,EDNS0 系列见 `pr-doc/pr-series-edns0.md`。系列提交凡已合入上游的,正文按上游 v1.8.0 描述;分支特有、尚未进上游 v1.8.0 的实现统一在「分支特有(未进上游 v1.8.0)」小节标注。
