---
id: "event:2026-11-30-aws-project-c2"
title: "AWS Project C2：LLM 与自动推理联合发现并发缺陷"
type: event
category: ["AI for Science","Eval / Observability"]
status: "Developing"
event_date: 2026-11-30
last_reviewed: 2026-12-07
source_urls:
  - "https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss"
  - "https://aws.amazon.com/ai/agentic-ai/c2/"
related_ids:
  - "concept:agent-evaluation"
evidence_strength: "B — Strong but incomplete"
evidence_type: "Source claim"
source_type: "Official"
---

# AWS Project C2：LLM 与自动推理联合发现并发缺陷

> 事件日期：2026-11-30。请分别看待正式发布、原始来源主张及尚未独立验证的效果数字。

## Evidence and boundaries

AWS 11/30 英文公告（日本译文12/2，译文称英文12/1）报告在22个开源项目中发现800多个缺陷并分享修复，初期聚焦并发。LLM推断意图、形成候选；自动推理检查罕见事件顺序；每个发现提供可重现测试。预览有限，未核实所有维护者接受率、误报、成本。形式化工具也受规格、抽象、状态覆盖边界限制。

学习用不变量、状态机、反例和可重复测试来验证代码，而不只是让另一个模型review。可在玩具库存/订单并发场景验证重复扣减、重试幂等与事务竞态；保留原状态、反例轨迹、修复及回归。Learn now / Career relevance。产品 [https://aws.amazon.com/ai/agentic-ai/c2/](https://aws.amazon.com/ai/agentic-ai/c2/)

## Source

[https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss](https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss)
