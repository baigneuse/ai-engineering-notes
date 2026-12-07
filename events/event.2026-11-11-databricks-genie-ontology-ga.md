---
id: "event:2026-11-11-databricks-genie-ontology-ga"
title: "Databricks Genie Ontology reaches GA with authority-ranked enterprise context"
type: event
category: ["Enterprise AI","Context / Memory / RAG"]
status: "Confirmed"
event_date: 2026-11-11
last_reviewed: 2026-11-14
source_urls:
  - "https://www.databricks.com/blog/announcing-ga-genie-ontology"
  - "https://www.databricks.com/blog/new-genie-autonomous-ai-complex-enterprise-work"
  - "https://www.databricks.com/blog/enterprise-context-action-genie-agents-now-analyze-more-data-sources-transform-your-work"
related_ids:
  - "concept:context-engineering"
  - "concept:agent-governance"
  - "concept:agent-evaluation"
  - "fieldnote:2026-11-production-data-agent-evidence-map"
  - "fieldnote:2026-11-agent-side-effect-aware-eval"
evidence_strength: "A — Primary / formal"
evidence_type: "Verified fact"
source_type: "Official"
---

# Databricks Genie Ontology reaches GA with authority-ranked enterprise context

> 事件日期：2026-11-11。厂商主张/作者实验不可直接外推为独立生产结果。

## Event / 事件

2026-11-11：Databricks 官方宣布 **Genie Ontology 正式 GA**，将从企业已有 SQL / dashboard / notebook / BI 语义模型中学习的业务上下文，与人工认证的统一指标和概念定义组合，供 Genie 与连接的外部 Agent 使用。这里的事件是该套功能的 GA 公告，不等于所有配套模块同时 GA，也不等于“企业本体自动可靠生成”已有独立普适证明。

[Primary source: Announcing GA of Genie Ontology, 2026-11-11](https://www.databricks.com/blog/announcing-ga-genie-ontology)

## What shipped / 已可从官方发布确认的状态

| Capability | 官方发布状态（2026-11-11） | 职责 |
| --- | --- | --- |
| Genie Ontology / Ontology Snippets | GA | 从既有工作资产提炼携带 source/permission 的知识片段 |
| Genie Search | GA | 索引企业应用文档，结合实时 MCP/SQL 访问，返回有出处的内容 |
| Unity Catalog Domains & Pages | GA | 由业务 owner 维护权威术语、指标和业务上下文 |
| Organizational directories (Workday) | GA | 结合人员、团队和协作关系调节上下文权重 |
| External knowledge sources (Power BI) | Beta | 读取已有 BI 语义逻辑并生成 snippets |
| Tableau / Sigma external semantics | Not yet available | 官方写“coming soon”，不能记成已支持 |
| Ontology Manager | Coming soon in Beta | 计划中的本体管理可视化界面，不是本次 GA |

**机制与架构：**Learned context（agent extracts snippets）和 certified modeled knowledge（domain / Page / Metric View）分级共存，OntoRank 结合权威性、认证、作者/领域关联、受欢迎程度和时效进行检索排序，访问结果继承来源 ACL。通过 Genie MCP 可以将相同业务上下文供外部 agent 使用。此处是厂商声明的产品设计，不是外部独立安全测试。

## Evidence boundaries / 关于“91% 通过率”

Databricks 与 Turing 构建了一个模拟英国能源企业 Databricks 工作区的对照 benchmark，报告 Genie + Ontology 在每任务重复测试中 **91% pass**、约 100 秒和 432K token；匿名 frontier baseline A/B 分别为 45% / 58% pass。这个对比包含 Genie 已积累的业务上下文，强调了复用业务定义的价值。

**不能外推：**任务来自特定配置和 rubric、匿名 baseline、存在产品提供方参与、缺独立复现；不能据此推断生产企业的一般成功率、各模型综合能力差距或真实总费用差距。

[Benchmark details in original announcement](https://www.databricks.com/blog/announcing-ga-genie-ontology)

## Why durable / 方法论价值

- 把“所有 agent 各自携带背景 prompt”转成 **shared governed business meaning**，是 Context Engineering / Enterprise Data Product 中值得跟踪的架构方向。
- Learn / Certify / Rank 三段要区分：系统可以自动抽取候选关系，但收入指标、客户状态、权限例外必须由明确的业务负责人批准后晋升为 authoritative concept。
- 对既有 BI 的复用有边界：Power BI 外部语义 Beta；**截至公告日，Tableau/Sigma 不是此功能的已交付支持**。
- 还需核查自动抽取的错误率、跨部门冲突、人员画像和权限同步滞后、审计日志、回滚机制、跨工具数据出域及实际费用。

## Practical value

**Learn now：**Ontology Snippets、Domains/Pages、Metric Views 和 OntoRank 的权责分工；**Try now：**用两个同名不同义的指标做 learned vs certified context 排序试验；**Portfolio asset：**有 source/owner/valid-time/approval 的 mini semantic registry；**Career relevance：**AI×BI / 数据产品、企业业务判断与治理机制；**Skip：**无需为了追逐产品名称立即迁移现有分析栈。

## Related

- Field Note — Production Data Agent 证据地图：Ingestion→Governance→Metric Views→Genie 的采用边界
- Field Note — Agent 任务成功≠授权合规：SABench 的 Side-effect Oracle 与 Regression Gate
- [New Genie announcement / 2026-11-11](https://www.databricks.com/blog/new-genie-autonomous-ai-complex-enterprise-work)
- [Genie Agents connectors and unstructured data / 2026-11-11](https://www.databricks.com/blog/enterprise-context-action-genie-agents-now-analyze-more-data-sources-transform-your-work)

Related Concept IDs: `concept:context-engineering; concept:agent-governance; concept:agent-evaluation`
Related Field Note IDs: `fieldnote:2026-11-production-data-agent-evidence-map; fieldnote:2026-11-agent-side-effect-aware-eval`
Portable ID: `event:2026-11-11-databricks-genie-ontology-ga`
