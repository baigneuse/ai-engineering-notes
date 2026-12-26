---
id: "fieldnote:2026-11-alibaba-agent-security-center"
title: "Field Note — 阿里云 Agent 安全中心：多层审计、执行保护与真实成本门"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-26
source_urls:
  - "https://help.aliyun.com/zh/asc/user-guide/agent-oop"
  - "https://help.aliyun.com/zh/asc/user-guide/skills-detection-1"
  - "https://help.aliyun.com/zh/asc/product-overview/billing-overview"
  - "https://help.aliyun.com/zh/security-center/user-guide/buy-agentic-soc"
  - "https://help.aliyun.com/zh/asc/agent-oop"
related_ids:
  - "concept:agent-governance"
  - "concept:agent-observability-trace"
  - "concept:ai-finops"
  - "fieldnote:2026-11-agent-egress-enforcement-receipt-gates"
evidence_status: "official documentation reviewed; recorded Decimal and set-based synthetic assertions 7/7 on 2026-12-26, not rerun during publication; billing and product integration unverified; historical anchors missing"
---

# Agent 安全审计：停止采集不等于结束证据责任

2026-12-26 · 在 2026-11-11 已公开研究基础上的增量重构。新推导来自本轮 AI 工程研究，不冒充历史对话恢复。

## 从一封报告邮件看审计边界

设想企业 Agent 查询订单汇总并生成报告，经批准后才能外发。任务显示已完成，团队为了降低成本停止日志采集。次日调查发现报告可能包含超出批准范围的明细。此时需要知道的不是 Agent 如何描述自己的行为，而是实际提交了什么、由谁执行、发向哪里、资源端发生了什么。缺少这些证据，既不能确认违规，也不能宣告合规。

[ASC 审计日志](https://help.aliyun.com/zh/asc/agent-oop)（旧入口[仍可重定向](https://help.aliyun.com/zh/asc/user-guide/agent-oop)，本轮经旧入口复核）描述模型/工具轨迹、进程、DNS、网络、告警五类采集。不同层的记录回答不同问题。DNS 表明解析行为而非成功外发；工具提交成功亦不必然等于邮件交付。关联应依赖可信任务、调用与动作身份，而非单凭时间相邻。最终副作用需要资源端回执或独立业务状态确认；采集覆盖需与独立预期动作集合对账。厂商文档证明其所描述的功能接口，不证明每次动作均可跨层唯一归因或被自动阻止。

ASC 与[云安全中心 Agentic SOC](https://help.aliyun.com/zh/security-center/user-guide/buy-agentic-soc)职责不同，后者是面向安全事件研判及响应的模块，不能将其能力当作 ASC 自身的运行时防护。

## 部署前检查与运行时授权

[Skills 检测](https://help.aliyun.com/zh/asc/user-guide/skills-detection-1)可以在上线前检查文件和关联指令，接入开发流程。但通过扫描的版本不保证动态加载的数据、目标地址、工具参数和审批范围始终不变。将扫描记录绑定发布版本，在提交业务动作时独立校验目标、权限及数据范围。用最小必要信息记录审计证据，而非无条件保存全部提示词和业务原文。若缺失预期证据，覆盖判据应返回 UNKNOWN；不宜将缺失当作零风险。

## 成本反例：压缩、关停和删除是不同状态

旧研究已指出关闭投递不会自动释放存量费用，本轮新增的是量化反例以及与调查保全的联动。按[官方计费说明](https://help.aliyun.com/zh/asc/product-overview/billing-overview)的小时存储规则，单价为人民币 2 元/TB·小时，低于 1 TB 的计量按 1 TB 计。日志配置默认保留 180 天，最短 7 天；跨地域迁移时，旧地域在 7 天过渡期仍占用计量。常规关闭投递与欠费停机不是同一种状态：计费文档另有欠费停机规则，不能套用下述正常计费示例。

对于一个持续非空、正常计费的假设计量域：

| 条件 | 模拟费用（人民币） |
|---|---:|
| 0.01 TB 保留 24 小时 | 48 |
| 压缩至 0.001 TB，仍保留 24 小时 | 48 |
| 首日结束后停止写入，次日仍有同等存量 | 96（两日累计） |
| 假设次日该域已经不再计量 | 48（两日累计） |

减小日志体积并不必然降低账单；两个存量都在同一个下限内时，边际费用可为零。上述公式只适用于设定的单计量域，不能推断每个地域、租户或 LogStore 都独立收取最低费用。空库如何计量、合同折扣、实际计量聚合及最终结算都需独立账单验证。

旧文将 Skills 检测写作“10 元/次”，容易被理解为 API 次数。本轮复核计费页明确：按成功检测的文件数量计费，10 元/文件；一次请求内多个文件分别计量。Red Teaming 则按成功扫描计量，1000 元/次。以上是文档标示价格而非实际消费凭证。

另一个重要边界：计费页将退订后的审计日志清空描述为当天 24 点，数据清理表另提 T+3 与北京时间当晚 24 点取先，审计日志页则表述为 T+3 或当晚 24 点；退订后历史数据的访问状态与实际清理时刻需要分别判断。这些表述未完全统一，不据此承诺可恢复窗口，具体行为需租户与厂商确认。

## 证据保全与预算控制

若直接删除调查所需记录来降低成本，可能使原本可复核的事故变为不可判定。反过来，无限期保留全部原文会增加隐私、权限和成本风险。可迁移的设计是独立管理采集开关、可访问性、证据保全状态、保留期限、删除授权、实际计量及账单结算。对调查中的记录采用独立保全策略；其余数据按已批准的最短必要保留期限管理。这里的保全控制是工程建议，不声称 ASC 原生支持所述策略。

## 可复现的局部实验

2026-12-26 研究记录报告 Python Decimal 与集合判据合成实验 7/7 断言通过。以下为对应的短小合成逻辑，公开同步未重新执行；未调用付费产品或真实网络服务。

```python
from decimal import Decimal as D

def cost(hours):
    return sum(D(2) * max(D(1), x) for x in hours if x > 0)

def gate(expected, observed, hold, deletion):
    if deletion and hold:
        return "BLOCK_DELETE"
    return "PASS" if expected <= observed else "UNKNOWN"

assert cost([D(".01")] * 24) == 48
assert cost([D(".001")] * 24) == 48
assert cost([D(".01")] * 48) == 96
assert cost([D(".01")] * 24 + [D(0)] * 24) == 48
assert gate({"trace", "network"}, {"trace"}, False, False) == "UNKNOWN"
assert gate({"trace", "network"}, {"trace", "network"}, False, False) == "PASS"
assert gate({"trace", "network"}, {"trace", "network"}, True, True) == "BLOCK_DELETE"
```

零存量不计量是明确的模拟假设，不是实测的空库计费规则。集合 PASS 仅指预期证据类型已出现，不证明签名可信、内容真实或业务操作获得授权。调查保全判据同样只是本地规则，不是厂商功能验证。真实产品、网络覆盖、扫描和账单集成均未测试。

## 研究档案：判断如何演进

- 2026-11-11：区分多层审计、部署前检测、运行时授权，已识别停止投递不等于存量费用归零。
- 2026-12-26：以最低计量反例说明压缩和费用不总是同比变化；将日志生命周期、调查保全与成本模型联动；修正文件计费口径，保留退订清理时点的不确定性。历史材料的精确原文锚点和完整反论未恢复，不能补造归属。新增推演为 AI 研究贡献，产品机制归公开官方文档。
- 阅读门静态审核：具体邮件案例、机制、反例、下一问题和局部复现均保留。研究门部分满足；独立产品、账单、跨模型复用和历史原始论证验证未完成。

下一步：如何按证据敏感度及调查重要性设计保留计划，在最低计量约束下，同时维持独立复核能力和数据最小化？可用合成任务账本加入过期、保全、迟到回执与实际费用对账，区分费用节约与证据丢失。相关研究：`fieldnote:2026-11-agent-egress-enforcement-receipt-gates`（[出口与签名证据验收](fieldnote.2026-11-agent-egress-enforcement-receipt-gates.md)）。

## 附录：2026-11-11 已公开研究档案

以下保留此前公开技术内容的历史判断；费用门中的旧表述以本页 2026-12-26 修正为准。非技术性的个人用途措辞已删节。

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
- **费用门：**官方 [计费说明](https://help.aliyun.com/zh/asc/product-overview/billing-overview) 记载 Skills 检测 ¥10/次（历史表述；2026-12-26 修正为按成功检测文件计量）、AI Red Teaming ¥1,000/次、Agent 审计日志 ¥2/TB/小时，且 **存储按小时不足 1TB 计 1TB**；真实账单需要结合区域与当时产品条款验证。关闭日志投递**并不自动删除已存储数据，也不自动停止已有存储费用**。
- **验收门：**用已授权的模拟事件测试“异常 API 调用 → DNS/网络日志 → Trace 证据 → 人类处置审批 → 操作记录”；分开测试漏报与误报，不用真实敏感凭证做样例。

## Failure Modes / 反证条件

- 仅有 Trace ID 却不能跨进程 / 网络关联；日志漏采或者采样使调查不完整。
- 企业把“日志存在”误当成“审计可解释”；过长保留导致隐私与成本风险。
- 缺乏可执行的 policy、最小权限和人工 gate，记录只能事后追责，无法事前阻止。
- 平台方报告“自动化调查提速”需要在用户自己的事件样本验证，不等同于独立测量结果。

## 工具专属 vs 可迁移

- **专属：**阿里云 ASC 控制台、SLS、上述 LogStore 命名、价格、地域和停服策略（随版本变化）。
- **可迁移：**model/tool/process/network 四层证据、Skill supply-chain scan、policy-before-action、敏感操作人工审批、审计保留/成本管理。

## Sources / relations

- [ASC Audit Log (2026-10-26)](https://help.aliyun.com/zh/asc/user-guide/agent-oop)
- [Skill scan (2026-09-20)](https://help.aliyun.com/zh/asc/user-guide/skills-detection-1)
- [ASC billing](https://help.aliyun.com/zh/asc/product-overview/billing-overview)
- [Agentic SOC（另一产品，不应混淆）](https://help.aliyun.com/zh/security-center/user-guide/buy-agentic-soc)
- **Portable ID：**`fieldnote:2026-11-alibaba-agent-security-center`
- **Related Concept IDs：**`concept:agent-governance`; `concept:agent-observability-trace`; `concept:ai-finops`
- **Last reviewed：**2026-11-11
