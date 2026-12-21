---
id: "fieldnote:2026-11-otel-agent-telemetry-contract"
title: "Field Note — OpenTelemetry GenAI：异构 Agent Trace、独占调用计数与成本对账"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-20
source_urls:
  - "https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-metrics.md"
  - "https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-agent-spans.md"
  - "https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/execute-tool.md"
  - "https://opentelemetry.io/docs/specs/semconv/registry/attributes/gen-ai/"
  - "https://opentelemetry.io/docs/specs/semconv/gen-ai/openai/"
  - "https://opentelemetry.io/docs/concepts/sampling/"
  - "https://opentelemetry.io/blog/2026/agent-harness-genai-instrumentation/"
  - "https://opentelemetry.io/docs/concepts/instrumentation/telemetry-completeness/"
  - "https://opentelemetry.io/docs/specs/otel/metrics/data-model/"
related_ids:
  - "concept:agent-observability-trace"
  - "concept:agent-control-plane"
  - "debate:agent-control-plane-standard"
  - "fieldnote:2026-11-agent-control-plane-fleet-contract"
  - "fieldnote:2026-11-agentcompass-reproducible-agent-eval"
evidence_status: "public source review; historical and 2026-12-20 synthetic Python tests recorded; full runtime lab not run; partial argument reconstruction"
---

# Field Note — OpenTelemetry GenAI：异构 Agent Trace、独占调用计数与成本对账

## 阅读正文 · 2026-12-20：日志合规为什么不能证明任务完成？

设一个研究 Agent 接受任务，模型调用失败后重试，再把成果交给审查 Agent。只要人工查看几个日志就能处理低频流程；然而当运行时不同，success 可能分别指执行返回、产物写入或消息送达。可共享的事件契约首先要解决的不是画图，而是明确每一个观察对象和业务边界。

OpenTelemetry（OTel）用 trace 表示执行路径，span 表示路径中的操作，metrics 用于测量与聚合。GenAI semantic conventions 约束信号的结构与语义，而不会自动理解业务。12-07 的研究已区分逻辑推理操作、物理请求和副作用：两个逻辑操作可以产生三次计费请求；子 Agent 的独占调用不能再计入父级独占指标。未知不等于零。

[2026-11-12 OTel 工程文章](https://opentelemetry.io/blog/2026/agent-harness-genai-instrumentation/) 的作者报告，多 Agent 可先定位框架扩展点，由工程师审查映射计划，再实现、测试并运行场景。其早期模型审查漏放违规信号，后来用 Weaver 对实际输出的 OTLP 数据进行规范校验，把失败反馈给实现角色；覆盖率报告和硬门分开。优先使用公开生命周期钩子，必要时才包装内部方法。该案例为作者实施报告；公开 runner 示例使用 OpenInference，不是 LoongSuite 插件的独立复现。封闭运行时内部没有暴露的事件，也不会因为更强的 Agent 而变得可观测。

### 合规、完整性、业务结果是三种独立判断

两项任务 J1、J2 被接受，J1 重试后完成，J2 等待。若完成记录丢失，剩余事件仍可符合规范。初始的“规范通过即可统一验收”推断应缩小：结构校验只评估收到的信号，不能证明应有信号齐备，更不能证明产物可读或外部写入获准。

[OTel 遥测完整性指南](https://opentelemetry.io/docs/concepts/instrumentation/telemetry-completeness/)（2026-12-14 修订）给出工作量守恒的诊断思路。对同一批任务、同一窗口，设 R = 期初未完成 + 新接受 - 成功 - 最终失败 - 期末未完成。重试仍是同一任务；取消和过期应有明确的终态定义；业务完成期限与遥测到达期限分别设定。正常例 R=0+2−1−0−1=0。漏记成功得到 1；两个 worker 重复报告共享队列得到 −1。更重要的是，同时漏记 J1 的接受及完成，R 仍为零。因此守恒式只用于发现异常，任务 ID 集合与独立业务回执才提供另一条证据链。

[OTel Metrics Data Model](https://opentelemetry.io/docs/specs/otel/metrics/data-model/) 区分累计和区间测量，要求每条 OTLP 指标流有一个逻辑写入者。合成累计序列 10、13、重启后 2，简单跨重启相减为 −8；已知新起点时可计算已观察的 3+2=5。未观察到的活动不能靠重启识别补造；多个写入者、未知起点或时间窗不一致仍须隔离。此前 12-07 对逻辑调用的具体定义保留为当时文档快照；本次发布复核直接打开 GenAI metrics 页面未成功，搜索索引可见调用归属说明，但不据此断言最新完整口径。

### 论证档案：已记录的 12-20 Python 合成实验

独立账本为 J1 成功、J2 等待；输入有两条 accepted、J1 两次 attempt 及一条 success。原研究记录七项预期断言通过，本次同步未重跑。

| 情形 | 记录结果 |
| --- | --- |
| 正常事件类型和尝试计数 | 合法，2 次尝试 |
| 漏成功事件 | 其余类型合法，R=1 |
| 完整状态 | R=0 |
| 共享队列重复汇总 | R=−1 |
| 成对漏接受及成功 | R=0，ID 集合不符 |
| 已知累计计数器重启 | 朴素差分 −8，观察增量 5 |
| 延迟完成信号到达 | R 从 1 变为 0 |

复现：用集合比较 accepted job IDs 与独立账本；按 R 公式检查区间；累计点 (epoch,value) 为 (0,10),(0,13),(20,2)，同一 epoch 做差、已知新 epoch 取新值。格式检查只针对合成事件类型，并非 Weaver/OTLP 验证。历史 9 项断言与本次 7 项是不同局部实验，不代表真实 SDK、Collector、双运行时、账单、业务审批或 16-fixture 完整实验已通过。

### 可迁移的验证方式

先记录稳定 job ID、attempt ID 和验收条件，再用版本化 adapters 映射观测事件。诊断 trace 可抽样；任务状态、审批、业务回执及实际费用由独立权威记录支持。用 mock 任务对漏记、重复、延迟、重启和无权副作用做故障注入；检查成果可读、信号可查及结构合规。任务 ID 放在受控 trace 或账本，避免高基数指标与敏感内容默认采集。监控链本身也需独立健康检查。成本以实际尝试、存储和人审为准，避免仅凭观测量判断效率。

下一步：如何以最小独立证据集验证两个运行时的任务边界、调用归属和真实成本相同？这属于待执行验证。新论证及合成实验来自 12-20 的 AI 辅助研究；历史完整反论、原始实验脚本及精确历史锚点未取得，不虚构。阅读门静态检查与真实跨模型复用分开。


---

## 历史公开研究档案（截至 2026-12-07；其中的状态以当时为准）
> 公开的技术研究记录。来源主张、可迁移方法、待执行实验及已执行实验的边界以正文为准。

> 
研究复核：2026-11-24。OpenTelemetry GenAI semantic conventions 的 Agent / tool spans 和相关 metrics 是公开工程约定，相关规范仍处 Development；以下跨框架测试方案为自行设计，未运行。不是统一 Agent Control Plane 已成熟的证据。


## Portable object

- Portable ID: `fieldnote:2026-11-otel-agent-telemetry-contract`
- Status: Active / source-verified engineering research; lab not executed.
- Last reviewed: 2026-11-24
- Related Concept IDs: `concept:agent-observability-trace; concept:agent-control-plane`
- Related Debate IDs: `debate:agent-control-plane-standard`
- Related Field Note IDs: `fieldnote:2026-11-agent-control-plane-fleet-contract; fieldnote:2026-11-agentcompass-reproducible-agent-eval`
- Related Event IDs: none — living documentation, no specific release date asserted.

## 1. Problem / Why

多 Agent、异构 SDK 的运行轨迹可能重复计数、漏掉远端执行、将超时误归因于模型，或把敏感 prompt 与工具响应全部写入日志。如果父 Agent 把子 Agent 的调用也计入自己的独占指标，聚合费用与调用次数就会膨胀。另一方面，模型提供商内部工具不一定能从客户端观察到。仅凭一个漂亮的 trace dashboard 无法证明业务权限或成本完整性。

## 2. Architecture / Workflow

```txt
Task + application-level job identity
  -> runtime A / runtime B instrumentation adapters
  -> versioned GenAI spans: agent invocation / model request / tool execution
  -> OTel Collector (redaction, sampling, bounded queues)
  -> trace backend + low-cardinality metrics
  -> independent approval & effect ledger + provider usage reconciliation
  -> conformance fixtures and regression gate
```

官方 GenAI Agent 与 tool conventions 区分本地 agent invocation、远端 agent 调用和工具执行；应用侧无法被自动 instrumentation 覆盖的工具可手动埋点。官方 metrics 中 `gen_ai.invoke_agent.inference_calls`、`gen_ai.invoke_agent.tool_calls` 的统计范围按调用自身归属划分：子 Agent 独立记录，失败调用也计入；客户端工具统计不包含模型服务端内部工具。使用字段前锁定实际 instrumentation 版本与规范 commit，而不是假定 main 分支永远兼容。可观测数据中的业务 task_id、approval_id、effect_id、policy_version 等另设应用命名空间，不冒充 OTel 标准字段。

## 3. Why this works / 可迁移原则

- 用父子 span 关联关系表达 delegation，而用独占计数与实际 provider usage 做聚合。树的 inclusive view 可用于诊断，但不能再次汇总为账单。
- 以 span / trace 为诊断线索，以独立事务 receipt、审批快照和 provider 账单为事实依据；采样不应丢弃强制保存的业务审计记录。
- 将未知 / unavailable / unsampled 与零分开，防止没有埋点就被误判为无调用或零费用。
- 业务 job identity 跨重试保持稳定；attempt identity 单独生成，防止既丢掉重试成本又重复计算业务成功。
- 将原始对话内容、SQL、工具入参和响应按敏感等级控制，默认不采集内容；必要时经授权在本地脱敏后保留短期诊断样本。指标维度避免高基数任务 ID；高基数字段只放受控 trace 或 ledger。

## 4. Local conformance lab / 设计未运行

用两个不同 runtime adapters、一个本地 mock model、两个 mock tools 和一套固定 fixtures。先固定规范 commit、SDK 版本、采样策略与计费单价；无需付费 LLM 或真实企业接口。16 个测试覆盖：父子调用、远端 agent、同一工具自动/手动 instrumentation 重叠、失败与重试、服务端不可观测工具、拒绝授权、审批过期、外部成功但 checkpoint 丢失、trace 传播丢失、采样、collector 断开与恢复、日志注入敏感标记、延迟超限、预算触顶、版本字段漂移、未知账单值。

验收门：

- 质量：fixture 的独占 model/tool attempts 与独立 mock ledger 一致；同一调用不得被自动/手工重复计数；不可观测项必须标 unknown。
- 审批：未批准业务写入为零；审批记录不得依赖 sampled traces；验证拒绝发生在副作用前。
- 成本：比较每个成功任务的实际 billed tokens/工具费、失败 retry、collector 资源与存储费；估算日常保留成本；预算在真正的请求/执行边界阻断而非看板告警。
- 隐私：敏感 canary 不得出现在普通 traces / metrics / exports；审计与诊断数据分权限、留存周期。
- 兼容：两个 adapter 对同一 fixture 的字段和计数语义一致，升级规范前后做映射回归。未通过不得宣称 interoperable。

## 5. Failure modes

1. 父子 span 都报 inclusive counts，或自动/手动双重埋点，导致聚合倍增。
2. 采样丢失错误、collector 队列溢出、跨进程 context propagation 中断，导致 trace 不完整。
3. 客户端看不到 provider 内置工具、内部推理或实际折扣，不能从 trace 推断全部账单。
4. 动态字段/高基数标签导致后端费用飙升；敏感 prompt 或工具响应导致日志数据泄露。
5. Development 规范字段迁移、不同 SDK 支持程度不同；不能把兼容字段名当成完整业务语义一致。
6. 有 trace 不等于授权或副作用已经受控；即使日志完整，也需独立 policy enforcement 和效果验收。

## 6. Tool-specific vs transferable

- OTel-specific: GenAI semantic convention attribute/metric names, span kinds, SDK/Collector and exporters. GenAI conventions 已迁至专门的 semantic-conventions-genai 仓库；规范会演进，生产采用需固定版本。
- Transferable: exclusive attribution, stable job vs attempt identity, redacted diagnostics, explicit missingness, independent effect and billing ledgers, versioned cross-runtime conformance and regression.

## 7. Practical value

- Learn now：trace 与 metrics 的分母、parent/child 调用归属、采样与审计的区别。
- Try now：本地 16-fixture lab，用 mock 两个 runtime 跑通调用计数、授权与账单对账。
- Skip：没有真实吞吐需求先不部署复杂集中监控平台；不把 OTel 支持等同于统一治理或合规认证。

## Primary sources / reviewed 2026-11-24

- [OpenTelemetry GenAI agent spans (Development)](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-agent-spans.md)
- [OpenTelemetry GenAI metrics](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-metrics.md)
- [OpenTelemetry tool execution conventions (Development)](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/execute-tool.md)
- [OpenTelemetry GenAI attributes / sensitive content warning](https://opentelemetry.io/docs/specs/semconv/registry/attributes/gen-ai/)
- [OpenTelemetry semantic convention migration notice](https://opentelemetry.io/docs/specs/semconv/gen-ai/openai/)

源文档持续更新，未核实首次发布时间；agent spans 页面直接打开返回 503，但官方搜索索引及 metrics/tool execution 文档可访问，因此涉及 agent spans 的细节限于可核索引内容，后续复查原文。无实测结果或行业采用率主张。

关联：Agent Observability & Trace；Agent Control Plane；Will an Agent Control Plane become a standard enterprise layer?；Field Note — Agent Control Plane：声明式 Agent Fleet、身份边界与真实治理门；Field Note — AgentCompass：Model × Benchmark × Harness × Environment 的可复现 Agent Eval 工程.

## 2026-12-07 revalidation — logical inference vs physical attempts

本轮重新打开了此前访问失败的 [Agent spans](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-agent-spans.md)（Development）与 [GenAI metrics](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-metrics.md)。重要口径补正：gen_ai.invoke_agent.inference_calls 统计逻辑推理操作，不是实际 provider request 次数；同一个逻辑推理发生多次 retry 仍只计 1。父子 invocation 各计自身操作；无归属能力或仅委派的 invocation 不应报告该指标，有调用能力却未调用才报 0。tool_calls 不包括 provider 内部工具。上文“attempts”仅适用于独立物理尝试/费用账本，不可直接当成 OTel 逻辑 inference_calls。未锁定 main commit，本次为 12/07 文档快照，不断言何时改变。

### 实际执行：Python 标准库合成 fixture（9/9 断言通过）

设计：parent / child / router / idle / unknown 五类 invocation；raw instrumentation tuples=(agent, logical_op_id, kind, instrumentation_source)。输入 parent m1 model auto/manual，child m2 model auto，child t1 tool auto/manual、t2 tool failed、s1 provider_tool。独立 provider ledger=(m1,p1,12),(m1,p2,18),(m2,p3,20)，单位为合成费用，不是 token 或真实货币。独立 effect ledger 有 child e1 committed；模拟 exporter 丢失 child。实现：对可可靠归属且具备该能力的 invocation，以集合 (agent, logical_op_id, kind) 去重；delegation-only / unknown 返回 None 表示不发指标；实际 provider attempts 按 request ID 记录费用。

| 断言 | 实际结果 |
| --- | --- |
| 父/子逻辑 inference calls | 1 / 1 |
| 全树逻辑调用 vs 物理尝试 | 2 vs 3 |
| 自动/手工重复工具与失败工具 | 2 |
| 排除 provider 内部工具 | 2 client tools |
| 仅委派 | None（不报） |
| 有能力但未调用 | 0 |
| 归属不明 | None（不报） |
| 独立费用账本 | 50 合成单位 |
| child trace 被丢弃 vs effect receipt | 可见工具 0 / 实际副作用 1 |

工程价值：把 logical operation、physical attempt、exported span、committed effect 四个 ID/分母分开；用独立账单和效果账本对账，而非由采样 trace 推算真实成本。质量门：稳定 operation identity、归属完整、重复 instrumentation 去重、失败逻辑调用保留；成本门：物理请求和实际结算独立归因，未知计费不填 0；审批门：独立授权记录与事务回执，诊断采样不能替代审计。失效模式：ID 冲突、重试漏计费用、跨进程丢 context、provider 内部工具不可见、采样偏差。参照 [OTel Sampling](https://opentelemetry.io/docs/concepts/sampling/)：head sampling 无法保证保留所有错误 trace，tail sampling 需要状态与资源；仍不能替代审计。

Tool-specific: OTel metric names / omission rules. Transferable: 逻辑与物理身份分离、missingness、独立对账。Learn now：指标分母；Try now：真实 SDK 双 adapter 及 exporter 故障测试；Skip：暂不购买监控平台。此次仅运行内存 Python 合成测试，未安装 SDK/Collector、未运行两种真实 runtime，未验证远端 propagation、审批或真实账单，原16-fixture计划尚未完成。保留历史设计和所有 Portable ID/关联。
