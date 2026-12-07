---
id: "concept:agent-governance"
title: "Agent Governance"
type: concept
category: "Safety / Governance"
status: "Active"
last_reviewed: 2026-12-03
source_urls:
  - "https://www.cac.gov.cn/2026-09/14/c_1791137092283345.htm"
  - "https://github.com/pipelab-org/pipelock"
  - "https://docs.databricks.com/gcp/en/ai-bi/release-notes/2026"
related_ids:
  - "debate:cot-as-safety-signal"
  - "event:2026-09-22-alibaba-ai-agent-handbook"
  - "event:2026-09-14-ai-safety-governance-framework-3"
  - "event:2026-10-29-openai-agent-monitoring"
  - "event:2026-11-08-agentteams-v126"
  - "event:2026-11-11-databricks-genie-ontology-ga"
  - "event:2026-09-23-transluce-agent-urlquery-investigation"
  - "event:2026-10-15-industrial-ai-safety-evaluation-framework"
  - "event:2026-10-16-china-ai-technology-export-draft-registration"
  - "event:2026-10-16-epoch-cyber-eci-open-closed-gap"
  - "event:2026-11-20-databricks-genie-agent-mcp-tools-ga"
  - "event:2026-12-02-github-public-pr-target-default-block"
  - "fieldnote:2026-11-alibaba-agent-security-center"
  - "fieldnote:2026-11-agent-side-effect-aware-eval"
  - "fieldnote:2026-11-industrial-ai-three-tier-safety-eval"
  - "fieldnote:2026-11-agent-egress-enforcement-receipt-gates"
evidence_status: "curated source-based research; check individual claims"
---

# Agent Governance

> AI 工程知识库公开选编：研究资料与产品主张不代表独立复现。

## L0｜一句话

Agent Governance 解决的不是“AI 要不要安全”，而是：**谁能让 Agent 做什么、在什么条件下做、出了问题谁能看见和阻止。**

## L1｜说人话

聊天机器人说错一句话，影响可能有限；Agent 一旦能发邮件、改数据库、执行代码、调用支付或访问内网，就必须像管理员工和软件系统一样管理它的身份、权限和操作记录。

## L2｜治理对象

常见治理面包括：

- Identity：Agent 以什么身份行动；
- Authorization：最小权限和动态授权；
- Tool / Skill：来源、版本、完整性；
- Memory：污染、泄漏、过期与删除；
- Runtime / Sandbox：执行边界；
- Human-in-the-loop：高风险动作审批；
- Audit：全量行为证据；
- Eval / Red Team：上线前与持续验证；
- Decommission：下线后的进程、权限和数据清理。

## L3｜从制度到工程

真正成熟的治理不是只写政策，而是把政策变成系统控制点：

`Policy → Identity → Permission → Runtime Guardrail → Trace → Alert → Human Response → Audit`

## L4｜中国治理框架中的趋势

2026 年《人工智能安全治理框架 3.0》进一步把智能体风险纳入治理体系，强调风险分类、技术应对与综合治理。其意义在于：Agent 的身份、权限、工具、运行与记忆开始被当作独立风险对象，而不是只看模型输出。

## L5｜常见误区

- Guardrail ≠ Governance；
- Sandbox ≠ 权限治理；
- 有日志 ≠ 可审计；
- Human approval 过多会让系统失去自动化价值，因此必须做风险分级。

## 参考资料

[人工智能安全治理框架 3.0 — 官方发布](https://www.cac.gov.cn/2026-09/14/c_1791137092283345.htm)

## 实战证据延伸（2026-11-11）

Field Note — 阿里云 Agent 安全中心：多层审计、执行保护与真实成本门。ASC 与 Security Center 之下 Agentic SOC 为不同产品入口；产品公开能力不等于已验证的安全效果。

Related Field Note ID: `fieldnote:2026-11-alibaba-agent-security-center`

## 与模型表现独立的授权与数据语义责任（2026-11-14）

Field Note — Agent 任务成功≠授权合规：SABench 的 Side-effect Oracle 与 Regression Gate：成功完成任务不代表所有 writes 都被授权；必须在 tool execution 时实施 object/field/recipient 级权限及审批，并把真实副作用与 trace 对账。Databricks Genie Ontology reaches GA with authority-ranked enterprise context：自动学习的业务上下文和经过 domain owner 认证的权威定义必须分层；“有来源权限继承”的厂商声明仍需要实测数据外泄及跨域冲突。

Related Event ID: `event:2026-11-11-databricks-genie-ontology-ga`
Related Field Note ID: `fieldnote:2026-11-agent-side-effect-aware-eval`

## 2026-11-18 新证据：官方 AI-Ready 数据集与工业安全评测

China industrial and ICT AI safety evaluation framework 2026 released。工业 AI 安全框架明确评测模型、应用系统和运行环境，要求通用、应用、业务三层并通过基准/对抗/场景测试及整改复测；实际权力边界仍需要工具调用层的确定性授权，不是靠模型自评。

Related Event IDs: `event:2026-10-15-industrial-ai-safety-evaluation-framework`. Related Field Note IDs: `fieldnote:2026-11-industrial-ai-three-tier-safety-eval`.

## 2026-11-20 AI 跨境部署与 Benchmark 治理的新证据

China MOFCOM 2026 No. 48 proposes AI technology export controls and interim registration提示对企业 AI 产品要按权重/技术转移、部署位置、API/SaaS、控制权变化建立不同审批门；拟增列范围及临时登记已核，不得当作最终目录。Epoch AI publishes Cyber ECI estimate for open-weight vs closed cyber capability说明安全基准有小样本、评测版本、模型身份与公开访问方式的可比性问题；模型能力分数不能当成事故发生率。

Related Event IDs: `event:2026-10-16-china-ai-technology-export-draft-registration; event:2026-10-16-epoch-cyber-eci-open-closed-gap`.

## 2026-11-21 出口控制与可验证的审计覆盖

Field Note — Agent Egress：Pipelock 的出口覆盖、策略执行与签名证据验收：对照公开发布的 Pipelock v3.8.0，将 Agent policy、HTTP/MCP proxy、OS/container egress containment、allow/deny receipts 和真实 side effects 分开验证。重点不是换一款安全工具，而是证明所有行为确实经过授权控制点；签名只证明被记录的内容未被篡改，不能证明没有绕过/截断。相关本地 24-fixture 实验尚未执行。

Related Field Note ID: `fieldnote:2026-11-agent-egress-enforcement-receipt-gates`. Source: [Pipelock](https://github.com/pipelab-org/pipelock); Reviewed 2026-11-21.

## 2026-11-23 Genie MCP GA 与执行授权边界

Databricks Genie Agents MCP tools reach GA with governed external connectors说明跨系统 Agent 工具接入已进入一个厂商的 GA 版本；治理验收仍要分开检查 user OAuth / shared credentials、`EXECUTE` 权限、gateway policy、批准对象版本、外部业务状态与审计覆盖。GA 不等于默认所有外部写入获许可。Related Event ID: `event:2026-11-20-databricks-genie-agent-mcp-tools-ga`. [Official source](https://docs.databricks.com/gcp/en/ai-bi/release-notes/2026).
