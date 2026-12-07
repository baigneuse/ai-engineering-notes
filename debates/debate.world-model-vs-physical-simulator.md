---
id: "debate:world-model-vs-physical-simulator"
title: "Can generative world models replace physical simulators?"
type: debate
category: "World Models / Robotics"
status: "Open"
last_reviewed: 2026-11-09
source_urls:
  - "https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation/"
related_ids:
  - "concept:world-model"
evidence_strength: "B — Strong but incomplete"
evidence_status: "open methodological debate; conclusions may change"
---

# Can generative world models replace physical simulators?

> 开放研究问题。支持论点、反例和证据缺口并列保留，不把待验证判断写成共识。

## 核心问题

像 Genie 4 这样的生成式世界模型，未来能否直接替代传统物理引擎和工程仿真器？

## 支持方

生成式世界模型具有更低的场景构建成本、更强的开放世界生成能力，并可能让 Agent 快速探索大量变化环境。

## 反方

工程仿真需要严格物理约束、可重复性、数值误差边界和可解释参数。当前世界模型仍存在 object permanence、长期漂移、复杂物理与空间准确性问题。

## 当前判断

近期更可能形成**混合架构**：世界模型负责生成场景、语义变化与高维环境；传统 simulator / physics engine 负责需要强物理可信度的部分。

## 什么证据会改变判断

如果生成式模型能在标准物理/工程 benchmark 上长期保持可重复、可校准的误差界，并通过真实系统闭环验证，那么替代范围会显著扩大。

## 相关资料

[Google DeepMind — Genie 4](https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation/)
