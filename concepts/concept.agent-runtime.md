---
id: "concept:agent-runtime"
title: "Agent Runtime"
type: concept
category: "Agent / Harness / Runtime"
status: "Active"
last_reviewed: 2026-11-23
source_urls:
  - "https://aliyun.github.io/ai-agent-handbook/en/"
  - "https://docs.databricks.com/gcp/en/ai-bi/release-notes/2026"
related_ids:
  - "event:2026-08-13-deepseek-harness"
  - "event:2026-09-22-alibaba-ai-agent-handbook"
  - "event:2026-11-08-agentteams-v126"
  - "event:2026-11-20-databricks-genie-agent-mcp-tools-ga"
  - "fieldnote:2026-11-durable-agent-execution-idempotency-replay"
evidence_status: "source-based research; claims not independently reproduced"
---

# Agent Runtime

> 公开选编。来源主张不代表独立验证；尚未执行的实验仍是研究方案。

## L0｜一句话

**Runtime 是 Agent 真正“跑起来”的地方。**

## L1｜说人话

如果 Harness 是整套工作系统，Runtime 就更像“实际办公现场 + 电脑环境”。Agent 的命令在哪里执行、文件放在哪里、进程活多久、断线以后能不能继续、多个任务之间会不会互相干扰，都属于 Runtime 问题。

## L2｜专业定义

Agent Runtime 是承载 Agent 执行的运行时层，常见职责包括：

- 进程与任务生命周期管理；
- Workspace / filesystem；
- Sandbox / container；
- 异步任务和后台任务；
- Checkpoint / resume；
- 网络、存储和凭证边界；
- 资源配额与并发控制；
- 运行事件与 telemetry。

## L3｜为什么它和普通 Web 后端不同

传统 API 常是短请求：输入 → 处理 → 返回。

Agent 任务可能持续几分钟甚至几小时，并不断经历：

`plan → tool call → wait → observe → retry → checkpoint → resume`

因此 Runtime 必须处理长任务、断点恢复、外部依赖失败和状态漂移。

## L4｜企业级关注点

- 多租户隔离；
- CPU / GPU / memory 配额；
- 临时文件和持久文件区分；
- 凭证注入而非直接暴露；
- 网络出口策略；
- 失败重试与幂等性；
- 审计与合规留痕。

## L5｜边界

Runtime 解决“在哪里、以什么边界执行”，不等于解决“应该做什么”。任务规划仍主要属于 Agent Loop / Model / Workflow 层。

## 参考资料

[Alibaba Cloud AI Agent Handbook](https://aliyun.github.io/ai-agent-handbook/en/)

## 2026-11-20 Durable execution / idempotent effects 实战补充

Field Note — Durable Agent Execution：Replay、幂等写入、审批与故障注入实验。Runtime 的可恢复状态、workflow replay、Activity 重试与外部 API 成功写入之间有不同的原子性边界；checkpoint 不会自动保证 exactly-once 外部副作用。推荐用 stable operation ID、outbox / receipt ledger、approval snapshot 和故障注入验收。仅为官方方法核验，尚无本地实测。Related Field Note ID: `fieldnote:2026-11-durable-agent-execution-idempotency-replay`.

## 2026-11-23 Agent Runtime × 外部 MCP Side-effects

Databricks Genie Agents MCP tools reach GA with governed external connectors 提供外部 MCP 生产级发布实例，但运行时需区别 gateway 工具执行、外部调用的未知结果、幂等重试、审批和最终业务状态；最多 10 MCP connections、Agent mode-only、service principal 不支持是当前平台范围，不是 MCP 协议本身的限制。Related Event ID: `event:2026-11-20-databricks-genie-agent-mcp-tools-ga`. [Release notes](https://docs.databricks.com/gcp/en/ai-bi/release-notes/2026).
