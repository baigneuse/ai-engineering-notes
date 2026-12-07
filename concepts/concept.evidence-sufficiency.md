---
id: "concept:evidence-sufficiency"
title: "Evidence Sufficiency"
type: concept
category: "Eval / Observability"
status: "Active"
last_reviewed: 2026-11-18
source_urls:
  - "https://openai.com/index/measuring-how-ai-agents-handle-wet-lab-science/"
related_ids:
  - "event:2026-11-06-biobasicsbench"
  - "event:2026-06-03-nda-industry-datasets-implementation"
  - "debate:ai-abstention-threshold"
  - "fieldnote:2026-11-ai-ready-dataset-quality-value-gates"
evidence_status: "source-based research; claims not independently reproduced"
---

# Evidence Sufficiency

> 公开选编。来源主张不代表独立验证；尚未执行的实验仍是研究方案。

## L0｜一句话

Evidence Sufficiency 问的是：**这些证据真的够支持这个结论吗？**

## L1｜说人话

AI 最危险的错误之一，不是“什么都不知道”，而是手里只有一半证据却很自信地下结论。

在实验、财务、医疗、经营分析等场景里，一个可靠系统必须知道什么时候应该说：现在还不能判断，需要更多数据或人工确认。

## L2｜为什么传统正确率不够

标准 benchmark 往往默认每道题都有一个可回答的正确答案。但真实世界存在：

- 缺失数据；
- 控制组失败；
- 相互冲突的证据；
- 样本不足；
- 观测噪声；
- 因果链断裂。

所以 Eval 需要同时评价：结论是否正确、证据是否充分、置信度是否校准、是否应当 abstain。

## L3｜可设计的指标

- unsupported conclusion rate；
- appropriate abstention rate；
- evidence citation coverage；
- contradiction detection；
- request-for-more-data quality；
- confidence calibration。

## L4｜BioBasicsBench 的启示

OpenAI 与 Ligo 在 2026 年发布 BioBasicsBench，用 100 个湿实验室任务测试模型对原始实验数据的理解，并明确测试模型能否识别“现有证据不足以支持结论”的情况。

这类评测思想可以直接迁移到企业数据分析 Agent：不要只奖励“给出结论”，还要奖励“正确拒绝过度推断”。

## L5｜企业意义

在经营分析里，AI 看到销售下降并不意味着它有资格直接归因于价格、渠道或竞争对手。Evidence Sufficiency 能把“分析能力”与“证据纪律”结合起来。

## 参考资料

[OpenAI — BioBasicsBench](https://openai.com/index/measuring-how-ai-agents-handle-wet-lab-science/)

## 2026-11-18 新证据：官方 AI-Ready 数据集与工业安全评测

National Data Administration issues 2026 industry high-quality dataset implementation plan。国家数据局 2026 年行业数据集方案要求「数据质量验证 + 模型应用反馈」并重；数据集条目数量、标注准确率与下游业务结论的可支持程度不是同一个证据级别。

Related Event IDs: `event:2026-06-03-nda-industry-datasets-implementation`. Related Field Note IDs: `fieldnote:2026-11-ai-ready-dataset-quality-value-gates`.
