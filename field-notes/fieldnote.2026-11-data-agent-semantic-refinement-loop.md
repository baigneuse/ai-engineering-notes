---
id: "fieldnote:2026-11-data-agent-semantic-refinement-loop"
title: "Data Agent：从线上 Trace 到业务语义层的闭环修正"
type: fieldnote
category: "Data Agent / Semantic Layer"
status: "selected-public-mirror"
last_reviewed: 2026-11-13
published_mirror: 2026-12-07
evidence_status: "Source-reviewed; proposed experiments not independently executed"
source_urls:
  - "https://docs.snowflake.com/en/developer-guide/cortex-ai-cookbook/refinement-loop-from-agent-logs"
  - "https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst-evaluations"
  - "https://docs.databricks.com/gcp/en/genie-agents/monitor"
related_ids:
  - "concept:agent-evaluation"
  - "concept:agent-observability-trace"
  - "concept:rag"
---

# Data Agent：从线上 Trace 到业务语义层的闭环修正

> 公开精选研究笔记。保留可迁移方法与证据边界；不包含私人知识库链接。该公开版是研究摘要/整理，不代表对原始文档涉及的产品或实验进行了独立复现。

> 
**Evidence status / 证据边界：**2026-11-13 复核 Snowflake 第一方工程 Cookbook（页面 Last verified 2026-10-04）和 Databricks 官方 2026-11-05 更新文档。下述厂商功能/示例有公开可执行说明，但本次没有真实租户运行、数据集回放或成本实测；把产品机制与可迁移设计原则分开。


## 问题：为什么 NL2SQL demo 过关，上线依旧会持续答错？

业务同义词与事实模型不一致：用户说“急件/升级/有效客户”，数据存成 `P1`、`OPEN`、`PENDING_CUSTOMER` 或带有多套粒度的事实表。只增加 prompt 或更多 SQL 样例，无法持续发现哪些真实问法被遗漏。评测数据集又容易和在线 few-shot 的例子相互泄漏。

## 可操作的端到端闭环

```txt
Online Data Agent / NL2SQL
  → trace(question, SQL, result, answer, tool path, time)
  → triage: NO_DATA | NO_TOOL | GUESSED | EXPLORED | VERIFIED | ANSWERED
  → sampling: suspicious turns + random ANSWERED (catch confident errors)
  → SME review: business answer, entity, metric, population, time semantics
  → semantic-layer change: dimension / metric / filter / alias / instructions
  → verified query / benchmark set (separated from online guidance)
  → before-after regression + access/cost/latency checks
  → release + versioned change log → production monitoring
```

Snowflake 官方 [refinement-loop-from-agent-logs](https://docs.snowflake.com/en/developer-guide/cortex-ai-cookbook/refinement-loop-from-agent-logs) 设计了五个虚构工单问题的闭环：从 Agent Trace 的猜测/探索/缺数回复分类，到业务专家给出“urgent = P1”等定义，再把规则改到 semantic view 而非单一对话 prompt，最后重测。该 Cookbook 明确：分类是启发式，`ANSWERED` 中也会有自信但错误的回答，因此必须抽样人工复核。它还明确区分 Agent Trace 与仅有使用/成本汇总的 usage history。

Databricks [Genie 监控与评测文档](https://docs.databricks.com/gcp/en/genie-agents/monitor) 公开说明：用户反馈不会自动改变 Agent，编辑者需复核、修正 SQL，再决定是否保存为 instruction 或 benchmark。官方建议同一个问题用不同自然语言表述测试（典型 2–4 种问法），以检查业务语义覆盖，而不是只测一种句式。

## 为什么有效？关键是改共享的语义层

- **共享口径**：business term → deterministic semantic model，将确证知识写在 metric、filter、dimension、alias 或 verified logic 中；不同客户端共享，而不是每个前端 prompt 各自漂移。
- **人的判断与机器执行分开**：SME 确认“什么业务定义才对”；工程师负责字段、SQL 和 ACL 的实现，避免非技术业务同事直接批准不可读 SQL。
- **Evaluation ≠ instruction**：Snowflake [Cortex Analyst evaluations](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst-evaluations) 会把用于测试的 verified queries 临时从在线 semantic view 移出，防止 exact-match 泄漏；这是设计原则，不能无条件假设其他平台也如此。
- **按错因分流**：业务概念缺失用 semantic-layer 改进；重复/混合 grain、join fan-out 必须先修关系模型；权限问题不能靠补训练样例解决。

## Quality / cost / approval gates（试验设计，并非已完成）

1. 先建立 30–50 个跨部门业务真实问法（脱敏）：列出业务 owner、目标指标、期望 SQL/结果、事实表粒度、时间边界、权限组；同一意图留 2–4 个 paraphrases。
2. 显式切分 `online verified examples` 与 `holdout regression`，避免把评测答案又塞进上下文。
3. 每条复核记录存 `question_id, semantic_view_version, query_sql_hash, expected_result_hash, reviewer, reviewed_at, error_type`；自然语言、执行 SQL、结果集应按敏感度限制访问。
4. 修改前后同一批问题：比较 exact result correctness、metric semantics、permission-leak rate、abstention precision、latency、warehouse credits、per-successful-answer cost；重复执行估算非确定性。
5. 新增定义必须经业务 owner 审批，未经验证的自动建议只能进候选区；错漏较多时回退旧 semantic-view 版本。
6. 监控质量门：高危口径/ACL 错误零容忍；新增正确答案不能换来已有重要案例回归。

## 重要失效模式

- `NO_TOOL` 不代表一定错误，`ANSWERED` 也不代表正确；所有分桶仅用于排序复核。
- 数据库混合粒度/多对多 join 会使“SQL 运行成功”却汇总出错；此时先修 schema/grain。
- 变化的相对日期（“上季度”“去年”）让 ground truth 漂移；回归应使用固定日期范围。
- trace 可能记录用户问题、SQL 与敏感业务值；Snowflake 示例读取未脱敏可观测性事件需要高级权限；不得给普通分析用户广泛访问。
- 一次 Golden set 对单轮能力有意义，却无法证明多轮澄清、组织权限和真实业务采纳效果。
- 纯查询成功率会奖励“瞎猜”，因此需测拒答准确率以及用户确认后的纠错成本。

## 工具专属 vs 可迁移

- **Snowflake 专属：** `GET_AI_OBSERVABILITY_EVENTS`、Cortex semantic views、verified queries、`READ UNREDACTED AI OBSERVABILITY EVENTS TABLE` 等权限。
- **Databricks 专属：** Genie Monitor / Fix it / Add as benchmark 与其 UI 工作流。
- **可迁移：** live traces → failure triage → SME semantics → semantic-layer versioning → holdout eval → regression gate → release；同时治理数据粒度、权限、时间有效性与证据充分性。

## 实用价值

- **Learn now：** 业务定义、mixed grain / fan trap、verified query 与 holdout 隔离；它们比换模型更能决定 Data Agent 的真实可靠性。
- **Try now：** 用一套自建的 `Customer/Order/Campaign` mock 数据建立 30 条真实问法、10 条 holdout、2 种部门术语；先用普通 SQL + 人工审核跑通，无须采购 Snowflake 或 Genie。
- **Portfolio asset：** `Business Semantic Layer & Data Agent Regression Lab`：口径版本、问题-预期 SQL 对照、错误分类、修正前后 Eval Dashboard。清楚标记为个人验证，不称客户交付。
- **Career relevance：** Data Product / AI活用企画 / 数据资产治理与 Enterprise AI Solution；把“正确的判断前提是谁负责定义和维持”转化为可展示的工程证据。
- **Skip：** 尚无访问权限、业务 owner 或测试数据时，暂不搭建完整商业 Agent control plane。

## 原始来源、时间与关系

- [Snowflake — Refine a semantic view from agent logs](https://docs.snowflake.com/en/developer-guide/cortex-ai-cookbook/refinement-loop-from-agent-logs)（官方 Cookbook，last verified 2026-10-04）
- [Snowflake — Cortex Analyst evaluations](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst-evaluations)（官方持续更新文档，2026-11-13 访问）
- [Databricks — Test and monitor a Genie Agent](https://docs.databricks.com/gcp/en/genie-agents/monitor)（官方文档，last updated 2026-11-05）
- **Portable ID:** `fieldnote:2026-11-data-agent-semantic-refinement-loop`
- **Related Concept IDs:** `concept:agent-evaluation`; `concept:agent-observability-trace`; `concept:rag`（交叉主题参考；Data Agent 语义治理闭环不等于传统 RAG）
- **Last reviewed:** 2026-11-13
