---
id: "concept:context-engineering"
title: "Context Engineering"
type: concept
category: "Context / Memory / RAG"
status: "Active"
last_reviewed: 2026-11-18
source_urls:
  - "https://aliyun.github.io/ai-agent-handbook/en/"
related_ids:
  - "event:2026-09-22-alibaba-ai-agent-handbook"
  - "event:2026-11-11-databricks-genie-ontology-ga"
  - "event:2026-06-03-nda-industry-datasets-implementation"
  - "fieldnote:2026-11-anolisa-runtime-tokenless"
  - "fieldnote:2026-11-production-data-agent-evidence-map"
  - "fieldnote:2026-11-ai-ready-dataset-quality-value-gates"
evidence_status: "source-based research; claims not independently reproduced"
---

# Context Engineering

> 公开选编。来源主张不代表独立验证；尚未执行的实验仍是研究方案。

## L0｜一句话

Context Engineering 是在解决：**模型这一刻到底需要看到什么，才能做出正确下一步。**

## L1｜说人话

上下文不是“把所有资料都塞进去”。信息越多不一定越好：噪声、冲突、过期信息和错误历史都会让模型偏离任务。

所以真正的问题是：哪些资料必须进来、哪些可以摘要、哪些要实时查、哪些只能在特定权限下提供。

## L2｜常见组成

- system / policy instructions；
- user task；
- session state；
- retrieved knowledge；
- memory；
- tool schemas；
- execution history；
- environment state；
- human feedback。

## L3｜关键动作

- retrieval；
- ranking；
- summarization；
- compression；
- conflict resolution；
- recency control；
- provenance tracking；
- context budgeting。

## L4｜与 RAG 的关系

RAG 只是 Context Engineering 的一个子问题：从外部知识库检索资料。

Context Engineering 还要处理运行状态、工具返回、权限、历史任务和长期记忆，范围更大。

## L5｜企业价值

很多企业 Agent 的实际瓶颈并不是模型不够聪明，而是业务语义、指标定义、数据权限和上下文拼装方式没有被设计清楚。

## 参考资料

[Alibaba Cloud AI Agent Handbook](https://aliyun.github.io/ai-agent-handbook/en/)

## 实战证据延伸（2026-11-11）

Field Note — ANOLISA：Tool-output 压缩、运行隔离与可复现成本评价。特别关注压缩 token、真实账单、检索后正确率与故障恢复的不同分母，收益数字尚未独立复现。

Related Field Note ID: `fieldnote:2026-11-anolisa-runtime-tokenless`

## 企业共享语义上下文（2026-11-14）

Databricks Genie Ontology reaches GA with authority-ranked enterprise context 是一个新案例：将 learned snippets（从 SQL/dashboard/notebook 抽取）与 business owner 认证的 Domains / Pages / Metric Views 分层管理，再通过 authority-aware ranking 将可信定义提供给 Agent。官方公告中 Power BI 外部语义为 Beta，Tableau/Sigma 还未正式支持，不能把产品愿景当成交付能力。其真实抽取错误、权限同步和 ROI 仍需独立研究。

Field Note — Production Data Agent 证据地图：Ingestion→Governance→Metric Views→Genie 的采用边界 记录 Zalando、Coty、Workday 的真实组织资产与对话分析落地，但不等于数据工程生命周期已经自动自治。

Related Event ID: `event:2026-11-11-databricks-genie-ontology-ga`
Related Field Note ID: `fieldnote:2026-11-production-data-agent-evidence-map`

## 2026-11-18 新证据：官方 AI-Ready 数据集与工业安全评测

National Data Administration issues 2026 industry high-quality dataset implementation plan。数据集需要业务场景、来源授权、领域术语和版本化专家标注，而不是把所有数据一股脑塞进模型。模型预标注、人工校准、质检与回归是方案提出的技术方向，具体阈值须依业务任务设计。

Related Event IDs: `event:2026-06-03-nda-industry-datasets-implementation`. Related Field Note IDs: `fieldnote:2026-11-ai-ready-dataset-quality-value-gates`.
