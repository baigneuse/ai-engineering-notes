---
id: "concept:agent-harness"
title: "Agent Harness"
type: concept
category: "Agent / Harness / Runtime"
status: "Active"
last_reviewed: 2026-11-19
source_urls:
  - "https://www.deepseek.com/harness/en/"
  - "https://aliyun.github.io/ai-agent-handbook/en/"
  - "https://microsoft.github.io/FreeHand/"
  - "https://github.com/openai/mcpfs"
  - "https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents"
related_ids:
  - "event:2026-08-13-deepseek-harness"
  - "event:2026-09-22-alibaba-ai-agent-handbook"
  - "debate:model-vs-harness-capability"
  - "debate:agent-control-plane-standard"
  - "fieldnote:2026-11-agentcompass-reproducible-agent-eval"
  - "event:2026-12-01-freehand-harness"
  - "event:2026-12-01-aws-greenlight"
  - "fieldnote:2026-12-mcpfs-filesystem-tools"
  - "fieldnote:2026-12-visual-harness-source-comparison"
evidence_status: "source-based research; claims not independently reproduced"
---

# Agent Harness

> 公开选编。来源主张不代表独立验证；尚未执行的实验仍是研究方案。

## L0｜一句话

**Harness 是模型外面的“工作系统”**：给模型工具、状态、权限、运行环境、日志和恢复机制，让它从“会回答”变成“能做事”。

## L1｜说人话

把大模型想成一个很聪明但刚入职的人。它会思考，但如果没有电脑、文件、账号权限、工具清单、任务记录和安全边界，就很难稳定完成长期工作。Harness 就像把这些工作条件一次配齐。

它通常负责：任务怎么循环执行、上下文怎么保存、什么时候调用工具、命令在哪里运行、失败后如何恢复、哪些动作需要审批，以及全过程如何留下证据。

## L2｜专业定义

在 Agent 系统里，Harness 是包围模型的确定性工程层。常见组件包括：

`Agent Loop + Session/State + Context + Memory + Tool/Skill Registry + Sandbox + Subagent + Checkpoint + Observability + Eval + Security Policy`

模型负责概率性的理解、推理与生成；Harness 负责把这些能力约束成可持续运行的系统行为。

## L3｜工程结构

```txt
Task / User
   ↓
Agent Loop
   ↓
Context + State
   ↓
Model
   ↓
Tool / Skill Router
   ↓
Sandbox / External Systems
   ↓
Execution Result
   ↓
Event Log / Trace / Checkpoint
   ↓
Eval / Governance / Recovery
```

真正难点通常不在“接一个模型 API”，而在跨层状态一致性、权限边界、失败恢复、工具幂等性和可观测性。

## L4｜真实产品映射

- DeepSeek Harness：公开预览并开源，强调可组合插件和“everything is a plugin”的架构。
- Alibaba Cloud AI Agent Handbook：把企业 Agent 的架构、构建、运行、治理和优化拆成完整生命周期。
- Claude Code / Codex 等产品也包含 Harness 能力，但产品边界和可替换程度不同。

## L5｜常见误区与边界

- **Harness ≠ Agent Framework**：Framework 更像开发库；Harness 更强调运行时、状态、安全和持续执行。
- **Harness ≠ 模型能力**：强模型放进弱 Harness，长期任务依然可能不稳定。
- **Harness 不保证正确**：它只能让失败更可控、更可诊断、更可回滚。

## 为什么重要

企业 AI 的竞争会越来越多地发生在模型之外：谁能把 Agent 的状态、工具、权限、执行和评测做成可靠基础设施，谁才更接近生产级能力。

## 参考资料

- [DeepSeek Harness](https://www.deepseek.com/harness/en/)
- [Alibaba Cloud AI Agent Handbook](https://aliyun.github.io/ai-agent-handbook/en/)

## 2026-11-19 AgentCompass：Harness 作为可控实验变量

Field Note — AgentCompass：Model × Benchmark × Harness × Environment 的可复现 Agent Eval 工程 使用 Harness adapter 将工具调用、prompt policy、task loop 与 Benchmark/Model/Environment 分开，支持固定其他变量后对比单一 Harness 设计，防止把沙盒错误误判成模型失败。v1.1.1（2026-11-18）统一常见 Harness 参数，旧参数别名与冲突需要启动前检查。属于项目方开源发布，未做独立任务实测。

Related Field Note ID: `fieldnote:2026-11-agentcompass-reproducible-agent-eval`.

## 2026-12-07 方法更新：分离策略脚手架、接口与执行边界

把 Harness 进一步分成三条可独立调整的轴：①策略脚手架（固定工作流、记忆压缩、超时）决定模型如何求解；②执行接口（shell、API、MCP、按需文件发现）决定动作的表达和上下文开销；③强制执行边界（身份、权限、预算、审计、恢复）决定动作是否获准。Freehand 的前沿模型对照支持第一轴减轻，mcpfs 展示第二轴的不同实现，AWS Greenlight 体现第三轴的确定性策略检查。三轴可组合，并非一条“轻/重”连续谱。作者测试不等于生产级安全证明。

Related Event IDs: event:2026-12-01-freehand-harness; event:2026-12-01-aws-greenlight. Related Field Note IDs: fieldnote:2026-12-mcpfs-filesystem-tools; fieldnote:2026-12-visual-harness-source-comparison. Sources: [https://microsoft.github.io/FreeHand/](https://microsoft.github.io/FreeHand/) ; [https://github.com/openai/mcpfs](https://github.com/openai/mcpfs) ; [https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents](https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents)
