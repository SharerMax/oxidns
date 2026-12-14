# OxiDNS 学习笔记

> 基线:上游 v1.8.0 分支(`8fbfdaf5`,2026-12-14) · 同步日期:2026-12-15

本目录是学习材料,不是行为契约;代码、配置与测试始终是事实来源。

## 架构解析

从 [architecture/README.md](architecture/README.md) 开始阅读,按七个章节组织:

- [01-overview.md](architecture/01-overview.md) — 核心请求路径、规模统计、Workspace 组成、Cargo Bundle
- [02-architecture.md](architecture/02-architecture.md) — 分层架构、主要模块职责、`infra/network` 细分
- [03-flows.md](architecture/03-flows.md) — 启动、DNS 热路径、配置热重载、自升级、服务安装与守护
- [04-plugins.md](architecture/04-plugins.md) — 插件组合机制与 Server / Matcher / Executor / Provider 清单
- [05-api-config.md](architecture/05-api-config.md) — 管理 API 端点、`config.yaml` 顶层结构、校验要点、WebUI
- [06-lifecycle.md](architecture/06-lifecycle.md) — 普通插件生命周期、sequence 生命周期、嵌套语义与暗坑
- [07-review.md](architecture/07-review.md) — P0–P3 评审结论、重构系列状态、已验证项、已知缺口

## 插件实现解析

- 系统总览:[plugin/oxidns-plugin.md](plugin/oxidns-plugin.md)
- registry:[plugin/registry/oxidns-plugin-registry.md](plugin/registry/oxidns-plugin-registry.md)
- 执行器类别:[plugin/executor/oxidns-plugin-executor.md](plugin/executor/oxidns-plugin-executor.md)
  - [sequence](plugin/executor/oxidns-plugin-sequence.md) · [cache](plugin/executor/oxidns-plugin-cache.md) · [forward](plugin/executor/oxidns-plugin-forward.md) · [fallback](plugin/executor/oxidns-plugin-fallback.md)
  - [ecs-handler](plugin/executor/oxidns-plugin-ecs-handler.md) · [ip-selector](plugin/executor/oxidns-plugin-ip-selector.md) · [load-balance](plugin/executor/oxidns-plugin-load-balance.md) · [query-recorder](plugin/executor/oxidns-plugin-query-recorder.md)
- 匹配器类别:[plugin/matcher/oxidns-plugin-matcher.md](plugin/matcher/oxidns-plugin-matcher.md)
  - [resp_ip](plugin/matcher/oxidns-matcher-resp-ip.md)

## 问题记录

- [issues.md](issues.md) — 评审与实现分析中发现、尚未随当次改动修复的问题及其状态
