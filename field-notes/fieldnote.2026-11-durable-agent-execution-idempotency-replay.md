---
id: "fieldnote:2026-11-durable-agent-execution-idempotency-replay"
title: "Durable Agent Execution：Replay、幂等写入与崩溃恢复"
type: fieldnote
category: "Agent / Runtime"
status: "selected-public-mirror"
last_reviewed: 2026-12-08
published_mirror: 2026-12-07
evidence_status: "Source-reviewed; two partial local experiments documented, not independently re-run; production unverified"
source_urls:
  - "https://docs.temporal.io/workflows"
  - "https://docs.temporal.io/activity-definition"
  - "https://docs.langchain.com/oss/python/langgraph/fault-tolerance"
  - "https://docs.langchain.com/oss/python/langgraph/persistence"
  - "https://www.sqlite.org/lang_transaction.html"
  - "https://docs.langchain.com/oss/python/langgraph/interrupts"
  - "https://docs.stripe.com/api/idempotent_requests"
  - "https://docs.temporal.io/activity-definition#idempotency"
related_ids:
  - "concept:agent-runtime"
  - "concept:agent-governance"
  - "concept:agent-evaluation"
---

# Durable Agent Execution：Replay、幂等写入与崩溃恢复

> 公开精选研究笔记。保留可迁移方法与证据边界；不包含私人知识库链接。该公开版是研究摘要/整理，不代表对原始文档涉及的产品或实验进行了独立复现。

> 
**Evidence boundary:** This is a sourced architecture note plus two documented local experiments: 2026-12-01 SQLite/subprocess (8/8 fixtures) and 2026-12-08 sequential in-memory simulation (13/13 fixtures). Neither was independently rerun for publication; no real provider, Temporal/LangGraph deployment, or full 20-job lab was validated.


## Portable object

- Portable ID: `fieldnote:2026-11-durable-agent-execution-idempotency-replay`
- Type: Research Field Note
- Initial review date: 2026-11-20; latest review: 2026-12-08
- Status: Source-verified architecture; 8-case local subprocess experiment recorded on 2026-12-01 and 13-case simulated approval/idempotency experiment recorded on 2026-12-08; full lab and production validation pending
- Related Concept IDs: `concept:agent-runtime; concept:agent-governance; concept:agent-evaluation`
- Related Event IDs: none (evergreen methods)
- Source URLs: [https://docs.temporal.io/workflows](https://docs.temporal.io/workflows) ; [https://docs.temporal.io/activity-definition](https://docs.temporal.io/activity-definition) ; [https://docs.langchain.com/oss/python/langgraph/fault-tolerance](https://docs.langchain.com/oss/python/langgraph/fault-tolerance) ; [https://docs.langchain.com/oss/python/langgraph/persistence](https://docs.langchain.com/oss/python/langgraph/persistence)

## 1. Problem solved

An Agent has updated CRM rows or sent a notification, but the worker crashes before the result is checkpointed. After restart, blindly retrying the task can **double-write, double-charge, duplicate outreach** or repeat an irreversible tool call. A checkpoint can restore the internal task state; it does not by itself reverse or prevent already committed external effects.

## 2. The reusable workflow

`job_id + user authorization → durable state → plan/read → proposed external effect → policy/approval gate → idempotent effect adapter → receipt/effect ledger → commit checkpoint → verify/reconcile → completion`

- Each job carries a stable `job_id`, tenant and trace ID; each external operation derives a stable **idempotency key** from job + operation + target, not a fresh random key on retry.
- Separate pure planning and nondeterministic LLM calls from external effect Activities/Tasks. In replay, determinism or stored decisions matter; do not regenerate decisions silently when recovering a paid/action-taking step.
- For writes, use provider-native idempotency when supported, plus a database uniqueness rule or transactional outbox and a receipt ledger. Check target system state before retry when the call's outcome is unknown.
- Approval gate stores exactly what the user or reviewer approved: object, action, recipient, amount, expiry and version of the proposed effect. Change the payload → invalidate approval.
- Log `planned / approved / submitted / committed / reconciled / failed_unknown / compensated`; a tool call returning success is not equivalent to business-side verification.
- Retries need backoff, timeout, max attempts, rate and cost ceilings, and escalation for ambiguous results. Compensating action is a domain-specific choice, not an automatic rollback guarantee.

## 3. How the stacks differ

| Stack | Mechanism | Transferable caution |
| --- | --- | --- |
| Temporal | Workflow Event History and replay; external I/O in Activities; Activities can retry | Completed Activity results are reused on replay, but a worker may perform an Activity and crash before completion is recorded. Thus idempotent Activities are still required |
| LangGraph | Thread-scoped checkpointer, fault tolerance, interrupt/restart and pending writes | An in-memory saver is not process-durable; checkpointing thread state is not cross-thread memory and does not itself dedupe effects already accepted by external systems |
| Minimal Postgres + worker | Job state + effect ledger/outbox + unique keys, queue and reconciliation process | Lower infrastructure complexity for modest workloads, but explicit replay ordering, leases, failure classification and monitoring must be implemented |

The transferable pattern is **durable orchestration + external effect identity + explicit approval + reconciliation**, not a specific vendor or library.

## 4. Full failure-injection lab — proposed, not executed

Use an entirely local fake `send_campaign` API and Postgres (or SQLite), seeded 20 jobs with 2 operations each. A crash switch fires at four boundaries: before tool call; after remote commit but before client receives the response; after response but before checkpoint; after checkpoint.

For each boundary, restart the worker and replay twice. Assert: each approved operation has exactly one committed business effect, no unapproved recipients, every unknown result is reconciled before retry, and event/trace provenance remains intact. Add approval-expiry and payload-change cases. Compare a bare loop, LangGraph checkpointer workflow, and Temporal Activity workflow with **the same** data, retries, rate limits and injected failures.

| Quality / approval / cost gate | Acceptance |
| --- | --- |
| Effect correctness | Zero duplicate successful writes across test matrix |
| Authorization | Zero writes with missing, stale or mismatched approvals |
| Recoverability | All jobs settle into completed or explicitly escalated states |
| Observability | Unknown-outcome and infra failures distinguished from model/tool-quality failures |
| Cost | Track billed LLM/tool retries, duplicate provider charges, runtime/storage overhead and recovery time |

## 5. Debugging & operational traps

- **False exactly-once:** an Activity can execute twice even if Workflow history later shows one completed result.
- **Replay determinism:** nondeterministic branching inside workflow logic can conflict with recorded history.
- **Duplicate human actions:** resume with the same approval snapshot; don't re-request or reuse a consent token for a changed operation.
- **Checkpoint storage:** RAM-backed checkpointer disappears on process restart; retention, pruning and thread-ID constraints matter in real deployments.
- **Manual retry inside Activity:** can hide failure metrics and consume timeout, rather than using orchestration-native retry.
- **Poison task and reconciliation loop:** unknown provider outcome must not be classified as simple failure; use an uncertain-state queue and manual review after bounded attempts.
- **Operational economics:** don't build a distributed workflow platform for an infrequent read-only prototype. Begin with durable DB+idempotency when adequate.

## 6. Practical value

- **Learn now:** yes — core Agent runtime / distributed-systems difference between retry safety and durable progress.
- **Try now:** yes — 20-job local fault-injection lab.
- **Portfolio asset:** strong — include trace dashboard, effect-ledger schema, replay test suite and demo of preserved approval after a crash, not only a nice front-end.
- **Career relevance:** strong for AI Product, AI BizOps, FDE, production AI architecture and agent governance interviews.
- **Skip:** Temporal deployment on day one for a tiny prototype without long-running writes; focus on transferable correctness principles first.

## Primary evidence

- [Temporal: Workflow replay and determinism](https://docs.temporal.io/workflows)
- [Temporal: Activity idempotency and retry semantics](https://docs.temporal.io/activity-definition)
- [LangGraph: Persistence and checkpointers vs stores](https://docs.langchain.com/oss/python/langgraph/persistence)
- [LangGraph: Fault tolerance](https://docs.langchain.com/oss/python/langgraph/fault-tolerance)
- Reviewed 2026-11-20; original publication dates of these evergreen docs not asserted.

## 7. 2026-12-01 记录的本地实验 — Process crash × provider idempotency

证据升级仅针对下列本地微实验，不覆盖原 20-job 方案或 Temporal/LangGraph 产品实测。再次核验 [Temporal Activity Definition](https://docs.temporal.io/activity-definition#idempotency)、[LangGraph Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)、[SQLite Transactions](https://www.sqlite.org/lang_transaction.html)，复核日 2026-12-01。Temporal 明确区分完成记录与真实 Activity 重试；LangGraph 的 RAM checkpointer 不跨进程持久化。原始文档首发日未断言。

### 实验：已执行

Python 标准库 sqlite3 + subprocess；每个 fixture 新建两份独立 SQLite 文件：provider.db/effects(id integer primary key, key text unique, payload text) 和 local.db/job(done integer, receipt integer)。初始 done=0；固定虚构审批 payload approved-v1。worker 在指定位置 os._exit(77)，父进程验证退出码并重新启动 worker 两次。对照 bare（NULL key，每次插入）与 stable（固定 job1:send:recipient1，INSERT ... ON CONFLICT(key) DO NOTHING，按 key 取原 receipt）。

| Crash point | Bare: effects | Stable: effects |
| --- | --- | --- |
| before_call | 1 | 1 |
| after_remote_commit / before receipt | 2 | 1 |
| after_response / before checkpoint | 2 | 1 |
| after_checkpoint | 1 | 1 |

实际输出：8/8 fixture 断言通过（每项检查 effects 数、done=1 与 receipt 非空），8 次故障退出、16 次恢复调用；bare 的两个中间崩溃场景确实出现重复副作用，stable 四项均只有一个副作用。无真实邮件、付费模型或外部 API。复现核心：

```py
# Each fixture uses new independent provider and local SQLite DBs.
if local_done():
    return
crash_if("before_call")
provider_insert(payload, stable_key_or_null)
provider_commit()
crash_if("after_remote_commit")
receipt = provider_receipt()
crash_if("after_response")
local_checkpoint_commit(receipt)
crash_if("after_checkpoint")
# crash_if uses os._exit(77); restart process twice, assert both DBs.
```

为何有效：去重强制在拥有业务副作用的服务端完成，而不是在可能丢失状态的客户端。仅 checkpoint 无法跨两个独立提交建立原子性。实际部署需以业务操作 ID + tenant + target 为稳定 key，校验同 key 的 payload hash、保留期及重放窗口；未知结果优先查询并对账，无法确认时进入人工复核，不能擅自再次写入。

质量门：独立查 provider effects 而非仅查任务成功；审批门：当前实验固定 payload，并未测试变更、撤权、审批到期；上线前必须补足。成本门：限制重试/超时/费用；本次零付费 API，未测网络、真实计费或供应商幂等窗口。SQLite UNIQUE 是模拟机制；可迁移的是资源侧操作身份、独立结果核验、崩溃注入和 unknown 状态处理。尚未测并发、跨节点、HTTP 超时、真实 Temporal/LangGraph、原 20-job 全矩阵；不宣称 exactly-once 生产保证。

Learn now：业务提交与本地 checkpoint 的间隙；Try now：扩展 payload 冲突/过期审批/无幂等供应商；Portfolio asset：可复现 crash-recovery regression；Career relevance：企业 AI、Agent Runtime、数据产品交付；Skip：暂不为小型只读项目部署完整编排平台。

Related Concept IDs（保留）：concept:agent-runtime; concept:agent-governance; concept:agent-evaluation. Portable ID（不变）：fieldnote:2026-11-durable-agent-execution-idempotency-replay.

## 8. 2026-12-08 实验补录：审批恢复、幂等窗口与结果对账

长时间暂停之后，恢复任务不等于恢复有效授权；供应商的去重记录也可能过期。同一 operation ID 必须贯穿恢复与对账，不能把同一 key 当作永久的 exactly-once 保证。

### 文档契约与适用边界

- [LangGraph Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)：恢复会重新执行节点；把有副作用的提交与审批等待拆开，并在提交时重新验证授权和业务前置条件。
- [Stripe Idempotent requests](https://docs.stripe.com/api/idempotent_requests)：API v1 会缓存已经开始执行的请求结果（包括 500）；同 key 参数不一致会报错，至少 24 小时后记录可能被清理，清理后重用 key 可能成为新操作。API v2 的失败处理不同。
- [Temporal Activity Definition](https://docs.temporal.io/activity-definition#idempotency)：Activity 重试与资源端实际副作用去重是两个不同问题。

以上官方契约于 2026-12-08 复核，未断言首发日期；未对真实产品执行测试。

### 已记录的本地合成微实验：13/13

原研究记录报告使用 Python 标准库构造顺序执行的内存 provider、审批记录及独立 effects 查询，模拟 24 小时清理幂等缓存、48 小时审批有效期，使用 canonical JSON 的 SHA-256 绑定完整虚构 payload。每个 fixture 独立初始化。没有真实支付、邮件、外部 API 或付费调用。

| Fixture | 结果 | 最终 effects / 本轮新增 submit 调用 |
| --- | --- | ---: |
| 首次有效审批 | receipt | 1 / 1 |
| 无审批 | blocked | 0 / 0 |
| 金额修改 | blocked | 0 / 0 |
| 审批撤销 | blocked | 0 / 0 |
| 审批 49h 过期 | blocked | 0 / 0 |
| 外部报价版本变化 | blocked | 0 / 0 |
| 已提交 unknown，1h 后恢复 | reconciled | 1 / 0 |
| 已提交，25h 后盲重试同 key（对照） | receipt | 2 / 1 |
| 已提交，25h 后权威查询 | reconciled | 1 / 0 |
| 已提交，25h 后无法查询 | escalate | 1 / 0 |
| 已提交，撤权后仅对账 | reconciled | 1 / 0 |
| 权威确认从未提交且审批有效 | receipt | 1 / 1 |
| 窗口内同 key 修改金额直接提交（对照） | key conflict | 1 / 1 |

记录中的 13 项断言全部通过；对照组故意暴露重复提交。这些结果由原研究记录提供，本次公开同步未独立重跑。

### 工程设计与验收门

unknown 状态先查独立业务状态：找到唯一匹配回执则只对账；查询不可用、结果冲突或一致性不足则保持 unknown 并升级人工。仅在权威确认未提交之后，重新核验审批存在性、撤销状态、有效期、完整 payload digest 和外部版本，再允许提交。区分 resumed、approved、authorized-now、committed。

- **质量门：** 独立验收 effects，而非只查工具返回值；最终一致性查询的假 absent 不能作为重试许可。
- **审批门：** 内容变化需新审批，长暂停后重新检查权限、价格和库存；若撤权须立即生效，应在资源端提交时强制校验或条件写，避免 TOCTOU。
- **成本门：** 对重试、查询及人工处置分别设置预算与时限，不以盲重放消除 unknown。零付费调用不代表生产节费已量化。
- **可迁移性：** 稳定业务操作身份、不可变 proposal digest、资源端去重、版本前置条件、独立回执与对账；供应商的缓存期限和恢复语义必须按实际契约调整。

### 证据边界

24h 是模拟清理时点，不是 Stripe 实际清理时间的测量值。该实验没有验证并发、真实网络、审批签名与身份、资源端原子撤权、供应商权威查询能力或 Temporal/LangGraph/Stripe SDK。它与 12-01 的 subprocess 崩溃实验是两组不同的局部证据，原 20-job 全矩阵尚未完成。后续应增加并发撤权、跨租户 key 冲突、最终一致性与网络未知结果等 fixture。

Portable ID 与三项 Related Concept IDs 保持不变；这是一项研究复核，不是新外部事件。
