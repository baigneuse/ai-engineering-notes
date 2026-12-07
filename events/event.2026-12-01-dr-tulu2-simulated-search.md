---
id: "event:2026-12-01-dr-tulu2-simulated-search"
title: "DR Tulu 2 / DR-Anything：离线搜索环境训练研究 Agent"
type: event
category: ["Context / Memory / RAG","Models & Reasoning","Eval / Observability"]
status: "Developing"
event_date: 2026-12-01
last_reviewed: 2026-12-07
source_urls:
  - "https://allenai.org/blog/dr-tulu2"
related_ids:
  - "concept:agent-evaluation"
evidence_strength: "B — Strong but incomplete"
evidence_type: "Source claim"
source_type: "Official"
---

# DR Tulu 2 / DR-Anything：离线搜索环境训练研究 Agent

> 事件日期：2026-12-01。请分别看待正式发布、原始来源主张及尚未独立验证的效果数字。

## Evidence and boundaries

Ai2 公开4B模型及训练基础设施。文档集合+种子→证据搜索→生成问题和 rubric→加入干扰性真实网页→BM25 本地模拟→RL→真实 Web 评测。作者报告搜索API成本 \$17.52 vs \$4,548；平均等待0.8s vs 186s；十基准均分49.3，基础模型30.8。仅搜索成本而非训练总成本；作者称所测任务未见 sim-to-real gap，不能保证新域。较弱检索器可迫使 Agent 学会反复查询，是环境设计而非盲目优化 retriever 的启示。

个人实验不需RL：对许可语料构建冻结快照、生成带跨文档证据/版本冲突/无答案的问题与干扰项，人工抽检rubric，固定检索接口对比策略，再留出未见语料与真实搜索验证；防止合成问题泄漏、评价循环和时态漂移。Learn now / Build into asset。

## Source

[https://allenai.org/blog/dr-tulu2](https://allenai.org/blog/dr-tulu2)
