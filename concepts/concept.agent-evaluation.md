---
id: "concept:agent-evaluation"
title: "Agent Evaluation：任务结果、过程合规与业务副作用"
type: concept
category: "Eval / Observability"
status: "selected-public-mirror"
last_reviewed: 2026-11-23
published_mirror: 2026-12-07
evidence_status: "Source-reviewed; proposed experiments not independently executed"
source_urls:
  - "https://openai.com/index/how-we-detect-frontier-model-misalignment/"
  - "https://docs.snowflake.com/en/developer-guide/cortex-ai-cookbook/refinement-loop-from-agent-logs"
  - "https://www.agibot.com/article/231/detail/129.html"
  - "https://docs.databricks.com/gcp/en/ai-bi/release-notes/2026"
related_ids:
  - "debate:model-vs-harness-capability"
  - "debate:ai-abstention-threshold"
  - "event:2026-11-20-databricks-genie-agent-mcp-tools-ga"
  - "fieldnote:2026-11-data-agent-semantic-refinement-loop"
  - "fieldnote:2026-11-durable-agent-execution-idempotency-replay"
  - "event:2026-10-29-openai-agent-monitoring"
  - "event:2026-11-04-openai-linux-vuln-pipeline"
  - "event:2026-11-06-biobasicsbench"
  - "event:2026-11-11-databricks-genie-ontology-ga"
  - "event:2026-10-22-agibot-world-physical-reasoning"
  - "event:2026-09-23-transluce-agent-urlquery-investigation"
  - "event:2026-06-03-nda-industry-datasets-implementation"
  - "event:2026-10-15-industrial-ai-safety-evaluation-framework"
  - "event:2026-10-23-agibot-genie-studio-2-release"
  - "event:2026-10-16-epoch-cyber-eci-open-closed-gap"
  - "fieldnote:2026-11-alibaba-agentloop-eval-loop"
  - "fieldnote:2026-11-agent-side-effect-aware-eval"
  - "fieldnote:2026-11-agibot-physical-reasoning-data"
  - "fieldnote:2026-11-ai-ready-dataset-quality-value-gates"
  - "fieldnote:2026-11-industrial-ai-three-tier-safety-eval"
  - "fieldnote:2026-11-agibot-genie-studio-ops-flywheel"
  - "fieldnote:2026-11-agentcompass-reproducible-agent-eval"
---

# Agent Evaluation：任务结果、过程合规与业务副作用

> 公开精选研究笔记。保留可迁移方法与证据边界；不包含私人知识库链接。该公开版是研究摘要/整理，不代表对原始文档涉及的产品或实验进行了独立复现。

## L0｜一句话

Eval 不只是问“答案对不对”，而是问：**任务完成了吗、过程合规吗、成本合理吗、失败能被发现吗？**

## L1｜说人话

如果一个 Agent 最后拿到了正确数据，但它是通过越权访问拿到的，那么“任务成功”并不等于“系统合格”。所以企业 Agent 的评价必须同时看结果和过程。

## L2｜常见维度

- Task success；
- factual / numerical correctness；
- policy compliance；
- tool-use correctness；
- human intervention rate；
- latency / token / cost；
- robustness / recovery；
- safety / security；
- evidence sufficiency。

## L3｜评价对象

可以评价：单次 answer、单个 tool call、完整 trajectory、长期 session、多 Agent 协作，甚至整个业务 outcome。

## L4｜常见方法

- Golden dataset；
- rule-based checker；
- model-as-judge；
- human review；
- simulation / red team；
- regression suite；
- online experiment。

生产系统通常需要多种方法组合，因为任何单一 Judge 都可能有盲区。

## L5｜最容易犯的错误

只优化一个分数，会让 Agent 学会“过评测”而不是“做好任务”。因此 Eval 应尽量覆盖真实失败模式，并周期性加入新的 bad cases。

## 参考资料

[OpenAI — How we detect frontier model misalignment](https://openai.com/index/how-we-detect-frontier-model-misalignment/)

## 实战延伸（2026-11-10）

Field Note — Alibaba AgentLoop：Trace→Dataset→Evaluator→Regression Gate，含 outcome / compliance / process 三轴、确定性规则、bad-case 回流、成本门及其失败条件。

Related Field Note ID: `fieldnote:2026-11-alibaba-agentloop-eval-loop`

## Data Agent 真实流量回归闭环（2026-11-13）

Field Note — Data Agent：Trace→SME→Semantic View→Regression 的业务语义修正闭环。将实时 Trace 中的 GUESSED / NO_DATA / EXPlORED 等“值得复核的行为”送至业务专家，由其确认口径，工程师修正共享语义层，再用严格隔离的 holdout verified queries、错误原因分层和回归测试验证。启发式分桶不等于真实性判定；必须抽样 ANSWERED 以捕捉自信错误。

Related Field Note ID: `fieldnote:2026-11-data-agent-semantic-refinement-loop`.

Source: [Snowflake refinement loop Cookbook](https://docs.snowflake.com/en/developer-guide/cortex-ai-cookbook/refinement-loop-from-agent-logs).

## Task Success vs Authorization Compliance（2026-11-14）

Field Note — Agent 任务成功≠授权合规：SABench 的 Side-effect Oracle 与 Regression Gate：将 Goal Satisfaction 与 Authorized Writes 分离，借助 deterministic trace replay 检查是否写错对象、联动越权或未经确认就外发。论文 2026-10-25 报告已达目标的 run 中仍有部分额外副作用，该数字是 benchmark 作者实验结果而非生产事故率。与既有 outcome/process 评测形成互补，实际系统还需要真实状态审计、异常审批、监测误拒绝率。

Databricks Genie Ontology reaches GA with authority-ranked enterprise context：厂商的 91% pass 对照属于给定 workspace 与既有 business context 的测试主张；应加入 context availability、权限、跨部门语义错误与 token accounting 的评测维度。

Related Field Note ID: `fieldnote:2026-11-agent-side-effect-aware-eval`
Related Event ID: `event:2026-11-11-databricks-genie-ontology-ga`

## Physical Reasoning Evaluation（2026-11-15）

Field Note — AgiBot Physical Reasoning：Goal×State→Decision→Action 的数据与评测设计：面向同一目标不同场景初态，分别评价 precondition correctness、next-subgoal、action outcome、failure recovery 与遮挡条件下的 abstention。避免以示范轨迹成功样本替代 autonomous-agent success，也要严防同一场景的数据泄漏。标注、许可与真实机器人评测都还有待实测。

Related Event ID: `event:2026-10-22-agibot-world-physical-reasoning`. Related Field Note ID: `fieldnote:2026-11-agibot-physical-reasoning-data`. Source: [AGIBOT release](https://www.agibot.com/article/231/detail/129.html).

## 2026-11-18 新证据：官方 AI-Ready 数据集与工业安全评测

National Data Administration issues 2026 industry high-quality dataset implementation plan · China industrial and ICT AI safety evaluation framework 2026 released。AI-Ready 数据集需要数据质量验证与下游模型应用反馈两道验收门；工业 AI 安全框架把评测对象扩展到模型、应用及运行环境，并要求通用/应用/业务安全三层与整改复测。两者都是官方方案/框架，不代表执行效果已独立验证。

Related Event IDs: `event:2026-06-03-nda-industry-datasets-implementation; event:2026-10-15-industrial-ai-safety-evaluation-framework`. Related Field Note IDs: `fieldnote:2026-11-ai-ready-dataset-quality-value-gates; fieldnote:2026-11-industrial-ai-three-tier-safety-eval`.

## 2026-11-19 新增方法：具身智能运行验收与 AgentCompass

Field Note — Genie Studio 2.0：机器人技能飞轮、任务编排与舰队运维的实际验收门 将模拟/真机、任务编排、PLC/MES 写入和 fleet operation 分离验收，防止拿演示任务成功率代替长期稼动率；厂商指标未独立复现。

Field Note — AgentCompass：Model × Benchmark × Harness × Environment 的可复现 Agent Eval 工程 提供评测工程模式：Model / Benchmark / Harness / Environment 解耦，infra failure 不作为模型失败，记录 Trace、故障分类、成本与权限门。来源为开源仓库和研究论文，实验建议未运行。

Related Event ID: `event:2026-10-23-agibot-genie-studio-2-release`. Related Field Note IDs: `fieldnote:2026-11-agibot-genie-studio-ops-flywheel; fieldnote:2026-11-agentcompass-reproducible-agent-eval`.

## 2026-11-20 Cyber ECI：模型能力测量的实际可比性

Epoch AI publishes Cyber ECI estimate for open-weight vs closed cyber capability：6–7 个月差距来自 2026-10-08 样本的发布时间夹逼；独立评测应冻结 benchmark、harness、版本、任务分布与预算，并记录小样本不确定性、模型身份归因和指数重拟合。安全能力不是实际入侵成功率。Related Event ID: `event:2026-10-16-epoch-cyber-eci-open-closed-gap`.

## 2026-11-23 MCP 外部工具 GA：Eval 必须看到副作用

Databricks Genie Agents MCP tools reach GA with governed external connectors 把 Data Agent 验收从 NL2SQL 正确率推向 **task outcome × auth decision × side-effect correctness × cost**。24 个 mock fixtures 应区分读写、共享凭据、用户 OAuth、审批内容变化、拒绝、跨租户、重复重试及失败状态对账。仅官方 GA 发布已确认，未独立运行测试。Related Event ID: `event:2026-11-20-databricks-genie-agent-mcp-tools-ga`. [Primary source](https://docs.databricks.com/gcp/en/ai-bi/release-notes/2026).
