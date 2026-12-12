---
id: "fieldnote:2026-11-production-data-agent-evidence-map"
title: "Field Note — Production Data Agent 证据地图：Ingestion→Governance→Metric Views→Genie 的采用边界"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-12
source_urls:
  - "https://www.databricks.com/blog/how-zalando-built-unified-data-foundation-ai-and-analytics-databricks"
  - "https://www.databricks.com/customers/coty/genie"
  - "https://www.databricks.com/customers/workday/genie"
  - "https://docs.databricks.com/aws/en/genie-agents/external-tools"
  - "https://docs.databricks.com/aws/en/ldp/de-agent"
  - "https://docs.databricks.com/gcp/en/ai-bi/release-notes/2026"
  - "https://docs.databricks.com/aws/en/ldp/expectations"
  - "https://docs.databricks.com/aws/en/ldp/expectation-patterns"
  - "https://docs.databricks.com/aws/en/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/"
  - "https://openlineage.io/docs/1.55.0/spec/facets/dataset-facets/data_quality_assertions/"
  - "https://openlineage.io/docs/next/spec/facets/run-facets/test_run/"
  - "https://docs.getdbt.com/docs/mesh/govern/model-contracts"
  - "https://docs.getdbt.com/docs/mesh/govern/model-versions"
  - "https://docs.getdbt.com/reference/node-selection/defer"
  - "https://docs.getdbt.com/docs/deploy/ci-jobs"
  - "https://docs.snowflake.com/en/user-guide/data-engineering/dbt-projects-on-snowflake-slim-ci-defer-to-prod"
  - "https://openlineage.io/docs/spec/facets/dataset-facets/data_quality_assertions/"
  - "https://www.sqlite.org/lang_transaction.html"
  - "https://docs.getdbt.com/docs/build/unit-tests"
  - "https://docs.getdbt.com/docs/build/incremental-models"
  - "https://docs.getdbt.com/docs/build/incremental-strategy"
  - "https://docs.databricks.com/gcp/en/ldp/developer/ldp-python-ref-apply-changes"
  - "https://kafka.apache.org/43/configuration/topic-configs/"
related_ids:
  - "concept:agent-evaluation"
  - "concept:context-engineering"
  - "concept:agent-governance"
  - "fieldnote:2026-11-data-agent-semantic-refinement-loop"
  - "event:2026-11-20-databricks-genie-agent-mcp-tools-ga"
  - "concept:agent-runtime"
evidence_status: "source-reviewed; scoped synthetic experiments; production validation outstanding"
---

# Field Note — Production Data Agent 证据地图：Ingestion→Governance→Metric Views→Genie 的采用边界

> 精选公开工程研究。原始来源、可迁移架构、测试设计和实际执行结果分别保留证据边界。

> 
**历史复核 / Evidence boundary · ****2026-11-14**

围绕待复核项“Data Agent 全生命周期实证”，查阅 Zalando 署名架构文章（2026-04-09）、Coty 第一方客户案例及 Workday 真实部门案例。可以确认“生产数据平台＋治理语义＋对话分析”的企业实施证据，但不能把它扩展为“Agent 已自主承担从原始采集到合规交付的整个生命周期”。产品商与客户共同传播的案例仍有选择偏差，缺独立审计或通用 ROI 验证。


## 1. Problem / 究竟什么叫 Data Agent 已经落地？

容易把三种不同成熟度混成一个词：

1. Data platform：抽取、整合、质量、权限、血缘和指标定义形成可用数据产品（常由数据工程团队而不是 Agent 完成）。
2. Conversational analytics：Agent / Genie 基于经过整理的表和 Metric Views 回答业务问题。
3. Autonomous data engineering / operations：Agent 在授权范围内主动修改 pipeline、模型、治理规则，闭环监控并验证变更。

“第 1 层＋第 2 层生产部署”并不证明第 3 层已被系统性验证。要分别核实资产 ownership、上线状态、独立效果与异常处理。

## 2. Three real-world evidence anchors

### Zalando / 2026-04-09 作者署名技术说明

Zalando 团队介绍 Unity Catalog 分散领域治理、Metric Views (“metrics as code”) 统一指标定义、Genie 读取该语义层，解决不同 dashboards 对 Net Revenue 定义不一致的矛盾。其架构将 transactional data 与 analytical data 分开，业务域团队提供数据产品，中央治理保证可发现、可复用、可授权。可证明特定企业的治理与数据产品方法；不证明 Genie 自主建立了每项指标或负责全部数据入湖。

[原文](https://www.databricks.com/blog/how-zalando-built-unified-data-foundation-ai-and-analytics-databricks)

### Coty / 客户案例（网页截至 2026-11-14 可查）

Coty 的 SAP、市场数据和多云来源进入 Coty Data Cloud，并通过 Unity Catalog 治理领域数据产品。五个 Genie Spaces 已在生产环境覆盖 Finance、Production Planning、Product Intelligence、Marketing Mix Modeling、Customer Service。客户称高管可以直接以自然语言查询过去需要提交给部门分析师的临时问题。是“业务数据资产 → 领域定义 → 自助消费”的明确生产部署证据；尚无可信的跨全公司最终准确率、边际成本、真实查询失败率。不同 Space 对应不同业务语义，也不能等同“一个通用 Agent 自动解决所有部门问题”。

[案例](https://www.databricks.com/customers/coty/genie)

### Workday / SRE 运行指标案例（网页截至 2026-11-14 可查）

Workday SRE 团队向 Databricks 管理表整合约 99 connectors 的数据，使用 YAML Metric Views 定义可版本化的 MTTR 等 KPI，同一组指标支撑 AI/BI Dashboards 与 Genie Agent，六个 Metric Views 覆盖事件/变更/性能等问答；团队报告查询性能改善。该案例证明 Data Agent 能读共享的生产运维指标，但其自动化“发现异常→提出修正→获批→修改 pipeline→验证并回滚”的完整链路仍需单独证明。

[案例](https://www.databricks.com/customers/workday/genie)

## 3. Reusable architecture / 从真实组织资产出发

```txt
Source systems (SAP / Salesforce / ops logs / SaaS)
  -> ingest CDC / connectors (ownership + schema contract)
  -> raw/curated datasets (quality, freshness, lineage)
  -> Unity Catalog / policies / domain owners
  -> versioned Metric Views / semantic models (certified meaning)
  -> Genie / conversational BI / Data Agent (READ + evidence)
  -> query/result audit + user correction + monitoring
  -> SME review -> semantic/pipeline changes via CI & approval
  -> production verification / cost attribution / rollback
```

重要的是两种 owner 分开：数据来源与合法用途由 data owner / governance 保证，指标定义和业务正确性由 domain SME 决策，Agent 只在实际授权范围内生成或执行操作。模型抽到的业务名词和 metric view 不应自动晋升“组织唯一真相”。

## 4. Coverage matrix / 当前已确认与仍缺的证据

| 子层 | 公开证据 | 尚缺的关键证明 |
| --- | --- | --- |
| Source ingest & transform | Coty、Workday、Zalando 提及数据同步和统一基础 | Agent 自主处理 schema drift / CDC backlog 的生产变更审计 |
| Ownership & ACL | Unity Catalog 与领域数据产品配置 | 跨身份代理、行列级权限的真实红队结果 |
| Semantic definitions | Metric Views / domain measures 已用于实际业务 | 跨业务定义冲突时的仲裁 owner 和变更审计 |
| Query / business adoption | Coty 5 个生产 Genie Spaces，Workday SRE Genie | 真实失败率、样本分布、人工修正率 |
| Deployment / runtime | 企业案例提及生产运行 | 自动变更审批/灰度/回滚全过程 |
| Quality / ROI | 供应商与客户公布部分效率改善 | 独立对照、全生命周期成本和未报告失败样本 |

## 5. Practical protocol / 可做而不是只读案例

用一套小型多来源销售/客户 mock schema 建立两个业务定义冲突的指标（例如 Revenue 是否扣退货；Active Customer 按合同还是订单时间）。按 source contract → quality tests → governed semantic model → Data Agent reads → trace review → SME-approved semantic change → holdout regression 组织 demo。对照“原始表直接 NL2SQL”和“经过认证指标视图”；记录 join fan-out、指标差异、SQL 返回正确率、权限泄漏率、弃答率、延迟、每次正确回答成本。

**Gate：**所有写回先在 mock sandbox；来源许可证、ACL 和匿名化数据先校验；业务定义版本化且由 owner 审核；failure/late data 要在回答中可见；预算达到硬阈值必须由确定性服务侧阻断；线上灰度回归后才能发布。不能让模型自评“数据已治理”。

## 6. Failure modes and what transfers

- Metric drift / alias collision / duplicated business facts：同一名称在不同部门可能定义不同，靠 embedding 相似度无法仲裁。
- Sync lag、schema drift、历史回填：即便回答 SQL 正确，数据还是可能过时。
- SQL join fan-out、不同粒度混算、RLS/tenant boundary：需数据模型和 runtime 双重控制。
- 演示案例选择偏差：能做 NL query ≠ 大规模自治数据工程；厂商 ROI 不替代企业可复用 benchmark。
- 可迁移的是 contract、provenance、versioned semantics、authorization、trace 和 eval；Lakeflow/Genie/Unity Catalog 的 API/产品术语只是一个实现实例。

## 7. Practical value

- **Learn now：**治理数据资产与对话式 Data Agent 在责任边界上的差异。
- **Try now：**20–30 个业务问法＋两套冲突指标的本地 baseline eval，不需购买特定云产品。
- **Portfolio asset：**“Data Product → Semantic Layer → Agent → Evaluation” 可独立复现的小型案例，包含真实治理判断而不只界面。
- **Career relevance：**AI×BI、数据产品、事业企划岗位要看部门是否控制指标定义、数据授权和商业化入口，避免成为仅负责下游 Dashboard 的执行层。
- **Skip：**在没有具体业务问题时，不必为展示“全生命周期自主化”先搭大型平台。

## Sources

- [Zalando engineering write-up, 2026-04-09](https://www.databricks.com/blog/how-zalando-built-unified-data-foundation-ai-and-analytics-databricks)
- [Coty customer story](https://www.databricks.com/customers/coty/genie)
- [Workday customer story](https://www.databricks.com/customers/workday/genie)
- Field Note — Data Agent：Trace→SME→Semantic View→Regression 的业务语义修正闭环

Related Concept IDs: `concept:agent-evaluation; concept:context-engineering; concept:agent-governance`
Related Field Note IDs: `fieldnote:2026-11-data-agent-semantic-refinement-loop`
Portable ID: `fieldnote:2026-11-production-data-agent-evidence-map`

## 2026-11-17 补充：Genie Agent MCP Connector（跨应用只读/写入边界）

Databricks 官方 2026-11-09 更新的 [Genie Agent MCP Connectors](https://docs.databricks.com/aws/en/genie-agents/external-tools) 文档显示：Genie 的 **Beta** Agent mode 可连接 Google Drive、Gmail、Calendar、Slack、GitHub 等外部工具；每位最终用户分别登录外部系统，调用在用户的权限下运行；Unity Catalog / Unity Gateway 再控制 MCP 服务与可用工具。只读工具自动运行，写操作暂停要求用户选择 Allow once / Always allow in this chat / Reject。产品说明并非企业客户生产实证。

**证据边界：**跨应用读写与用户审批能力已有官方公开产品文档，但仍为 Beta；没有公开充分证据证明 Genie Agent 完整自治执行 ingest→治理变更→审批→回归→运维并产生经审计净收益。仍需测试用户身份映射、OAuth scope、批准范围、撤权、重试幂等、失败后读回与 rollback。

**Try now：**30 个 mock MCP fixture 对照只读、写前审批/拒绝、失效授权、跨租户、重复重试与超时；记录 authorized completion、副作用、actor、latency 和 cost。**Learn now：**两层权限与授权语义；**Portfolio asset：**Governed Data Agent Actions Test；**Career relevance：**AI 数据产品与企业 Agent 的落地评估；**Skip：**无需购买 Beta 平台营造全生命周期故事。

Related Concept IDs: `concept:agent-governance; concept:agent-evaluation`. Source: [Databricks docs, updated 2026-11-09](https://docs.databricks.com/aws/en/genie-agents/external-tools).

## 2026-11-18 补充复核：Genie Code 的 pipeline 生成、执行与人工确认

Databricks [官方文档（Last updated 2026-11-12）](https://docs.databricks.com/aws/en/ldp/de-agent) 把 AI 数据工程的证据推进了一层：Genie Code 在 Lakeflow Pipelines Editor 中可以检索数据、制订开发计划、新建或编辑 SQL/Python pipeline 文件、运行更新、读取结果并迭代修复。官方明确说复杂步骤先征求用户批准，代码运行/修改 pipeline 前需 Allow/Decline，权限由最终用户的 Unity Catalog 权限约束；官方还提醒审查生成代码和使用可信数据。2026-11-12 文档还描述 dbt / Informatica 项目迁移的 Beta，转为中间表示 IR、验证并修复，但要求人类检查目标结果。

**Evidence boundary：**这证明厂商已经发布有能力参与 pipeline 开发与执行的产品工作流，比单纯 NL2SQL 走得更远；**不等于**证明真实企业生产环境已允许 Agent 独立长期运行、完成无人干预的治理/上线/监测/回滚全生命周期。权限继承也是产品机制声明，不能代替授权滥用与副作用的实测。

**Engineering adoption test：**在模拟 bronze→silver 两层 ETL 中建立三类用例：新增数据集、错误 schema 演化、迁移后 SQL 语义不一致。分别记录 agent 计划、代码 diff、审批次数、运行错误与修复次数、dirty-data holdout 的正确率、重复执行的幂等性、推理/计算总成本及回退证据。严格禁止在客户真实环境未经明确批准时自动写回。

**Personal value：**Learn now — Human-approved Agentic Data Engineering；Try now — mock pipeline agent with diff + tests + approval；Portfolio asset — ETL Change Governance & Regression Lab；Career relevance — High for AI×Data Product / BizOps；Skip — 不为证明“全自治”而购买平台或编造生产部署。

Source: [Databricks: Use Genie Code for pipeline development](https://docs.databricks.com/aws/en/ldp/de-agent) (updated 2026-11-12).

## 2026-11-23 Revalidation — Genie Agent MCP tools GA (event 2026-11-20)

Databricks Genie Agents MCP tools reach GA with governed external connectors：官方 [Release Notes](https://docs.databricks.com/gcp/en/ai-bi/release-notes/2026) 将 **Genie Agents 的 MCP tools** 标为 2026-11-20 GA，区别于上方 11-17 的 Beta 状态记录。现在包括作者附加 Unity Gateway 注册的外部 MCP services、内置连接器及 Agent mode API 工具调用。官方 [Connector 文档](https://docs.databricks.com/aws/en/genie-agents/external-tools) 最新显示：MCP 只在 Agent mode 可用，最多 10 个连接，service principals 不可使用；用户仍受 Databricks / 外部系统授权及地域、认证前提限制。共享凭据与 per-user OAuth 必须区别测试。GA 事实不等于 Connector 端到端成功率、写入审批有效性或大规模生产 ROI 已获独立验证。

**Architecture / Why:** `curated data + metric view → Genie Agent → Unity Catalog/Unity Gateway → per-user or shared credential MCP → effect receipt / policy / audit → human review and reconciliation`。需要区分模型任务成功、正确业务定义、用户授权与真实外部副作用；不要假设所有 Beta 附属功能也一起 GA。

**Quality / cost / approval gates:** 24 个 mock fixture 的读/写/拒绝/跨租户/OAuth 失效/审批 payload 变化/双提交/超时重试，用确定性 auth oracle + target state diff 判定，记录每次成功操作的总成本和人工复核。真实写操作一律要求适用的确定性策略与人审，未知结果先 reconcile。该测试属于未执行的工程设计，不是商业平台实测。

**Failure modes:** 共享 token 错配、服务端撤权传播延迟、10 连接上限、Agent/Chat mode 混淆、区域不支持、工具成功但业务状态未落地、超时导致二次写入、日志不完整；业务原始数据质量和治理仍需独立处理。

**Personal value:** Learn now — GA scope 与权限语义；Try now — mock MCP authorization / side-effect matrix；Portfolio asset — governed Data Agent demo；Career relevance — AI×BI / Data Product / Enterprise AI 业务判断；Skip — 为追赶 GA 而购买平台、宣称全自主数据工程。保持“Data Agent 全生命周期实证”队列项待核。

Portable relations: Related Event IDs = `event:2026-11-20-databricks-genie-agent-mcp-tools-ga`; Related Concept IDs = `concept:agent-governance; concept:agent-evaluation; concept:agent-runtime`. Reviewed 2026-11-23.

## 2026-11-25 Historical backfill — Data quality contract → quarantine → release gate → lineage evidence

**Problem:** An Agent can generate valid ETL code and answer a question correctly against a table that is stale, partially updated, or missing quarantined rows. A green pipeline run is not proof of a certified dataset. This complements the semantic refinement and MCP authorization sections; the upstream data contract and cross-flow release control are distinct acceptance boundaries.

**Primary evidence:** [Lakeflow expectations](https://docs.databricks.com/aws/en/ldp/expectations) documents record-level checks and different consequences for violations. [Advanced patterns, updated 2026-11-13](https://docs.databricks.com/aws/en/ldp/expectation-patterns) recommends reusable rules, quarantine and explicit orchestration between pipelines. [Anomaly detection, updated 2026-08-18](https://docs.databricks.com/aws/en/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/) describes schema-level freshness/completeness monitoring in Public Preview; adaptive scan cadence means detection is not necessarily immediate. [OpenLineage 1.55.0 dataset assertions](https://openlineage.io/docs/1.55.0/spec/facets/dataset-facets/data_quality_assertions/) provides dataset-attached test metadata; [Test Run Facet (Next documentation)](https://openlineage.io/docs/next/spec/facets/run-facets/test_run/) describes run-level tests. The latter is a development documentation reference, not a claim of universal released integration support.

**Workflow / why it works (proposed transferable architecture):**

```txt
source snapshot + schema contract + versioned rule registry
  -> staging / deterministic SQL checks
  -> clean rows + quarantine + reconciliation
  -> dataset assertions and run evidence
  -> candidate semantic dataset (not yet certified)
  -> cross-flow release gate + owner-approved change diff
  -> atomic published-version pointer (or equivalent)
  -> Data Agent reads certified version + freshness metadata
  -> alert / abstain / propose repair -> isolated replay -> approval
```

Keep rule identity and business ownership independent of pipeline code. Separate the result of a check from its enforcement policy. A failed advisory check can coexist with a successful job. In triggered Lakeflow pipelines one failed flow need not stop independent flows; a failed record check is not a global release transaction. Explicit downstream dependency checks and a versioned publication boundary prevent partial data from being treated as certified. The LLM may propose a repair, but deterministic checks, approved rule changes and verified data reconciliation decide promotion.

### Local lab — 18 fixtures, design only

Use synthetic customer/order/refund data in SQLite or PostgreSQL and two independently updated tables. Seed valid baseline; inject null required key, duplicate order, orphan customer, schema rename, unexpected type, stale load, partial load, wrong timezone, late refund, mixed currencies, row fan-out, excessive quarantine, advisory failure, failed independent flow, rule-version drift, approval expiry, missing lineage event, and replay after failure. Compare a naive green-job baseline against explicit versioned release gates. Use expected totals, key sets and source snapshot IDs as deterministic oracles.

- Quality: check uniqueness, reference integrity, expected freshness, currency-aware amount reconciliation, accepted + quarantined = deduplicated input with explicit exceptions. Test that no incomplete or inconsistent candidate version is promoted and that advisory failures remain visible.
- Approval: source owner approves schema exceptions; business owner approves meaning/threshold changes; no agent self-approval or silent disabling of constraints. Record reviewer, rule version, diff hash, expiry and candidate dataset version.
- Cost: record scan bytes/compute time, replay attempts, LLM calls and manual review minutes; cap automatic retries and alert on unexpected full scans. Start with inexpensive deterministic tests, escalate to model only for ambiguous repair.
- Evidence: record run_id, dataset namespace/name/version, source watermark, rule_id/version, observed/expected, outcome, severity and actual promotion decision; emit failure evidence separately if native fail-mode metrics are unavailable. Missing evidence is not a pass. Restrict access to quarantined values and avoid raw personal data in logs.

### Failure modes and portability

Dropped rows can conceal revenue loss; quarantine without retention/access controls can leak data; an adaptive anomaly detector can miss business-specific rules; parallel flows can publish inconsistent snapshots; changes in thresholds can falsely improve pass rates; telemetry can arrive late. A lineage facet records evidence and does not itself enforce authorization or quality. Lakeflow decorators, Unity Catalog monitoring and OpenLineage facet fields are implementation-specific; versioned contracts, status-versus-severity separation, quarantine reconciliation, explicit orchestration, evidence completeness and release gates transfer to dbt, Airflow, plain SQL or custom pipelines.

**Practical value:** Learn now — data quality is a separate condition of trustworthy Data Agent decisions; Try now — local 18-fixture contract/lineage lab; Portfolio asset — Certified Data Product Release Gate with before/after reconciliation and visible failure evidence; Career relevance — data product, BI/AI business design and production AI; Skip — purchasing a monitoring platform before verifying the basic release contract.

**Evidence boundary:** documented mechanisms only; no local experiment or independent enterprise autonomous lifecycle deployment verified. Existing historical queue remains open. Related Concept IDs: `concept:agent-evaluation; concept:agent-governance; concept:agent-runtime`. Related Field Note ID: `fieldnote:2026-11-data-agent-semantic-refinement-loop`. Existing Portable ID preserved: `fieldnote:2026-11-production-data-agent-evidence-map`.

## 2026-11-27 Historical backfill — Data model contracts, semantic versioning and impact-aware CI

**Problem:** A data-engineering Agent can propose a syntactically valid change that silently alters a business KPI while keeping the same column names and types. Even a certified input dataset does not guarantee safe downstream semantic changes. This extends the 11-25 data release gate and 11-13 SME refinement loop rather than duplicating either.

**Primary sources:** [dbt model contracts (updated 2026-08-06)](https://docs.getdbt.com/docs/mesh/govern/model-contracts), [model versions](https://docs.getdbt.com/docs/mesh/govern/model-versions), [defer](https://docs.getdbt.com/reference/node-selection/defer), [CI and semantic validation](https://docs.getdbt.com/docs/deploy/ci-jobs), [Snowflake dbt Slim CI and deferral](https://docs.snowflake.com/en/user-guide/data-engineering/dbt-projects-on-snowflake-slim-ci-defer-to-prod). Evergreen docs reviewed 2026-11-27. These document product mechanisms, not evidence of autonomous production data engineering.

**Architecture / why:** Agent proposes SQL/YAML diff → compare candidate DAG against a pinned successful deployment manifest → select changed nodes plus downstream dependencies → build/test in isolated CI schema → contract checks + warehouse semantic validation → business-result regression on fixed datasets → domain owner approves exact diff, versions and migration plan → promote → verify downstream results, monitor and roll back. Slim CI limits unnecessary rebuilds; deferral lets unchanged upstream relations resolve to an existing environment. Treat the model as an API: retain old public model versions where consumer migration is needed; a business-definition change may require a version or explicit migration even if columns remain identical. Catalog declared external consumers (dashboards, exports, agents) separately when they are not visible in the DAG.

In dbt, a candidate workflow is `dbt build --select state:modified+ --defer --state <immutable baseline directory>`; the dbt platform documents `dbt sl validate --select state:modified+` for semantic nodes after building models in CI. Confirm feature availability for the installed version/adapter/account. Semantic validation issues warehouse explain queries; it is not a proof of correct business results. A contract protects structural interface shape, not all semantics; constraint enforcement varies by warehouse. Deferral is not an isolation guarantee and can mix CI and production relations. Keep production read-only, use approved masked snapshots or clones when necessary, pin logical comparison and applied-state artifacts (separate if appropriate), and prevent overwriting the baseline manifest. Versioned CI inputs and owner-approved business oracles are essential.

### Executed local counterexample (SQLite 3.46.1; 2026-11-27)

Synthetic orders (id, gross, refund): (1,100,0), (2,200,50), (3,300,100). Materialize two tables with identical schema `id INTEGER PRIMARY KEY, revenue INTEGER NOT NULL`. v1 inserts id and gross minus refund; candidate inserts id and gross. Run PRAGMA table_info on both, EXPLAIN QUERY PLAN SELECT SUM(revenue) FROM metric_candidate, then compare row count and SUM against the expected net-revenue value 450.

| Check | Observed |
| --- | --- |
| Declared schema equality | true |
| Candidate query plan generated | true |
| v1 row count / sum | 3 / 450 |
| candidate row count / sum | 3 / 600 |
| Business oracle (expected 450) | FAIL |

This is an executed three-row synthetic demonstration of the transferable distinction, not a dbt run, warehouse benchmark, LLM evaluation or customer deployment. The earlier draft using views had different SQLite-inferred column metadata; explicit materialized schema was used to isolate the semantic difference.

### Gates and extended lab (proposed, not run)

- Quality: independently approved expected results and fixed source watermark; compare row/key sets, per-group totals and tolerance rules, refund/timezone/currency semantics, historical baselines, downstream questions and ACL. Test a deliberately changed metric with unchanged schema; require old consumer versions to remain valid until migration.
- Approval: bind approval to diff hash, baseline/candidate manifest hashes, metric definition version, owner, affected consumer list and expiry. Any new change invalidates approval. Agent cannot merge its own proposal or use production credentials in CI.
- Cost: record selected vs total DAG nodes, warehouse scanned bytes/credits, CI runtime, retries and review minutes. Compare affected-only to full build with identical inputs; cap spend and retries. Run full regression periodically and on high-risk/unknown dependencies; don't infer savings from a smaller selection alone.
- Failure modes: stale or overwritten manifest, untracked external consumers, mixed environments/freshness, non-enforced constraints, changes in macros/vars or dynamic dependencies, narrow test data, disappearing old model version, approval after PR revision. Unknown dependencies or incomplete evidence block promotion. Explicitly compare changed-node selection with expected downstream closure; audit actual published version and retain rollback plan.
- Transferable: immutable comparison baseline, dependency impact, versioned business interface, independent oracle, owner-approved change, cost/permission gate and post-deployment reconciliation. Tool-specific: dbt selectors, manifest schema, defer resolution and Semantic Layer commands; use equivalent graph and test mechanisms in plain SQL, Airflow or other platforms.

**Practical value:** Learn now — schema compatibility versus semantic compatibility; Try now — reproduce the three-row counterexample, then add 8 synthetic fixtures for refund, timezone, nulls, grain, old consumer version, missing dependency, stale manifest and unauthorized merge; Portfolio asset — Semantic Change Impact & Regression Lab with CI report and business approval; Career relevance — AI×BI / data products / governed data-engineering agents; Skip — paying for enterprise CI solely to demonstrate the core principle.

**Evidence boundary:** official mechanisms checked and one local counterexample executed; full dbt/warehouse CI and independent autonomous lifecycle deployment remain unverified. Retain open historical queue item. Existing Portable ID: `fieldnote:2026-11-production-data-agent-evidence-map`; Related Concept IDs: `concept:agent-evaluation; concept:agent-governance`; Related Field Note ID: `fieldnote:2026-11-data-agent-semantic-refinement-loop`. Related note: Field Note — Data Agent：Trace→SME→Semantic View→Regression 的业务语义修正闭环.

## 2026-12-06 Executed follow-up — Cross-flow certified dataset release

**Problem / historical link:** the 2026-11-25 18-fixture proposal above was design-only. This run implements a nine-case subset/extension: separate order and refund flows may both return usable data while their combined snapshot is inconsistent. A green job or even a correct aggregate is insufficient evidence of a certified release.

**Source revalidation (2026-12-06):** [Lakeflow expectations](https://docs.databricks.com/aws/en/ldp/expectations) and [advanced patterns](https://docs.databricks.com/aws/en/ldp/expectation-patterns) (both updated 2026-11-13); [OpenLineage 1.55.0 data quality assertions](https://openlineage.io/docs/spec/facets/dataset-facets/data_quality_assertions/) explicitly separates test success and configured severity; [SQLite transactions](https://www.sqlite.org/lang_transaction.html). These are documented mechanisms, not independent evidence of full autonomous enterprise deployment.

**Architecture / why:** independently staged flows → explicit source manifest (generation, key sets/counts and monetary totals) → deterministic uniqueness, orphan and reconciliation checks → evidence completeness check → approval bound to candidate data digest → atomic published-version pointer + release record → Data Agent reads only the published generation. A warning can remain visible without blocking if policy allows it. A candidate with a plausible aggregate but wrong row identities or unapproved details is not certified.

### Executed experiment — Python standard library / SQLite 3.46.1

Synthetic baseline v1 orders (id, amount): (1,100),(2,200),(3,300); refunds (2,50),(3,100). Net 450. Candidate v2 adds order (4,200) and refund (4,50). Approved manifest expects 4 orders / gross 800, 3 refunds / total 200, net 600. Compute SHA-256 of JSON \[sorted(orders), sorted(refunds)\] with separators comma/colon. In a fresh in-memory SQLite DB per case store both generations in orders(v,id,amount), refunds(v,id,amount); pointer starts at 1, release_log initially empty. Simulate separate source-generation labels; all candidates are staged under v2. Compare naive sum(orders)-sum(refunds) with certified reader result.

| Case | Naive candidate net | Published version / net | Gate |
| --- | --- | --- | --- |
| Valid v2 | 600 | 2 / 600 | Pass |
| Orders v2, refunds v1 | 650 | 1 / 450 | Generation + reconciliation |
| Missing refund (4,50) | 650 | 1 / 450 | Reconciliation |
| Duplicate order (1,100) | 700 | 1 / 450 | Uniqueness |
| Refund customer/order ID 9 replaces 4 | 600 | 1 / 450 | Orphan |
| Missing evidence | 600 | 1 / 450 | Evidence unknown |
| Refund amounts 50,100 changed to 60,90 after approval | 600 | 1 / 450 | Digest mismatch |
| Advisory warning, valid data | 600 | 2 / 600 | Pass, warning retained |
| Inject rollback after pointer and log writes | 600 | 1 / 450 | Transaction rollback |

All 9 fixture assertions passed (published generation, net, release log count; warning case additionally checks persisted warning). In the test, the candidate is blocked if source generations differ, SQL count(\*)-count(distinct id) on v2 orders is positive, SQL NOT EXISTS identifies orphan refunds, counts/totals differ from manifest, evidence flag is false, or actual digest differs from approved digest. With no blocking reason: BEGIN IMMEDIATE; UPDATE pointer SET v=2; INSERT release_log(v,status,warning) VALUES(2,'published',warn); COMMIT (in rollback case, ROLLBACK instead). Reader filters both tables by pointer. Rejected/rolled-back cases leave published net 450 and no success record; valid/warning cases have one success record. Rejected-case reasons were printed, not stored durably in the lab. No model calls, no external writes.

**Gates / failure modes:** real production must bind approval to dataset IDs, generation, rule version, owner, expiry and destination as well as digest; enforce candidate immutability and validate inside the same transactional boundary or an equivalent CAS protocol. This lab validates before its write transaction on a single connection, so it does NOT test concurrent mutation/TOCTOU, multi-database atomicity, event reordering, signature authenticity, true lineage emission or approval identity. Source manifest must come from an independently controlled source, not the candidate itself (here fixed synthetic fixture); an incorrect manifest can certify incorrect data. Preserve failed decisions in a separate audit path; distinguish missing evidence from failure, warning policy from pass, and blocked publication from failed execution. Cost: use lightweight counts/keys and partition checks first, budget full digest scans and retries; record scan bytes, compute, human review and per-correct-release cost. No paid API in this lab; no measured cloud cost. Never expose raw quarantined values or write client production data without approval.

**Transferable vs tool-specific:** certified snapshot identity, reconciliation, independent manifest, approval binding, release-pointer atomicity and observable warning policy transfer to warehouses, ETL, BI refresh, RAG index generation and data products; SQLite locking/SQL, Lakeflow expectation decorators and OpenLineage facet format are implementation-specific. Full 18-fixture plan remains incomplete; actual Lakeflow, OpenLineage emission, distributed CDC and end-to-end enterprise autonomy remain untested.

**Practical value:** Learn now — multi-flow consistency and business acceptance; Try now — add independent manifests, quarantine retention, concurrent staging mutation and freshness to the local lab; Portfolio asset — Certified Data Product Release Gate with naive vs certified KPI comparison; Career relevance — data product, enterprise AI, BI/ETL governance and business decision assurance; Skip — buying a cloud platform just to demonstrate the acceptance principle.

Portable ID preserved: fieldnote:2026-11-production-data-agent-evidence-map. Related Concept IDs: concept:agent-evaluation; concept:agent-governance; concept:agent-runtime. Related Field Note ID: fieldnote:2026-11-data-agent-semantic-refinement-loop. No new Notion relations or objects.

## 2026-12-09 Historical revalidation — Incremental materialization vs end-state correctness

**Problem:** 增量 SELECT 正确、delta unit test 通过，不等于 MERGE 后的已发布事实表正确。迟到修正、相同事件时间和目标端扫描谓词都可能导致漏计或重复。这是 11-27 结构/语义 CI、12-06 跨流发布验收之外的独立验证层。

**Primary evidence (reviewed 2026-12-09):** [dbt unit tests](https://docs.getdbt.com/docs/build/unit-tests), [incremental models](https://docs.getdbt.com/docs/build/incremental-models), [incremental strategy](https://docs.getdbt.com/docs/build/incremental-strategy). 文档明确：增量模式的 unit test 验证待插入/合并的输出，而非实际最终表。文档示例中的 incremental_predicates 会在 MERGE 匹配条件中增加目标侧谓词；窗口外已有 key 可能变成不匹配项，进而插入或报错，具体取决于 adapter 和约束。这是对示例 SQL 的推导，而非 dbt 已知缺陷或所有 adapter 行为一致的断言。

**Workflow:** 固定源变更游标与不可变目标基线 → 生成确定性 delta、稳定非空业务键及版本排序 → 校验 delta 和目标匹配覆盖 → 隔离 staging 中应用 → 用独立重建或业务 oracle 比较最终 key/revision/value 全集 → 重放并测试过期修改/删除 → owner 批准确定的候选、规则版本、watermark 和 backfill 范围 → 发布认证版本，Data Agent 仅读取该版本。事件时间与源变化序列/采集时间分离；成功应用或取得持久恢复凭证后才提交游标。真实 CDC 需明确 tombstone 与并列版本排序。

### Recorded synthetic counterexample — Python standard library / SQLite 3.46.1

Canonical 研究记录中的基线元组 (id, event day, revision, net): (1,1,1,100),(2,10,1,200)。权威变更批次：(1,1,2,70),(3,10,1,50),(4,11,1,90)。正确终态为 4 个不同 key、净额 410。每组使用独立内存表，不设唯一约束以显露重复插入路径。模拟按 id 查找；受限策略额外要求 day>=4；未匹配则插入，匹配时仅更新更高版本。事件时间策略仅取 day>10；全键策略取完整变更。

| Strategy | Delta rows | Final rows | Net | Exact end state |
| --- | ---: | ---: | ---: | --- |
| Event-time high-water mark | 1 | 3 | 390 | Fail |
| All delta, bounded target lookup | 3 | 5 | 510 | Fail |
| All delta, unrestricted key lookup | 3 | 4 | 410 | Pass |
| Full-key lookup, same batch twice | 3 | 4 | 410 | Pass |
| Bounded lookup, same batch twice | 3 | 6 | 580 | Fail |

研究记录报告 7/7 fixture assertions 通过（上述五组及两项独立检查，包含正确识别预期失败）。受限查找收到完全正确的 delta，最终表却错误。另一个人为构造的反例将正确终态中的 id=4 改为 id=9，金额不变、净额仍为 410，但行集合不相等；这是独立的聚合相等反例，不是 MERGE 模拟输出。本次公开同步未重跑原实验。

**Quality gate:** 分别验证选择、物化与业务输出；unique_key 配置不等于强制唯一约束。比较键、版本与数值，不仅比较总和；覆盖同时间戳、迟到修正、重复/并列变化、空键、删除、历史保留缺口及 replay。目标剪枝无法证明完整匹配覆盖时，扩大查找或对例外走限定 backfill。缺少可靠游标或源历史时拒绝发布。同一错误变换的全量重建不是独立业务 oracle。

**Approval / cost:** Agent 只提出变更，不能自行批准生产刷新或删除。授权绑定 source offset、model version、candidate digest、分区、成本预算和目的地。记录扫描字节、受影响行数、计算费用、重试和对账成本；高风险或未经验证的变更需要完整比较。低风险优化可使用廉价分区/键检查和周期性全量对照。无付费 API 的本地实验不能证明云端节省。

**Evidence boundary:** 单进程 SQLite 模拟匹配语义，非真实 warehouse MERGE；未测试 dbt adapter、真实约束、CDC、并发、生产部署与云端成本。全生命周期自治问题仍开放。可迁移原则适用于 ETL、CRM/BI、RAG index refresh、数据仓库迁移。原有 Portable ID 和相关对象不变。

## 2026-12-12 · 论证分支：CDC 删除版本与历史回放边界

### 问题与判断演化

11-14 的企业案例只能说明 Data Agent 部分链路已经应用，并不足以证明自主覆盖全生命周期。11-27 的结构兼容反例、12-06 的跨流发布实验和 12-09 的增量物化实验逐步把验收目标从运行成功收敛为独立可核对的最终状态。12-09 的完整业务键匹配与 revision gate 有一个隐含前提：最后已知版本仍可查询。删除如果同时抹去键和版本，就会使旧事件被误当作新增；即使输入事件本身合法，最终状态仍然错误。

修正路径：物理删除 → 迟到更新复活；保存最小删除状态 (key, revision, deleted) → 拒绝旧版本；过早 GC 删除标记 → 同一反例再次成立。因此不能只要求 tombstone，还要定义可信的历史重放边界：在边界内保存版本证据，超出边界隔离复核或通过权威快照重建；新版本的合法重建也不能被永久删除标记阻断。

### 公共来源与推导（2026-12-12 复核）

- [Databricks create_auto_cdc_flow](https://docs.databricks.com/gcp/en/ldp/developer/ldp-python-ref-apply-changes)（2026-12-03 更新）：sequence_by 指定逻辑排序，可组合字段消歧；删除记录暂存于底层表，消费视图隐藏删除标记。默认保留两天，阈值应覆盖预计处理延迟。
- [Apache Kafka 4.3 Topic Configs](https://kafka.apache.org/43/configuration/topic-configs/) 中 delete.retention.ms：对 compacted topic 的删除标记设置默认一天的保留时间，也约束从 offset 0 开始获取有效快照的扫描时限。

这两种机制分别属于数据物化层和日志压缩层；产品文档不证明任意时间的回放都安全，也不等同于下述实验的独立产品验证。以上可信边界是基于文档与反例的工程推论，而非厂商缺陷报告。

### 已执行的合成反例：9/9 预期断言

研究记录报告 12-12 重新执行了独立等价实验，非恢复 12-11 初次实验的原始代码。后者曾报告同类反例，但精确原始实验材料未取得；此次采用 12-12 记录作为实验依据。公开同步本身未重跑。

Python 标准库内存字典，单键，事件 A=(rev1,100)、B=(rev2,70)、C=(rev3,None，删除)、D=(rev4,90)。状态为 key→(revision,value)。apply 先将不高于可信历史下界的事件送复核；较旧版本标为 stale；同版本同 payload 为 duplicate、同版本不同 payload 为 conflict 并保留原状态；更高版本覆盖。对照组直接移除键；GC 场景再清除删除标记，可选择预置可信下界。

| Fixture | 实验记录结果 |
| --- | --- |
| A,C,B；物理删除 | B，净额70，错误复活 |
| A,C,B；保留版本 | C，净额0 |
| A,B,C 六种排列 | 均 C |
| A,B,C 重放两次 | C |
| A,C,B,D | D，合法重建90 |
| B 后同 rev2 金额71 | conflict，保留 B |
| A,C 后 GC，无下界，再接 B | B，错误复活 |
| A,C 后 GC，预置 floor=3，再接 B | review，无记录 |
| 同一有下界状态接 D | D，合法新事件 |

9/9 指正确识别预期结果（含故意失败的对照），不表示所有策略成功。

### 取舍、验收与迁移边界

source key + logical revision + operation → 顺序/冲突门 → versioned tombstone → GC/replay 可信边界 → 独立终态 oracle → certified publication。核对完整 key/version/value 及删除事实，不能只核对净额。验证乱序、重复、冲突、合法重建、GC 后回放、cursor 与事务恢复。成本取决于到达延迟、恢复 SLA、存储/扫描以及受控 backfill；仅保留合法且必要的删除元数据，不要求无限保存敏感正文。历史回放、批量删除和快照重建需要 owner 授权，绑定源版本与范围。

可信下界不能从不完整日志猜测；实验的 floor=3 仅为预设条件。下一步：以权威快照与 offset 契约建立分区范围下界，验证多键/分区、并发事务、游标恢复与真实 GC，运行实际 Kafka/Lakeflow 集成测试。未进行上述生产验证，无外部 API 或付费调用；全生命周期自主 Data Agent 的问题仍开放。逻辑版本、历史下界、冲突隔离和终态 oracle 可迁移，具体产品参数不可直接类推。

**证据与归属：** 反例及实验为 AI 辅助工程研究；公开文档为独立来源但不是本实验的独立复现。保留原判断及其修正；早期实验的原始材料缺口不以推测填补。私人研究背景及锚点不公开；未验证跨模型实际复用。
