---
id: "concept:agent-loop"
title: "Agent Loop"
type: concept
category: "Agent / Harness / Runtime"
status: "Active"
last_reviewed: 2026-11-09
source_urls:
  - "https://www.deepseek.com/harness/en/"
related_ids:
  - "event:2026-08-13-deepseek-harness"
  - "debate:model-vs-harness-capability"
evidence_status: "source-based research; claims not independently reproduced"
---

# Agent Loop

> 公开选编。来源主张不代表独立验证；尚未执行的实验仍是研究方案。

## L0｜一句话

Agent Loop 就是 Agent 的“工作节奏”：**看现状 → 决定下一步 → 调工具 → 看结果 → 再决定。**

## L1｜说人话

普通聊天通常是一问一答。Agent 则需要自己连续完成很多步：先查资料，再读文件，再运行代码，再检查结果。如果失败，就换方案。Agent Loop 决定这套循环什么时候继续、什么时候停止、什么时候交给人。

## L2｜专业结构

一个最小 Loop 通常是：

```txt
Observe State
   ↓
Reason / Plan
   ↓
Choose Action
   ↓
Execute Tool
   ↓
Observe Result
   ↺
```

工程上还需要加入 termination condition、step budget、timeout、retry、error policy、human approval 和 checkpoint。

## L3｜常见实现

- ReAct：reasoning 与 action 交替；
- Planner–Executor：规划器与执行器分离；
- Workflow + Agent 混合：固定关键流程，局部开放自主决策；
- Multi-agent：把循环分散到多个角色。

## L4｜真正困难的地方

Loop 太自由，会出现无效重复、工具滥用和成本膨胀；太固定，又退化成普通 workflow。

所以生产系统通常不是“越自主越好”，而是在不确定性高的步骤开放 Agent，在关键控制点保持确定性。

## L5｜评价问题

评价 Agent Loop 不能只看最终结果，还要看：

- 是否走了不必要步骤；
- 是否越权；
- 是否能从失败中恢复；
- 是否在达到目标后及时停止；
- 是否出现 reward hacking 或 evaluation gaming。

## 参考资料

[DeepSeek Harness](https://www.deepseek.com/harness/en/)
