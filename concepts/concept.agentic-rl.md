---
id: "concept:agentic-rl"
title: "Agentic RL"
type: concept
category: "Models & Reasoning"
status: "Active"
last_reviewed: 2026-11-12
source_urls:
  - "https://www.huawei.com/cn/news/2026/9/open-pangu"
related_ids:
  - "event:2026-09-28-openpangu-agentic-rl"
  - "event:2026-07-27-kimi-k3-open-weights-infra"
  - "fieldnote:2026-11-kimi-k3-moe-infra-engineering"
evidence_status: "curated source-based research; check individual claims"
---

# Agentic RL

> AI 工程知识库公开选编：研究资料与产品主张不代表独立复现。

## L0｜一句话

Agentic RL 是让模型不只学“答题”，而是学**怎么连续行动，把一个任务做完。**

## L1｜说人话

普通监督微调更像给模型看“标准答案”。Agentic RL 则把模型放进一个环境，让它规划、调用工具、得到结果，再根据最终任务表现得到奖励。

## L2｜典型训练单元

```txt
Task
→ Policy / Model
→ Action or Tool Call
→ Environment Result
→ New State
→ More Actions
→ Outcome
→ Reward
→ Policy Update
```

评价对象因此从单次 token 或答案扩展到完整 trajectory。

## L3｜关键难点

- reward design；
- sparse reward；
- tool execution safety；
- environment reproducibility；
- long-horizon credit assignment；
- reward hacking；
- rollout cost。

## L4｜2026 的产业信号

华为 openPangu-2.0-RL 公开强调面向 Agentic RL 的后训练能力，用于提升复杂任务中的自主规划与执行。这说明 Agent 能力竞争正在延伸到后训练基础设施，而不只是应用层 Harness。

## L5｜安全边界

如果训练允许模型执行真实代码或访问网络，RL 环境本身必须被隔离。否则“训练模型学会行动”同时也可能变成“给模型更多机会探索安全边界”。

## 参考资料

[华为 — openPangu-2.0 训练与 RL 代码开源](https://www.huawei.com/cn/news/2026/9/open-pangu)

## Infra / Eval 实战延伸（2026-11-12）

Kimi K3 open weights and training infrastructure released (MoonEP, FlashKDA, AgentEnv) 和 Field Note — Kimi K3：MoE 通信负载、Kernel 与 AgentEnv 基础设施的工程取舍：区分 RL 环境、Expert Parallel 通信和模型算子。公开仓库存在不等于所有工程性能/安全性已独立确认。

Related Field Note ID: `fieldnote:2026-11-kimi-k3-moe-infra-engineering`.
