---
id: "event:2026-12-03-molmo3-spatial-grounding"
title: "Ai2 Molmo 3：视觉语言模型的几何感知与原生 grounding"
type: event
category: ["World Models / Robotics","Models & Reasoning"]
status: "Developing"
event_date: 2026-12-03
last_reviewed: 2026-12-07
source_urls:
  - "https://allenai.org/blog/molmo3"
related_ids:
  - "concept:agent-evaluation"
  - "debate:programmatic-vs-generative-visual-reasoning"
evidence_strength: "B — Strong but incomplete"
evidence_type: "Source claim"
source_type: "Official"
---

# Ai2 Molmo 3：视觉语言模型的几何感知与原生 grounding

> 事件日期：2026-12-03。请分别看待正式发布、原始来源主张及尚未独立验证的效果数字。

## Evidence and mechanism

4B/8B weights, data and code; point head rather than text coordinate generation, shared segmentation head, depth input, multi-view pointing, 3D boxes. Ai2 constructed 11 datasets using human/synthetic/curated data, point-level verification from calibrated multiview and depth evidence; missing 3D labels in 2D samples masked out of loss. Author reports RefDepth-Eval 79.9 vs Gemini 4 Argon 64.1 F1; 2D-to-3D augmentation ablation 67.7→48.0 F1 without augmentation in one single-task experiment. No independent reproduction. Not a replacement for calibrated CAD or metric scene reconstruction; single view ambiguity and domain shift remain.

## Experiment

Use synthetic or calibrated photos with known depth/occlusion, hold out camera angles, compare grounding and point depth against ground truth; measure segmentation overlap, depth error and uncertainty. Pair semantic proposals with exact geometry tools rather than letting VLM invent coordinates. Learn now / Try demo. Related Debate IDs: debate:programmatic-vs-generative-visual-reasoning.

Source: [https://allenai.org/blog/molmo3](https://allenai.org/blog/molmo3)
