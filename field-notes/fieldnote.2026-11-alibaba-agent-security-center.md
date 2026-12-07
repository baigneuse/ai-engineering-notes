---
id: "fieldnote:2026-11-alibaba-agent-security-center"
title: "Field Note — 阿里云 Agent 安全中心：多层审计、执行保护与真实成本门"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-11-11
source_urls:
  - "https://help.aliyun.com/zh/asc/user-guide/agent-oop"
  - "https://help.aliyun.com/zh/asc/user-guide/skills-detection-1"
  - "https://help.aliyun.com/zh/asc/product-overview/billing-overview"
  - "https://help.aliyun.com/zh/security-center/user-guide/buy-agentic-soc"
related_ids:
  - "concept:agent-governance"
  - "concept:agent-observability-trace"
  - "concept:ai-finops"
evidence_status: "documented research and explicitly scoped experiments"
---

# Field Note — 阿里云 Agent 安全中心：多层审计、执行保护与真实成本门

> 精选公开工程研究。原始来源、可迁移架构、测试设计和实际执行结果分别保留证据边界。

> 
**身份澄清：**阿里云「智能体安全中心 / Agent 安全中心」（ASC）与「云安全中心 Security Center」内的 **Agentic SOC** 是不同产品/业务入口；不能把后者“安全运营 Agent”的能力直接记成前者的 Agent runtime 防护。官方文档已核实，未在付费环境实测。


## 问题与方法

企业 Agent 同时调用模型、工具、进程、文件与网络。只保存 prompt / answer 既无法审计真实副作用，也无法分辨“模型提出危险方案”还是“工具真的执行了危险动作”。ASC 的实践价值是把审计边界从 model/tool 向 process / DNS / network / alert 扩展，并与部署前 Skill 检查、运行时保护和评测成本连接起来。

## Source-backed pipeline

```txt
Skill source → pre-deploy scan & release approval
  ↓ Runtime Agent / LLM / Tool / process
  ├─ agentloop-tracing
  ├─ agent-process
  ├─ agent-dns
  ├─ agent-network
  └─ agent-alert
         ↓ retention + SLS query + cost monitoring
Incident / trace correlation → triage → human approval → response / rollback
```

官方 [2026-10-26 Agent 审计日志文档](https://help.aliyun.com/zh/asc/user-guide/agent-oop) 描述了五类 LogStore、Agent Loop 可视化、按 Agent/Trace/会话 ID 查询、日志投递开关、保留时长（7–3650 天，默认 180 天）和按存储量计费。它提供了可观测和审计的产品接口，但不能仅据此断言能跨五层一键精确归因、自动阻断全部攻击。

官方 [Skills 检测指南（2026-09-20 更新）](https://help.aliyun.com/zh/asc/user-guide/skills-detection-1) 说明在 CI/CD 中扫描危险命令、提示词注入、敏感数据外泄等供应链风险。扫描是上线前控制，不是运行时授权的替代。

## 质量 / 成本 / 审批门

- **覆盖率门：**列出系统能否采集每种动作、调用 ID 和 timestamp；网络/进程与模型 Tool Call 的关联必须有稳定 ID 或时间窗口匹配并标注置信度。
- **权限门：**危险工具只读/写入分离；外发、删除、授权变更必须可由 deterministic policy 阻止并在人类批准后执行。
- **隐私门：**日志有业务数据与路径/域名信息，需最小化、脱敏、ACL、跨区域及保留策略。
- **费用门：**官方 [计费说明](https://help.aliyun.com/zh/asc/product-overview/billing-overview) 记载 Skills 检测 ¥10/次、AI Red Teaming ¥1,000/次、Agent 审计日志 ¥2/TB/小时，且 **存储按小时不足 1TB 计 1TB**；真实账单需要结合区域与当时产品条款验证。关闭日志投递**并不自动删除已存储数据，也不自动停止已有存储费用**。
- **验收门：**用已授权的模拟事件测试“异常 API 调用 → DNS/网络日志 → Trace 证据 → 人类处置审批 → 操作记录”；分开测试漏报与误报，不用真实敏感凭证做样例。

## Failure Modes / 反证条件

- 仅有 Trace ID 却不能跨进程 / 网络关联；日志漏采或者采样使调查不完整。
- 企业把“日志存在”误当成“审计可解释”；过长保留导致隐私与成本风险。
- 缺乏可执行的 policy、最小权限和人工 gate，记录只能事后追责，无法事前阻止。
- 平台方报告“自动化调查提速”需要在用户自己的事件样本验证，不等同于独立测量结果。

## 工具专属 vs 可迁移

- **专属：**阿里云 ASC 控制台、SLS、上述 LogStore 命名、价格、地域和停服策略（随版本变化）。
- **可迁移：**model/tool/process/network 四层证据、Skill supply-chain scan、policy-before-action、敏感操作人工审批、审计保留/成本管理。

## 对用户的实际价值

- **Learn now：**理解为什么模型侧 Eval 与系统行为 Audit 必须分层。
- **Try now：**先在本地作品实现 mock audit schema + 权限拒绝事件，暂不购买云产品。
- **Portfolio asset：**Agent Audit & Approval Gate mini-demo：含假事件、异常定位、成本估算。
- **Career relevance：**AI 产品运营、AI 治理、企业数据/AI 平台策划。
- **Skip：**现在不建议为了研究而开通计费型审计、红队和安全扫描服务。

## Sources / relations

- [ASC Audit Log (2026-10-26)](https://help.aliyun.com/zh/asc/user-guide/agent-oop)
- [Skill scan (2026-09-20)](https://help.aliyun.com/zh/asc/user-guide/skills-detection-1)
- [ASC billing](https://help.aliyun.com/zh/asc/product-overview/billing-overview)
- [Agentic SOC（另一产品，不应混淆）](https://help.aliyun.com/zh/security-center/user-guide/buy-agentic-soc)
- **Portable ID：**`fieldnote:2026-11-alibaba-agent-security-center`
- **Related Concept IDs：**`concept:agent-governance`; `concept:agent-observability-trace`; `concept:ai-finops`
- **Last reviewed：**2026-11-11
