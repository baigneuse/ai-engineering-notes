---
id: "concept:world-model"
title: "World Model"
type: concept
category: "World Models / Robotics"
status: "Active"
last_reviewed: 2026-11-19
source_urls:
  - "https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation/"
  - "https://www.agibot.com/article/231/detail/129.html"
related_ids:
  - "debate:world-model-vs-physical-simulator"
  - "event:2026-10-27-genie-4"
  - "event:2026-10-22-agibot-world-physical-reasoning"
  - "event:2026-10-23-agibot-genie-studio-2-release"
  - "fieldnote:2026-11-agibot-physical-reasoning-data"
  - "fieldnote:2026-11-agibot-genie-studio-ops-flywheel"
evidence_status: "curated source-based research; check individual claims"
---

# World Model

> AI 工程知识库公开选编：研究资料与产品主张不代表独立复现。

## L0｜一句话

World Model 是让 AI 不只理解“现在看到什么”，还尝试预测：**如果我做这件事，世界接下来会怎么变。**

## L1｜说人话

普通图像模型像在看照片；世界模型更像在脑中做小型模拟。它试图学习物体、人物、环境和动作之间的变化规律，让 Agent 可以先“想象结果”再行动。

## L2｜专业视角

世界模型通常学习环境状态 $s_t$、动作 $a_t$ 与下一状态 $s_{t+1}$ 之间的关系：

$$
P(s_{t+1} \mid s_t, a_t)
$$

实际系统可能直接在视频、潜在表示、3D 状态或多模态空间中建模。

## L3｜用途

- 机器人训练与规划；
- 游戏与交互式模拟；
- 自动驾驶；
- 工业仿真；
- Agent 行动前的 counterfactual simulation；
- 生成式环境设计。

## L4｜Genie 4 的意义

Google DeepMind 在 2026 年发布 Genie 4，强调实时可交互世界生成、原生音频和更强的环境一致性，并把世界模型视为安全训练机器人和 Agent 的潜在环境层。

## L5｜当前边界

世界模型还不是可靠的物理引擎。长期一致性、object permanence、复杂物理、多智能体互动和空间精度仍是明显难点。

因此：**可生成 ≠ 可仿真；看起来合理 ≠ 物理上正确。**

## 参考资料

[Google DeepMind — Genie 4](https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation/)

## Physical Reasoning 数据与 World Model 区别（2026-11-15）

AGIBOT WORLD 2026 Release 4 opens Physical Reasoning dataset（2026-10-22）及 Field Note — AgiBot Physical Reasoning：Goal×State→Decision→Action 的数据与评测设计。这套数据以相同目标在不同状态下的任务分解、动作步骤、结果标注为特色。它能够支持状态条件决策与任务执行评测，却**不是**生成式世界仿真器本身。需分开考察 decision correctness、action success 和物理状态预测；尚无独立复现的模型泛化结论。

Related Event ID: `event:2026-10-22-agibot-world-physical-reasoning`
Related Field Note ID: `fieldnote:2026-11-agibot-physical-reasoning-data`.

Source: [AGIBOT official release, 2026-10-22](https://www.agibot.com/article/231/detail/129.html)

## 2026-11-19 机器人训练飞轮与仿真/真机边界

AGIBOT unveils Genie Studio 2.0: Flywheel, Agent and Monitor for embodied AI operations及 Field Note — Genie Studio 2.0：机器人技能飞轮、任务编排与舰队运维的实际验收门 将机器人数据/训练/仿真、技能编排与多机监控分开。Genie Sim 所代表的仿真环境与生成式 World Model 不可直接等同；仿真测试结果不能替代真实现场设备联锁、延时、故障重放和作业质量验收。相关成功率/部署速度为厂商披露。

Related Event ID: `event:2026-10-23-agibot-genie-studio-2-release`. Related Field Note ID: `fieldnote:2026-11-agibot-genie-studio-ops-flywheel`.
