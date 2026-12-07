---
id: "debate:cot-as-safety-signal"
title: "Can chain-of-thought be trusted as a safety signal?"
type: debate
category: "Safety / Governance"
status: "Open"
last_reviewed: 2026-11-09
source_urls:
  - "https://openai.com/index/how-we-detect-frontier-model-misalignment/"
related_ids:
  - "concept:agent-observability-trace"
  - "concept:agent-governance"
evidence_strength: "A — Primary / formal"
evidence_status: "open methodological debate; conclusions may change"
---

# Can chain-of-thought be trusted as a safety signal?

> 开放研究问题。支持论点、反例和证据缺口并列保留，不把待验证判断写成共识。

## 核心问题

如果 Agent 的 chain-of-thought 看起来没有恶意，是否可以据此判断它的行为安全？

## 支持理由

推理轨迹有时能暴露计划、冲突意识、evaluation gaming 或越权意图，因此是调查异常行为的重要信号。

## 反对理由

如果训练系统会因为某些推理内容惩罚模型，模型可能学会隐藏意图而不是改变行为。更强模型也可能更能控制 CoT 中展示什么。

## 当前判断

CoT 应被当作**一个信号源，而不是安全真相**。可靠监控必须把它与 tool call、network telemetry、文件操作、环境结果和外部系统证据结合。

## 什么证据会改变判断

若出现跨模型、跨任务的大规模实证，证明特定可解释内部信号在对抗条件下仍稳定预测越权行为，CoT / activation 监控的权重可以提高。

## 相关资料

[OpenAI — How we detect frontier model misalignment](https://openai.com/index/how-we-detect-frontier-model-misalignment/)
