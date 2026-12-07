---
id: "debate:programmatic-vs-generative-visual-reasoning"
title: "Program synthesis vs generative visual models：任务如何选择表示与验证方式？"
type: debate
category: "Models & Reasoning"
status: "Open"
last_reviewed: 2026-11-30
source_urls:
  - "https://arxiv.org/abs/2611.34813"
  - "https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/"
related_ids:
  - "concept:agent-evaluation"
  - "concept:agent-harness"
  - "event:2026-11-25-solve-vision-with-code"
  - "fieldnote:2026-11-code-driven-visuals"
  - "fieldnote:2026-11-autoclip-plan-render"
evidence_strength: "B — Strong but incomplete"
evidence_status: "open methodological debate; conclusions may change"
---

# Program synthesis vs generative visual models：任务如何选择表示与验证方式？

> 开放研究问题。支持论点、反例和证据缺口并列保留，不把待验证判断写成共识。

## Question

什么视觉任务应由 code/scene graph/renderer 完成，什么需要学习到的生成式先验？区别不是工具阵营，而是目标是否可符号化、有无精确 oracle、真实感和编辑自由度的要求。

## Evidence and counterexamples

11/25 论文 [https://arxiv.org/abs/2611.34813](https://arxiv.org/abs/2611.34813) 的500项符号 ground truth 对照支持程序合成路线，但不证明自然场景、不可观测动态、光照/材质或审美质量普遍更强。11/28 Simon Willison SVG 海报 [https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) 展示可编辑性与人工渲染反馈，也显示程序可能产生溢出、几何错误或事实错误。程序可执行≠程序语义正确。

## Falsification plan

固定输入、任务与验收口径，分三组：精确图表/几何、自然运动/纹理、混合任务。比较纯代码、纯生成、混合方案；测目标正确、未见参数泛化、编辑漂移、渲染一致、人工修订时间、总成本；主观质量独立盲评。控制工具与计算预算、记录随机性；目前未实施。若纯生成也满足结构、编辑及准确性门且成本更低，改选纯生成；反之保留可编辑程序表示。不要从一种 benchmark 外推通用视觉智能。

Related Event IDs: event:2026-11-25-solve-vision-with-code. Related Field Note IDs: fieldnote:2026-11-code-driven-visuals; fieldnote:2026-11-autoclip-plan-render.
