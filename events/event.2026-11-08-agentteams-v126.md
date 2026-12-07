---
id: "event:2026-11-08-agentteams-v126"
title: "AgentTeams v1.2.6 adds task pause/resume, native traces and model authorization"
type: event
category: ["Agent / Harness / Runtime","Safety / Governance"]
status: "Confirmed"
event_date: 2026-11-08
last_reviewed: 2026-11-11
source_urls:
  - "https://github.com/agentscope-ai/AgentTeams/releases/tag/v1.2.6"
related_ids:
  - "concept:agent-control-plane"
  - "concept:agent-runtime"
  - "concept:agent-governance"
  - "concept:agent-observability-trace"
  - "fieldnote:2026-11-agentteams-multi-runtime-collaboration"
evidence_strength: "A — Primary / formal"
evidence_type: "Verified fact"
source_type: "Open source"
---

# AgentTeams v1.2.6 adds task pause/resume, native traces and model authorization

> 事件日期：2026-11-08。厂商主张/作者实验不可直接外推为独立生产结果。

## 事件 / What happened

2026-11-08，AgentTeams 官方 GitHub 发布 v1.2.6。公开版本说明列出 Dashboard v1.4.0、QwenPaw/Hermes 的可选原生会话 Trace 与执行瀑布图、TeamHarness pause/resume、人工事项 inbox、服务端模型授权检查，以及 Worker 更新和存储同步修复。

## 证据与边界

- **Verified fact：**官方 Tag / Release 页面存在，日期、版本、发布说明可复核。
- **Source claim（未经独立验收）：**上述能力是维护者描述，不等于在所有企业环境中已稳定运行。
- DeepSeek Harness Worker 仍明确标记为实验性，镜像 v0.1.1；不应将其算作成熟通用 BYO Agent 支持。
- Release Notes 自列的消息重试、Token 保护、同步与版本问题，反映了多 Agent 系统的真实工程风险。

## 为什么有长期价值

它说明多 Agent 平台的难点不在“让两个 Agent 说话”，而在 state machine、权限边界、人工介入、Trace、文件一致性、可重复部署与故障恢复。

## 实战展开

Field Note — AgentTeams：异构 Agent 协作、人工接管与权限分界

**Related Field Note ID：**`fieldnote:2026-11-agentteams-multi-runtime-collaboration`

**Related Concept IDs：**`concept:agent-control-plane`; `concept:agent-runtime`; `concept:agent-governance`; `concept:agent-observability-trace`

## Source

[AgentTeams v1.2.6 official release, 2026-11-08](https://github.com/agentscope-ai/AgentTeams/releases/tag/v1.2.6)
