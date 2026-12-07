---
id: "event:2026-11-20-medchembench-multicriteria-science-eval"
title: "MedChemBench：多目标化学推断与证据驱动的 Agent Eval"
type: event
category: ["AI for Science","Eval / Observability"]
status: "Confirmed"
event_date: 2026-11-20
last_reviewed: 2026-11-23
source_urls:
  - "https://openai.com/index/introducing-medchembench/"
related_ids:
  - "concept:agent-evaluation"
  - "concept:evidence-sufficiency"
evidence_strength: "B — Strong but incomplete"
evidence_type: "Source claim"
source_type: "Official"
---

# MedChemBench：多目标化学推断与证据驱动的 Agent Eval

> 事件日期：2026-11-20。此页保存相关证据与研究判断；来源声称的效果并非独立复现。

## 事件

2026-11-20 OpenAI 发布 MedChemBench，来自 117 篇论文/专利、包含 761 个分子结构的 99 道药物化学问题，考核结构还原、实验论证、排序选择、数值/类别属性预测。官方报告在 xhigh 下 GPT-6.2 Astra 得分84.5%，GPT-6 Astra 83.3%，GPT-6.1 Sol 82.0%，GPT-5.6 Sol 58.2%。

## 与普通 QA benchmark 的差异

在多个竞争性指标间权衡（活性、通透性、代谢稳定性），要求基于给定实验时点信息做推断，将之后实验结果作为隐藏标签，并对数值预测做部分评分；避免单纯答案解释流畅度。

## 局限

不是实验室新药成功率，也不直接证明模型能独立设计安全有效的药；化学结构识别、数值精度和数据泄漏风险分别需要看。出版物/专利数据可能在模型训练范围内；多目标权重/效用可能随决策者变化。

## Transfer

**Learn now / Career relevance**：企业分析 Agent 可借鉴“时点信息截断+多约束决策+数值 ground truth+部分分数”，比只测试单轮自然语言问答更可信。对个人产品不必复制化学任务。

## Sources

- [OpenAI MedChemBench introduction](https://openai.com/index/introducing-medchembench/)
- [Paper from primary page](https://openai.com/index/introducing-medchembench/)
