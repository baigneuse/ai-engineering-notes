---
id: "fieldnote:2026-11-otel-agent-telemetry-contract"
title: "Field Note — OpenTelemetry GenAI：异构 Agent Trace、独占调用计数与成本对账"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-07
source_urls:
  - "https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-metrics.md"
  - "https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-agent-spans.md"
  - "https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/execute-tool.md"
  - "https://opentelemetry.io/docs/specs/semconv/registry/attributes/gen-ai/"
  - "https://opentelemetry.io/docs/specs/semconv/gen-ai/openai/"
  - "https://opentelemetry.io/docs/concepts/sampling/"
related_ids:
  - "concept:agent-observability-trace"
  - "concept:agent-control-plane"
  - "debate:agent-control-plane-standard"
  - "fieldnote:2026-11-agent-control-plane-fleet-contract"
  - "fieldnote:2026-11-agentcompass-reproducible-agent-eval"
evidence_status: "research synthesis; local tests only where explicitly stated"
---

# Field Note — OpenTelemetry GenAI：异构 Agent Trace、独占调用计数与成本对账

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
- Portfolio asset：可导出的 trace schema、版本化 adapter、独立 cost/effect ledger 及回归报告；实验执行后才可展示成绩。
- Career relevance：AI Product / Data Product / FDE / Enterprise AI 的供应商可移植性、成本归因与生产质量验收。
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

Tool-specific: OTel metric names / omission rules. Transferable: 逻辑与物理身份分离、missingness、独立对账。Learn now：指标分母；Try now：真实 SDK 双 adapter 及 exporter 故障测试；Portfolio asset：Agent telemetry conformance suite；Career relevance：AI 平台/FinOps/数据产品；Skip：暂不购买监控平台。此次仅运行内存 Python 合成测试，未安装 SDK/Collector、未运行两种真实 runtime，未验证远端 propagation、审批或真实账单，原16-fixture计划尚未完成。保留历史设计和所有 Portable ID/关联。
