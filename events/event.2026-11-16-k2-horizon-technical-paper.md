---
id: "event:2026-11-16-k2-horizon-technical-paper"
title: "K2-Horizon paper：Mixture-of-Value Attention、Uno decoding 与开放训练链"
type: event
category: ["Models & Reasoning","Infrastructure"]
status: "Confirmed"
event_date: 2026-11-16
last_reviewed: 2026-11-23
source_urls:
  - "https://arxiv.org/abs/2611.21003"
  - "https://ifm.ai/k2/"
related_ids:
  - "concept:agent-harness"
  - "concept:ai-finops"
  - "concept:evidence-sufficiency"
evidence_strength: "B — Strong but incomplete"
evidence_type: "Source claim"
source_type: "Paper"
---

# K2-Horizon paper：Mixture-of-Value Attention、Uno decoding 与开放训练链

> 事件日期：2026-11-16。此页保存相关证据与研究判断；来源声称的效果并非独立复现。

## 发生了什么；精确区分事件与发布

2026-11-16 arXiv 发布预印本 [K2-Horizon: A Frontier Fleet of Open Source Language Models](https://arxiv.org/abs/2611.21003)。这是本周研究论文的发表时间，**不是 K2-Horizon 模型首次上市日期**：开发方产品页年表明确写 K2 Horizon 2026-09。已经存在的模型家族从0.9B dense至375B-A23B MoE，共6尺寸。

## 可迁移的新技术

- **Mixture-of-Value Attention (MoVA)**：把 MoE 稀疏选择扩展到注意力 value 投影，在36B-A4B variant 与 softplus attention gate 结合，作者报告在共同训练数据下接近32B dense 的能力、仅约1/7 active parameters。
- **Uno diffusion adapters**：作者声称在无需单独 draft model 的情况下实现 lossless decoding acceleration，最高2.2×（对应特定模型/硬件/实验）；不可视为所有模型推理加速。
- **可审计性作为研究资产**：中间 checkpoint、预训练数据/构建流程、训练日志、训练评测/infra 代码发布，论文声称约10T合成预训练 tokens 与共享22T token corpus，支持真正跨模型控制变量研究；而不是只放权重。
- 官方资料：[ifm.ai/k2](https://ifm.ai/k2/)；训练数据、代码可从官方页面跳转。是否所有声明都被第三方完整复现实验尚待验证。

## Evidence & uncertainties

一级论文与研究团队产品页，可证“论文公开、源码/数据入口存在”。性能和透明度完备性仍属作者陈述，没有第三方独立复训。巨大模型训练极昂贵；同一 benchmark 的参考模型版本、推理方式和采样策略会影响比较。

## Practical decision

**Learn now**：先读 MoVA、Uno 算法图示与可复现 artefact manifest 的组织方式；**Career relevance**：模型结构、训练数据谱系、评测版本的“证据资产”理念有助于数据产品/企业 AI due diligence。**Skip for now**：不需要自行训375B；个人最有价值的是复用其 open experiment protocol、版本化数据和 benchmark artifact 管理。Related Portable IDs: concept:agent-harness, concept:ai-finops, concept:evidence-sufficiency.

## Primary

- [Paper submitted Nov 16](https://arxiv.org/abs/2611.21003)
- [Institute of Foundation Models K2 site](https://ifm.ai/k2/)
