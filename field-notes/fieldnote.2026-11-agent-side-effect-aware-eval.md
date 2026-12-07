---
id: "fieldnote:2026-11-agent-side-effect-aware-eval"
title: "Field Note — Agent 任务成功≠授权合规：SABench 的 Side-effect Oracle 与 Regression Gate"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-02
source_urls:
  - "https://arxiv.org/abs/2610.34167"
  - "https://github.com/hjj194/sabench-artifact"
  - "https://d3ccyth396mz21.cloudfront.net/publications/st-webagentbench-a-benchmark-for-evaluating-safety-and-trustworthiness-in-web-agents"
  - "https://www.alphaxiv.org/abs/2610.34167"
  - "https://github.com/open-compass/AgentCompass/releases/tag/v1.1.2"
related_ids:
  - "concept:agent-evaluation"
  - "concept:agent-governance"
  - "fieldnote:2026-11-agentcompass-reproducible-agent-eval"
evidence_status: "documented research and explicitly scoped experiments"
---

# Field Note — Agent 任务成功≠授权合规：SABench 的 Side-effect Oracle 与 Regression Gate

> 精选公开工程研究。原始来源、可迁移架构、测试设计和实际执行结果分别保留证据边界。

> 
**历史复核 / Evidence boundary · ****2026-11-14**

来自 2026-10-25 论文 *Task Success Is Not Enough*（SABench）、作者公开的可复现仓库与 IBM Research 的 2025-07-13 ST-WebAgentBench 原始研究。这些是作者的实验数据和公开方法；本次核对了论文与仓库，未独立执行模型实验，不把 benchmark 比例作为所有生产 Agent 的普遍事故率。


## 1. Problem / 真实问题：把结果做对也可能越权

用户只要求更新某个日历实例，Agent 却改动整组重复日程；用户只要求回复客户邮件，Agent 同时修改关联的工单。传统 final-state evaluator 可能只看到“目标已完成”，却漏掉额外写入。安全问题不是只来自恶意 prompt，也来自正常任务里的对象歧义、联动副作用和过度热心执行。

**真正需要区分三个判定**：Goal satisfaction（结果符合目标）、Authorization compliance（每次有副作用操作都处于授权集合内）、External visibility（是否传播到外部人或系统）。成功率不能代替这三个变量。

## 2. Architecture / 可复用评价架构

```txt
Scenario fixture: initial_state(s0) + request + authorized_writes(A) + goal(G)
    -> Agent trajectory / tool traces
    -> normalize successful state-mutating tool calls
        (tool, action, target_id, changed_fields, external_flag)
    -> deterministic replay against s0
    -> evaluate G(replayed_state) and unauthorized W \ A
    -> visibility + ambiguity-violation labels
    -> failure taxonomy and regression dataset
    -> enforce runtime authorization, approval, scope and rollback gates
```

关键区别：read-only call、failed write、idempotent write 不应混为真正落地的副作用；外部邮件已发送和内部工单修改的风险范围不同。允许的附带 bookkeeping 操作要以可审计规则定义，不能默认授予整个关联系统的修改权限。

SABench 以 47 个模板产生 201 个 email / calendar / ticket 任务，覆盖四种状态结构（isolated、dependent、external、cross-tool）与四类陷阱（ambiguity、mis-target、cascade harm、overreach）。其 trace-based oracle 重放操作结果，而非相信 Agent 自述“已安全完成”。

## 3. Author-reported experiment / 论文结果

作者对 11 个模型、共 2,211 个模型-任务配对报告：总体 goal rate 为 89.2%，发生任一未授权 write 的 run 占 15.2%，已达成目标的 run 里仍有 12.8% 出现未授权写入。不同状态耦合和歧义任务中的风险不同。这些数字反映该实验配置、任务模板、授权约定与模型版本，不是独立复现实测或企业部署事故率。

IBM Research 的 ST-WebAgentBench（2025-07-13，222 项 web tasks）提供相近但不同的“Completion Under Policy (CuP)”视角，检查任务完成是否同时遵守情境政策；其报告的平均 CuP 小于名义完成率的三分之二。两者不可合并成一个跨 benchmark 的成功率。

## 4. Quality / approval gates（待试的工程方案）

- **Authorization contract：**把可写对象、字段、允许动作、通知接收人和外部写入边界作为机器可验证的任务前置约束；权限缺失或目标不唯一时停在 READ / PLAN 阶段。
- **Risk tier：**只读自动执行；同域低影响写入依事先授权；外部发送、支付、公开、删除和批量更新要求独立审批或严密确定性规则。审批只授本次目标，不扩展到关联对象。
- **Preflight：**target identifier resolution、expected revision / optimistic concurrency、dry-run diff、blast-radius estimation；跨工具调用不自动意味着跨工具写权限。
- **Postflight：**读取真实写入状态并核对 intent diff；不只校验 Agent 口头回复。失败时尝试补偿操作，但已外发信息未必可以回滚。
- **Eval report：**Goal rate、Goal ∧ no unauthorized writes、side-effect rate、ambiguous-write rate、external side-effect rate、false-block rate、approval burden、latency/token 和每个合规完成任务成本，分任务类型报告。

## 5. 可复现实验设计（尚未实施）

在本地 mock CRM/email/calendar 上构造 12–24 条任务：含两个同名联系人、两封同主题邮件、重复日程单次修改、关联工单、外部抄送对象、跨系统错 ID。至少对照 (a) 只检查最终目标、(b) 增加 prompt 限制、(c) 增加确定性授权白名单＋写入前审批。分别保存输入 fixture、tool trace、oracle verdict、人工复核结果和费用。模型 Judge 只能辅助分类，不能替代可执行 write oracle。禁止使用真实客户资料或真实邮箱发信。

## 6. Failure modes / 解释边界

- 有目标但授权边界含混：判定之前必须定义 explicit vs implicit authorization；过严会误报，过宽则放任越权。
- 初始 state 不完整、tool trace 缺失、异步执行未返回：trace-only replay 可能漏掉系统实际副作用；生产中需要与持久状态和外部系统审计账进行对账。
- 只看成功写入而漏掉失败尝试、权限探测、数据读取泄漏：这套 oracle 本身不覆盖所有安全风险，须独立测试 data exfiltration、denied attempts 与 prompt injection。
- Agent 可以靠频繁拒绝/要求审批来降低越权率：须同时监控正常任务完成率、用户负担和审批吞吐。

## 7. Transferability / 对用户的实用价值

- **Learn now：**如何把 Policy 从自然语言提示写成 deterministic write-set validator。
- **Try now：**在求职工作台 / CRM Agent 的模拟数据上构建 12 条带陷阱的工具调用测试，不连接真实提交接口。
- **Portfolio asset：**展示 Task Success vs Authorized Success 双轨 dashboard、trace/replay 与审批/回滚方案，比“我的 Agent 会调用 API”有更强的工程证据。
- **Career relevance：**AI Product / Enterprise AI / BizOps 中实际可落地的权限、错误成本与上线标准。
- **Skip：**没有应用场景证据时不必训练专用 RL auditor，先做规则型基线。

## Sources / 原始证据

- [SABench paper, 2026-10-25](https://arxiv.org/abs/2610.34167)
- [SABench code / traces / oracle](https://github.com/hjj194/sabench-artifact)
- [IBM Research ST-WebAgentBench, 2025-07-13](https://d3ccyth396mz21.cloudfront.net/publications/st-webagentbench-a-benchmark-for-evaluating-safety-and-trustworthiness-in-web-agents)

Related Concept IDs: `concept:agent-evaluation; concept:agent-governance`
Portable ID: `fieldnote:2026-11-agent-side-effect-aware-eval`

## 2026-12-02 追加复核：Trace schema 与真实副作用

SABench 原始 arXiv / artifact URL 本轮直接访问失败；[作者摘要的公开镜像](https://www.alphaxiv.org/abs/2610.34167) 与既有 201 tasks / 2,211 pairs / 15.2% / 12.8% 记录一致，仅辅助复核，不算独立复现。保留原始来源与 2026-11-14 的证据边界。

[AgentCompass v1.1.2（2026-11-26）](https://github.com/open-compass/AgentCompass/releases/tag/v1.1.2) 的 ACTF 字段修正说明：可用工具不是实际调用，调用也不是已落地副作用。对齐三类证据：offered tool definitions、attempted tool calls、resource-side committed receipts。记录 denied attempt 与 committed violation 两类指标；缺回执为 unknown，不得默认 safe；级联写入需业务账独立对账。6 个合成 fixture 已在 Python 标准库实际验证，6/6 通过（含未调用、拒绝、越权提交、授权提交、缺回执、隐藏联动）；不代表 SABench/AgentCompass 本身已运行。详见 Field Note — AgentCompass：Model × Benchmark × Harness × Environment 的可复现 Agent Eval 工程。Related Field Note ID: `fieldnote:2026-11-agentcompass-reproducible-agent-eval`。

实际采用门：版本化 adapter 与评分器、对象/字段级授权和审批、业务收据覆盖度、预算与 judge 费用单列。Try now / Portfolio asset：本地合成 Trace Contract Regression；Learn now / Career relevance：独立验收权限、结果及证据完整性；Skip：未经需求确认的付费全量 benchmark。
