---
id: "event:2026-11-18-research-acceleration-jagged-frontier"
title: "OpenAI Jagged Frontier：Agent 研究成功率与投入—产出断裂"
type: event
category: ["Agent / Harness / Runtime","Eval / Observability"]
status: "Confirmed"
event_date: 2026-11-18
last_reviewed: 2026-11-23
source_urls:
  - "https://openai.com/index/research-acceleration-jagged-frontier/"
related_ids:
  - "concept:agent-evaluation"
  - "concept:ai-finops"
  - "concept:evidence-sufficiency"
evidence_strength: "B — Strong but incomplete"
evidence_type: "Source claim"
source_type: "Official"
---

# OpenAI Jagged Frontier：Agent 研究成功率与投入—产出断裂

> 事件日期：2026-11-18。此页保存相关证据与研究判断；来源声称的效果并非独立复现。

## 研究与量化观察

OpenAI 于 2026-11-18 公开内部科研 Agent 使用与绩效的补充测量。3月→10月，估计人类需2–4小时任务的自动成功率 23%→46%；4–8小时任务 13%→35%。但任务差异极大：监测训练运行约79%，启动训练约35%，编写推理/服务栈代码约25%。研究者 agent 消耗中位数按 API 标价估算达 \$2,400/天，p90 \$23,000/天；**标价等价不等于现金支出或 ROI**。每位研究者 Agent workday 从0.5增长到5.7，也不等于人类节省5.2天。

## 新增知识

首次将本机构内部 Agent 投入、过程、任务成功率与模型能力指标放在同一报告框架，强制区分**活动增加**与**真正研究进步**。此前相关议题已有讨论；本次新鲜的是分任务、跨月份量化数据，而非“AI 提升研究效率”这一叙事。

## 证据与局限

官方内部原始报告，方法部分可查；样本分布、任务定义、权限/人员配置、选择效应以及自有 OECI 的基准构成都影响可外推性。成功率是估计而非独立审计，行业层面复制需谨慎。报告也说明自身 OECI 与 Epoch ECI 的模型排序不同。

## Transferable workflow

**Learn now / Career relevance**：把项目评价拆为 INPUT（资源/时间）→ PROCESS（执行、人工纠正）→ OUTPUT（正确的已接受成果）→ OUTCOME（业务质量/速度/金额）。每类任务单独统计成功率与 retry，不用生成行数或 Agent 使用量等 proxy 冒充价值。可用在企业 AI PoC、个人产品以及面试中的 ROI 论证。

## Primary

- [OpenAI research acceleration full report](https://openai.com/index/research-acceleration-jagged-frontier/)
