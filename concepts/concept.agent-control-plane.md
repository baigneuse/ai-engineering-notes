---
id: "concept:agent-control-plane"
title: "Agent Control Plane"
type: concept
category: "Enterprise AI"
status: "Active"
last_reviewed: 2026-11-24
source_urls:
  - "https://aliyun.github.io/ai-agent-handbook/en/"
  - "https://github.com/agentctl-dev/source-code"
  - "https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization"
  - "https://a2a-protocol.org/latest/specification/"
  - "https://www.cncf.io/blog/2026/06/17/why-cloud-native-belongs-at-the-heart-of-agentic-ai-lessons-from-building-a-multi-agent-security-platform-on-kubernetes/"
  - "https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-metrics.md"
  - "https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/execute-tool.md"
related_ids:
  - "debate:agent-control-plane-standard"
  - "event:2026-09-22-alibaba-ai-agent-handbook"
  - "event:2026-11-08-agentteams-v126"
  - "fieldnote:2026-11-agentteams-multi-runtime-collaboration"
  - "fieldnote:2026-11-qwenwork-skills-connectors-workflow"
  - "fieldnote:2026-11-agent-control-plane-fleet-contract"
  - "fieldnote:2026-11-orange-agent-soc-gitops-policy"
  - "fieldnote:2026-11-otel-agent-telemetry-contract"
evidence_status: "curated source-based research; check individual claims"
---

# Agent Control Plane

> AI 工程知识库公开选编：研究资料与产品主张不代表独立复现。

## L0｜一句话

Agent Control Plane 是企业里的“Agent 管理中枢”：**不负责每个 Agent 怎么思考，但负责它们怎么被统一管理。**

## L1｜说人话

大型企业不可能永远只有一个 Agent。不同团队会使用不同模型、Framework、SaaS Agent、自研 Agent 和 Coding Agent。

如果每一个都单独配账号、权限、日志、版本和工具，治理会迅速失控。Control Plane 的意义就是把这些共性能力集中起来。

## L2｜典型能力

- Agent registry；
- identity / credential；
- model / tool / skill catalog；
- policy / authorization；
- resource allocation；
- version / lifecycle；
- routing / collaboration；
- observability / cost；
- evaluation / release gate。

## L3｜Control Plane vs Runtime

Runtime 负责“某个 Agent 怎么跑”；Control Plane 负责“整个 Agent fleet 怎么管”。

类似地：一个容器如何运行属于 runtime；大量容器如何注册、调度、治理则属于 control plane。

## L4｜企业价值

它允许企业 Bring Your Own Agent，而不要求所有 Agent 重写成同一种框架。长期来看，这能减少平台锁定，并把身份、权限和治理从单个应用提升到组织层。

## L5｜成熟度判断

现在很多产品会用 Control Plane 这个概念，但实际能力可能只做到“Agent 列表 + 监控”。真正成熟需要跨框架接入、权限、凭证、生命周期、成本与治理联动。

## 参考资料

[Alibaba Cloud AI Agent Handbook](https://aliyun.github.io/ai-agent-handbook/en/)

## 实战证据延伸（2026-11-11）

Field Note — AgentTeams：异构 Agent 协作、人工接管与权限分界；AgentTeams v1.2.6 adds task pause/resume, native traces and model authorization。开源发布和特性说明可查，但不等于成熟企业标准。

Related Field Note ID: `fieldnote:2026-11-agentteams-multi-runtime-collaboration`

## 企业办公 Agent 实例（2026-11-12）

Field Note — QwenWork：Skills × Connectors 的企业办公 Agent 闭环与权限门 展示 Skill、外部连接与账户授权的拆分，也提醒产品能力清单不能替代跨系统权限/幂等/读回验收。供应商已披露功能，独立工程质量与组织治理完整度未证实。

Related Field Note ID: `fieldnote:2026-11-qwenwork-skills-connectors-workflow`.

## Declarative Agent Fleet：工程实例与治理门（2026-11-15）

Field Note — Agent Control Plane：声明式 Agent Fleet、身份边界与真实治理门 结合 Kubernetes reconciliation、MCP Authorization、A2A Spec 与 agentctl 源码：区分 runtime-neutral contract、workload identity、tool scope、A2A task lifecycle、审计/计费与 deterministic policy gate。项目的 token budget 属于 harness 跟踪，不应默认当作请求硬停止；且开源实现不代表跨厂商统一标准已经形成。

Related Field Note ID: `fieldnote:2026-11-agent-control-plane-fleet-contract`.
Sources: [agentctl source](https://github.com/agentctl-dev/source-code) · [MCP auth spec](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) · [A2A spec](https://a2a-protocol.org/latest/specification/).

## 现场案例补充 · 2026-11-17

Field Note — Orange Innovation：Agent SOC 的 Policy-as-Code、GitOps 与 Human-in-the-Loop（原文 2026-06-17）提供 K8s 独立 Agent 工作负载、A2A 协调、MCP 接工具、OPA/Kyverno 决定性权限、Argo CD GitOps 及 human escalation 的设计例证。该系统尚在 rollout，不能证明成熟统一控制平台或独立部署收益。最重要的可迁移结论是“policy、trace、identity、approval 与 release gate 是控制层责任”，而非特定产品选择。

Related Field Note IDs: `fieldnote:2026-11-agent-control-plane-fleet-contract; fieldnote:2026-11-orange-agent-soc-gitops-policy`. Source: [Orange/CNCF](https://www.cncf.io/blog/2026/06/17/why-cloud-native-belongs-at-the-heart-of-agentic-ai-lessons-from-building-a-multi-agent-security-platform-on-kubernetes/).

## 2026-11-24 遥测标准与业务控制层的边界

Field Note — OpenTelemetry GenAI：异构 Agent Trace、独占调用计数与成本对账。跨 runtime 的统一 trace/metrics 可以先做独占调用计数及版本化 adapter，但标准化观测不等于跨厂商授权、审批、撤权与费用 hard-stop；需独立 conformance 与业务 effect ledger。GenAI conventions 尚处 Development。

Related Field Note ID: `fieldnote:2026-11-otel-agent-telemetry-contract`。Sources: [OpenTelemetry GenAI metrics](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-metrics.md) · [tool execution conventions](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/execute-tool.md)。
