---
id: "event:2026-11-17-gpt62-astra-sol"
title: "GPT-6.2 Astra / Sol：专业 Agent 的任务成本与缓存分层"
type: event
category: ["Models & Reasoning","Agent / Harness / Runtime"]
status: "Confirmed"
event_date: 2026-11-17
last_reviewed: 2026-11-23
source_urls:
  - "https://openai.com/index/introducing-gpt-6-2-astra-sol/"
  - "https://help.openai.com/en/articles/9624314-model-release-notes"
related_ids:
  - "concept:agent-evaluation"
  - "concept:ai-finops"
  - "concept:agent-harness"
evidence_strength: "B — Strong but incomplete"
evidence_type: "Source claim"
source_type: "Official"
---

# GPT-6.2 Astra / Sol：专业 Agent 的任务成本与缓存分层

> 事件日期：2026-11-17。此页保存相关证据与研究判断；来源声称的效果并非独立复现。

## 发生了什么 / What happened

2026-11-17 OpenAI 发布 GPT-6.2 Astra 与 Sol；API 名称为 `gpt-6.2-astra` / `gpt-6.2-sol`。Astra 标准百万 token 价格：input \$8、cached input \$0.40、output \$40；Sol：input \$2、cached input \$0.10、output \$10。官方主张更少输出 token、更多长任务完成、专业文档/表格/代码质量提升，强调稳定前缀便于 prompt cache 重用。

## 新意 vs 旧概念

大/小模型分层和缓存原理并不新。新的可核实事实是明确的 API 型号、计费档位、发布时的特定评测/能力展示。官方宣称 Agents’ Last Exam 等榜单提升，但交叉模型比较依赖各自运行配置、榜单任务与回退模型处理。

## 证据 / uncertainty

发布、价格、API 可用性：官方一级来源，已确认。模型性能与成本优势：厂商自测为主，必须在相同任务、同一权限/工具/harness 下独立测量；$ / token 不能替代 $ / 成功任务。引入高能力模型可能带来过度工具使用、较高成本、重复工作。

## Practical transfer

**Try now**：在真实项目取 10 个复杂任务、10 个常规任务，分别用 Sol / Astra，测 (1) end-to-end success；(2)人工修改分钟；(3)总 token、cached token；(4)失败重试；(5)错误副作用。条件路由而不是凡复杂即使用最贵模型。作品集/面试可展示 `quality-cost frontier`，不需要新建一个模型管理平台。

## Sources

- [OpenAI original release](https://openai.com/index/introducing-gpt-6-2-astra-sol/)
- [Release notes](https://help.openai.com/en/articles/9624314-model-release-notes)
