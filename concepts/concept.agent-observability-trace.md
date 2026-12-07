---
id: "concept:agent-observability-trace"
title: "Agent Observability & Trace"
type: concept
category: "Eval / Observability"
status: "Active"
last_reviewed: 2026-11-24
source_urls:
  - "https://openai.com/index/how-we-detect-frontier-model-misalignment/"
  - "https://www.cncf.io/blog/2026/06/17/why-cloud-native-belongs-at-the-heart-of-agentic-ai-lessons-from-building-a-multi-agent-security-platform-on-kubernetes/"
  - "https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-metrics.md"
  - "https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/execute-tool.md"
related_ids:
  - "event:2026-09-22-alibaba-ai-agent-handbook"
  - "event:2026-09-14-ai-safety-governance-framework-3"
  - "event:2026-10-29-openai-agent-monitoring"
  - "event:2026-11-04-openai-linux-vuln-pipeline"
  - "event:2026-11-08-agentteams-v126"
  - "event:2026-09-23-transluce-agent-urlquery-investigation"
  - "event:2026-10-15-industrial-ai-safety-evaluation-framework"
  - "debate:cot-as-safety-signal"
  - "fieldnote:2026-11-loongsuite-pilot-agent-telemetry"
  - "fieldnote:2026-11-orange-agent-soc-gitops-policy"
  - "fieldnote:2026-11-industrial-ai-three-tier-safety-eval"
  - "fieldnote:2026-11-agentcompass-reproducible-agent-eval"
  - "fieldnote:2026-11-otel-agent-telemetry-contract"
evidence_status: "source-based research; claims not independently reproduced"
---

# Agent Observability & Trace

> 公开选编。来源主张不代表独立验证；尚未执行的实验仍是研究方案。

## L0｜一句话

Observability 回答：**这个 Agent 到底做了什么，哪一步开始出错，为什么我们现在才发现？**

## L1｜说人话

只保存最终回答，就像只看员工交付的最后一页 PPT，却不知道他查了什么、改了什么、执行过什么命令。Agent 越能操作真实系统，过程记录越重要。

## L2｜典型 Trace

```txt
User / Task
→ Context snapshot
→ Model call
→ Tool call
→ Sandbox execution
→ External system response
→ Human approval
→ Final outcome
```

还应记录 latency、token、cost、error、retry、policy decision、resource usage 等元数据。

## L3｜Observability ≠ Logging

Logging 是“发生了什么”的记录；Observability 更强调能否从这些信号推断系统内部状态并快速定位问题。

常见信号包括：

- traces；
- events；
- metrics；
- logs；
- alerts；
- execution artifacts。

## L4｜和 Eval 的关系

Trace 是数据基础，Eval 是判断规则。

没有 Trace，很难知道任务为什么失败；只有 Trace 没有 Eval，又不知道什么行为算“好”或“坏”。

## L5｜治理问题

越详细的 Trace 也越可能包含敏感数据、推理内容、凭证或业务信息，因此可观测性本身也必须有数据最小化、脱敏、访问控制和保留策略。

## 参考资料

[OpenAI — How we detect frontier model misalignment](https://openai.com/index/how-we-detect-frontier-model-misalignment/)

## 实战延伸（2026-11-10）

Field Note — LoongSuite Pilot：跨 Coding Agent 采集、隐私与追踪质量门。这个案例专门区分“缺失值 vs 零值”“有 Trace vs 有 Eval”。

Related Field Note ID: `fieldnote:2026-11-loongsuite-pilot-agent-telemetry`

## 现场 Trace 设计补充 · 2026-11-17

Field Note — Orange Innovation：Agent SOC 的 Policy-as-Code、GitOps 与 Human-in-the-Loop 的实施者报告中，A2A trace_id 贯通消息、agent identity、MCP calls 与 token usage；Prometheus 监控 reviewer 自动执行/拒绝/升级及各 Agent 延迟，Cilium Hubble 验证跨服务网络流。对“提议→授权→副作用→人工复核”的完整审计是实例，不是标准产品已独立验证的性能证明。

Related Field Note IDs: `fieldnote:2026-11-orange-agent-soc-gitops-policy`. Source: [CNCF 2026-06-17](https://www.cncf.io/blog/2026/06/17/why-cloud-native-belongs-at-the-heart-of-agentic-ai-lessons-from-building-a-multi-agent-security-platform-on-kubernetes/).

## 2026-11-18 新证据：官方 AI-Ready 数据集与工业安全评测

China industrial and ICT AI safety evaluation framework 2026 released。工业场景测试若没有工具调用前后的真实状态、执行者、审批人、权限与复测轨迹，便无法确定误动作是否真正发生。三层评测框架的官方发布并不提供这些日志字段的强制技术规范；这里是衍生工程实现建议。

Related Event IDs: `event:2026-10-15-industrial-ai-safety-evaluation-framework`. Related Field Note IDs: `fieldnote:2026-11-industrial-ai-three-tier-safety-eval`.

## 2026-11-19 Benchmark Trace 与基础设施故障归因

Field Note — AgentCompass：Model × Benchmark × Harness × Environment 的可复现 Agent Eval 工程：将 environment/harness/benchmark、task manifest、tool trajectory、scorer 和失败分类一起记录；2026-11-18 v1.1.1 release 进一步区分 `environment_failed` 与 `harness_failed`，并修复子进程超时清理等运行时问题。基础设施故障不应成为零分的模型能力样本，复测需固定版本与运行环境。尚未在个人项目中执行该实验。

Related Field Note ID: `fieldnote:2026-11-agentcompass-reproducible-agent-eval`.

## 2026-11-24 Cross-runtime telemetry contract

Field Note — OpenTelemetry GenAI：异构 Agent Trace、独占调用计数与成本对账：按独占 agent invocation 统计自身 model/tool attempts（含失败），子 Agent 独立归因；客户端看不到的 provider-side 工具不得填零。锁定规范版本、测试重复 instrumentation、采样、敏感数据与账单差异；独立 effect/approval ledger 不依赖采样 trace。GenAI agent/tool conventions 仍为 Development，不代表所有 SDK 已兼容。

Related Field Note ID: `fieldnote:2026-11-otel-agent-telemetry-contract`。Sources: [OpenTelemetry GenAI metrics](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-metrics.md) · [tool execution conventions](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/execute-tool.md)。
