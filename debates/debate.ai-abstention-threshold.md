---
id: "debate:ai-abstention-threshold"
title: "When should an AI abstain instead of answering?"
type: debate
category: "Eval / Observability"
status: "Open"
last_reviewed: 2026-11-09
source_urls:
  - "https://openai.com/index/measuring-how-ai-agents-handle-wet-lab-science/"
related_ids:
  - "concept:evidence-sufficiency"
  - "concept:agent-evaluation"
evidence_strength: "A — Primary / formal"
evidence_status: "open methodological debate; conclusions may change"
---

# When should an AI abstain instead of answering?

> 开放研究问题。支持论点、反例和证据缺口并列保留，不把待验证判断写成共识。

## 核心问题

AI 应该在什么时候说“证据不足，不能判断”，而不是继续生成一个听起来合理的答案？

## 为什么难

如果过度 abstain，系统几乎没有自动化价值；如果过度回答，就会制造 unsupported conclusions。真实业务又常没有明确的 ground truth。

## 当前方向

需要把“正确拒绝过度推断”作为 Eval 的独立目标，与 accuracy 同时优化。常见信号包括：证据覆盖、冲突检测、置信度校准、控制组有效性和数据缺失程度。

## 当前判断

高风险场景应把 abstention 设计成**能力的一部分，而不是失败**。系统应该能明确指出缺少什么证据，以及下一步应该补什么数据。

## 什么证据会改变判断

如果可靠的 calibrated confidence / uncertainty estimation 能稳定预测真实错误，那么 abstention threshold 可以更多自动化；否则仍需要领域规则和人工复核。

## 相关资料

[OpenAI — BioBasicsBench](https://openai.com/index/measuring-how-ai-agents-handle-wet-lab-science/)
