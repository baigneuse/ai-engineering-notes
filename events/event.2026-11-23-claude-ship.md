---
id: "event:2026-11-23-claude-ship"
title: "Claude Ship：PR Steward 与 policy-based approval"
type: event
category: ["Agent / Harness / Runtime","Safety / Governance","Enterprise AI"]
status: "Confirmed"
event_date: 2026-11-23
last_reviewed: 2026-11-30
source_urls:
  - "https://claude.com/resources/articles/introducing-claude-ship"
related_ids:
  - "concept:agent-harness"
  - "concept:agent-governance"
  - "concept:agent-evaluation"
evidence_strength: "B — Strong but incomplete"
evidence_type: "Source claim"
source_type: "Official"
---

# Claude Ship：PR Steward 与 policy-based approval

> 事件日期：2026-11-23。请分别看待正式发布、原始来源主张及尚未独立验证的效果数字。

## 已核实事件 vs 来源主张

11/23 发布；Code Review 已 GA，PR Steward 与 Approvals beta，Team/Enterprise GitHub repositories。Review 交叉检查问题，Steward 修复 CI/冲突/反馈但不负责 approve/merge；Approvals 从默认分支 policy 判断常规变更是否允许自动批准，保留 branch protection。厂商报告 6–9 月 merged PR 翻倍且 revert 比例降逾40%，是内部整体流程观察，不是新 beta 的独立因果效果。Token 计费，按 repo 支持 budget，observe mode 也可能触发收费 review。

## 新增知识与可复用实验

新的是把生成之后的等待、返工、审批作为 Agent 产品对象；CI/审批本身并非新发明。先只观察审批，比较人工批准结果和误批准；低风险文档改动与涉及 auth、迁移、账单的改动分层，保持独立测试与人工 gate。限制重试、token 和改动范围，禁止 Agent 修改自己的审批策略。指标：lead time、人工 review 分钟、逃逸缺陷、revert、每个 accepted PR 成本；避免单用 PR 数量。相关概念见 Portable IDs。Learn now / Career relevance；个人仓库用既有 CI + 人工批准即可验证，不必订 Team。

## Source

[https://claude.com/resources/articles/introducing-claude-ship](https://claude.com/resources/articles/introducing-claude-ship)
