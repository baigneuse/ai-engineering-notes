---
id: "concept:agent-memory"
title: "Agent Memory"
type: concept
category: "Context / Memory / RAG"
status: "Active"
last_reviewed: 2026-11-09
source_urls:
  - "https://aliyun.github.io/ai-agent-handbook/en/"
related_ids:
  - "event:2026-09-22-alibaba-ai-agent-handbook"
evidence_status: "source-based research; claims not independently reproduced"
---

# Agent Memory

> 公开选编。来源主张不代表独立验证；尚未执行的实验仍是研究方案。

## L0｜一句话

Memory 让 Agent 记住“以后还值得用的信息”，而不是单纯把聊天历史永久保存。

## L1｜说人话

一个人不会把每天听到的每句话都当成长期记忆。Agent 也一样：如果什么都记，Memory 很快会被噪声和过期信息污染；如果什么都不记，就无法持续工作。

## L2｜常见分类

- Working memory：当前任务短期状态；
- Episodic memory：过去发生过什么；
- Semantic memory：稳定事实与知识；
- Procedural memory：怎样做某类任务；
- User / organization memory：偏好、角色、规则与长期上下文。

## L3｜Memory pipeline

```txt
Observe
→ Decide whether to store
→ Normalize / summarize
→ Attach source + date
→ Retrieve when relevant
→ Reconcile conflicts
→ Update / forget
```

## L4｜主要风险

- 记错；
- 旧信息覆盖新决定；
- 把推断当事实；
- Prompt injection 污染长期记忆；
- 敏感信息被长期保存；
- 不同用户或项目之间记忆串线。

## L5｜工程判断

Memory 的价值不在“存得多”，而在于能不能正确决定 **what to remember / when to recall / when to revise / when to forget**。

## 参考资料

[Alibaba Cloud AI Agent Handbook](https://aliyun.github.io/ai-agent-handbook/en/)
