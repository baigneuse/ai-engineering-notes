---
id: "fieldnote:2026-11-code-driven-visuals"
title: "Field Note — Simon Willison：可编辑的代码驱动视觉资产与渲染反馈"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-11-30
source_urls:
  - "https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/"
  - "https://arxiv.org/abs/2611.34813"
related_ids:
  - "event:2026-11-25-solve-vision-with-code"
  - "concept:agent-evaluation"
  - "concept:agent-harness"
evidence_status: "research synthesis; distinguish reported local tests from unexecuted proposals"
---

# Field Note — Simon Willison：可编辑的代码驱动视觉资产与渲染反馈

> 工程实践公开版：来源行为、作者主张、可复现实验设计和已执行的本地验证应分别对待。本文不代表生产级部署与独立基准复现。

## Original workflow

11/28 作者用 Gemini 4 Neon 在 AI Studio 研究事实、生成 kākāpō 保护海报 SVG，因环境不直接渲染 SVG，通过人工渲染截图回传定位文字溢出与插图问题，反复修正；作者公开完整 transcript、最终设计，并称核查数字。证据为可检查的单个示例，不是审美/耗时/费用 benchmark。来源含全文与 transcript 链接。

## Reusable workflow and choice

数据/事实、品牌 token、画布和布局约束→结构化 SVG/HTML/Canvas/Blender script→独立 renderer→截图/DOM/像素检查→定点修改组件→多语言/尺寸导出。事实需核原始资料，字体/文字不溢出、对齐、对比度、无外链和脚本风险、跨浏览器、源代码可编辑。利用程序化表达保持结构、参数、可复用性；生成模型擅长照片、复杂纹理、自然运动。混合路线：生成素材用于背景/纹理；代码负责可验证几何、字幕、品牌、时间轴、数据。避免把美观主观判断交给单一模型；对 SVG 不可信代码先隔离/清洗。

## Cost / reproduction

作者未公开统一耗时或 token 账单。比较一张中文/日文/英文同源产品卡的两条路线：直接图片生成 vs SVG/HTML + rendered screenshot；统计首稿时间、两次指定变更（文字和局部颜色）总耗时、修改后的非目标区域漂移、事实错误、可编辑元素和实际费用。无需新项目；可作为既有网站/作品集的可复用视觉资产。

## Evidence connection

11/25 Solve Vision with Code（[https://arxiv.org/abs/2611.34813](https://arxiv.org/abs/2611.34813)）为有符号 ground truth 的视觉任务提供独立于海报案例的对照证据；不证明所有视觉创作都应程序化。Related Event IDs: event:2026-11-25-solve-vision-with-code. Related Concept IDs: concept:agent-evaluation; concept:agent-harness. Learn now / Try now / Build into reusable asset.
