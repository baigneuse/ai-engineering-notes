---
id: "concept:agent-memory"
title: "Agent Memory"
type: concept
category: "Context / Memory / RAG"
status: "Active"
last_reviewed: 2026-12-27
source_urls:
  - "https://aliyun.github.io/ai-agent-handbook/en/"
  - "https://aliyun.github.io/ai-agent-handbook/en/cases/chapter-25/agent-memory.html"
  - "https://arxiv.org/abs/2410.10813"
  - "https://github.com/xiaowu0162/LongMemEval"
related_ids:
  - "event:2026-09-22-alibaba-ai-agent-handbook"
evidence_status: "source-reviewed; synthetic temporal and authority microtest rerun 2026-12-28; natural-language extraction not tested"
---

# Agent Memory

## 更新记录｜2026-12-27：为什么记住正确的话仍会做错事？

设想一个每周排练的合唱团。第一周负责人指定 A 厅为常规地点；第二周只借 B 厅一次；第三周助手猜测以后都去 B，负责人则宣布第五周起改去 C 厅；第四周负责人补充第六周 C 厅不可用，地点待定。第四周应该去 A，第六周不能武断填写 C，第七周又恢复 C。

这组虚构通知揭示两个时间维度：消息何时被获知（transaction/knowledge time），与其所描述的安排何时有效（valid time）。用新值覆盖旧值会提前实施未来安排，也会把一次例外扩展到永久。即使保存有效期，如果把助手的猜测当成负责人的决定，第四周仍会被错误地安排在 B。

撤销也不是空值：第六周“待定”主动否定了旧安排；跳过空值会产生错误。经历、常规规则、临时例外和操作方法需要不同的身份。短索引可以告诉助手先查询指定周的权威通知，而详细证据保存在主题笔记中。

一个反例限制了来源白名单：若负责人随后回复“第四周照助手刚才说的办”，那句原先不具权威的建议成为被确认的对象。只留下负责人发言会让指代失去依据。应保存确认事件与被确认内容的关联，而不是永久排除助手发言。

## 可复现对照

以下合成测试来自 12 月 27 日的研究，12 月 28 日独立复算了三个过滤策略。每行是获知截止周、目标周、期望、最新消息、有效期过滤、再检查确认人。问号表示地点待定。

```text
2  1  A  B  A  A
2  2  B  B  B  B
2  3  A  B  A  A
3  4  A  C  B  A
3  5  C  C  C  C
4  6  ?  ?  ?  ?
4  7  C  ?  C  C
4  2  B  ?  B  B
```

三个策略分别得到 3/8、7/8、8/8。复算代码（JavaScript）：

```javascript
const notes = [[1,"leader",1,Infinity,"A"],[2,"leader",2,2,"B"],[3,"helper",3,Infinity,"B"],[3,"leader",5,Infinity,"C"],[4,"leader",6,6,"?"]];
const questions = [[2,1,"A"],[2,2,"B"],[2,3,"A"],[3,4,"A"],[3,5,"C"],[4,6,"?"],[4,7,"C"],[4,2,"B"]];
const scores = [0,0,0];
for (const [seen,week,expected] of questions) {
  const a = notes.filter(x=>x[0]<=seen);
  const b = a.filter(x=>x[2]<=week&&week<=x[3]);
  const answers = [a.at(-1)?.[4], b.at(-1)?.[4],
    b.filter(x=>x[1]==="leader").at(-1)?.[4]];
  answers.forEach((v,i)=>scores[i]+=Number(v===expected));
}
console.log(scores);
```

列的时间、身份和意图由合成实验预先提供。没有验证真实语言提取、跨会话召回率、日历集成、成本或确认指代反例。下一步应隐藏结构化标签，从原始虚构通知抽取规则，分别评测召回、生效期、确认关系与适时拒答。

[阿里云手册实践章节](https://aliyun.github.io/ai-agent-handbook/en/cases/chapter-25/agent-memory.html) 描述小索引、分层笔记及回查转录的作者经验（本轮直接打开失败，搜索索引可读）。[LongMemEval 论文](https://arxiv.org/abs/2410.10813) 将时间推理、知识更新与拒答列为不同能力；[作者代码库](https://github.com/xiaowu0162/LongMemEval) 可用于后续验证，本文未复跑其 benchmark。上述合唱团案例与实验是独立构造的解释性研究，不是厂商测试。原历史讨论精确锚点缺失，旧概念卡保留于后。

---

## 历史公开档案（保留原判断）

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
