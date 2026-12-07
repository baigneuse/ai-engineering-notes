---
id: "event:2026-11-25-solve-vision-with-code"
title: "Solve Vision with Code：符号可解视觉任务的程序合成对照"
type: event
category: ["Models & Reasoning","Eval / Observability"]
status: "Developing"
event_date: 2026-11-25
last_reviewed: 2026-11-30
source_urls:
  - "https://arxiv.org/abs/2611.34813"
related_ids:
  - "concept:agent-evaluation"
  - "concept:agent-harness"
  - "fieldnote:2026-11-code-driven-visuals"
evidence_strength: "B — Strong but incomplete"
evidence_type: "Source claim"
source_type: "Paper"
---

# Solve Vision with Code：符号可解视觉任务的程序合成对照

> 事件日期：2026-11-25。请分别看待正式发布、原始来源主张及尚未独立验证的效果数字。

## Evidence

11/25 arXiv v1：500项 VBVR-Pro-Bench 任务，用相同首帧、提示、输出规格和 evaluator 比较 Coding Agent 生成渲染程序与视频模型。作者报告三闭源 Agent 0.923/0.894/0.893，均比最强视频模型高0.22以上；最强被测开放权重 GLM-5 为0.572。区分可迁移描绘程序与硬编码特定答案程序。尚未独立复现；任务有符号 ground truth，不可推论照片、真实动态物理或电影生成全面优于视频模型。

## Transfer

程序化图像/视频并不新；新证据是控制输入输出与评分器的对照实验。可在可参数化图形中保存 scene JSON、SVG/Canvas/Blender 源码、渲染帧与验证结果。加入未见参数、遮挡、不同尺寸，防止硬编码碰巧通过；对真实材质、人物运动使用适合的生成模型，混合工作流。Learn now / Build into asset。关联 fieldnote:2026-11-code-driven-visuals。

## Source

[https://arxiv.org/abs/2611.34813](https://arxiv.org/abs/2611.34813)
