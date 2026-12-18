---
id: "fieldnote:2026-11-durable-agent-execution-idempotency-replay"
title: "Durable Agent Execution：Replay、幂等写入与崩溃恢复"
type: fieldnote
category: "Agent / Runtime"
status: "selected-public-mirror"
last_reviewed: 2026-12-18
published_mirror: 2026-12-07
evidence_status: "Source-reviewed; three partial local experiments documented, not independently re-run; production unverified"
source_urls:
  - "https://docs.temporal.io/workflows"
  - "https://docs.temporal.io/activity-definition"
  - "https://docs.langchain.com/oss/python/langgraph/fault-tolerance"
  - "https://docs.langchain.com/oss/python/langgraph/persistence"
  - "https://www.sqlite.org/lang_transaction.html"
  - "https://docs.langchain.com/oss/python/langgraph/interrupts"
  - "https://docs.stripe.com/api/idempotent_requests"
  - "https://docs.temporal.io/activity-definition#idempotency"
  - "https://docs.temporal.io/encyclopedia/detecting-activity-failures#what-happens-to-an-attempt-that-times-out"
  - "https://etcd.io/docs/v3.6/learning/api/#transaction"
related_ids:
  - "concept:agent-runtime"
  - "concept:agent-governance"
  - "concept:agent-evaluation"
---

# Durable Agent Execution：Replay、幂等写入与崩溃恢复


## 导读：超时之后，旧执行者为什么仍能改变业务状态？

2026-12-18 研究重构。假设某个 Agent 获批向客户发放一次价值 100 单位的虚构优惠。它需要记住自己走到了哪一步，还需要保证优惠不会被重复发放，并且只有仍被授权的执行者才能发放。三个要求分别针对工作流进度、业务副作用和执行权，不能用同一个成功标志替代。本文保留 11 月 20 日原方案及 12 月 1 日、8 日实验档案，并新增接管与撤权的反例。

### 从重试安全走向执行权安全

最简单的写入流程在远端接口提交之后、本地记录完成之前存在故障窗口。即使 checkpoint 持久化得很好，恢复时也可能不知道远端是否已成功。12 月 1 日的两库实验说明，必须在拥有最终副作用的资源端识别稳定业务操作 ID，才能让重复调用返回同一效果。12 月 8 日又说明，去重窗口并非无限，长暂停还会使先前的审批失效。相同 ID 若对应不同批准内容，应视为冲突；结果未知时先对账，而不是重跑。Stripe API v1 的[幂等契约](https://docs.stripe.com/api/idempotent_requests)提供了有限保留期的具体例子；它不是永久业务唯一性保证。

但即使现在权威查询返回没有优惠记录，也不能证明另一个执行者不会在稍后提交。以 A 已读取无记录后停顿为例：系统认为 A 超时，令 B 接管，A 此时恢复。无去重时两次请求都可能生效；有稳定 key 时只会生效一次，但如果 A 抢先，B 会被去重拒绝。假如接管意味着旧执行权已撤销，这个唯一结果依然不合规。若业务明确允许仍持同一有效审批的多个尝试代表同一操作，则单纯接管未必要求执行者隔离；引入 fencing 的理由来自实际业务授权契约，而非框架名称。

[Temporal Activity failures](https://docs.temporal.io/encyclopedia/detecting-activity-failures#what-happens-to-an-attempt-that-times-out) 明确区分服务端的超时状态与 worker 实际停止：重试可能与旧尝试重叠，迟到的完成上报可能被丢弃。各 SDK 的取消处理有所不同；heartbeat 和下游调用超时有助于控制旧任务，却不能撤销已发生的外部写入。[LangGraph Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts) 描述的节点恢复也会重新运行暂停点之前的代码。以上是文档契约，非产品实测。

### 将执行资格判断放在最终提交边界

若接管必须撤销旧执行资格，可由可信控制层分配递增的 epoch（执行世代）。A 持 epoch 1，接管后 B 持 epoch 2。请求携带租户、稳定操作 ID、批准内容及执行世代。在资源端同一个受保护的事务内，校验当前授权状态、epoch、批准内容与业务条件，然后才进行唯一性写入。

只在调用侧先检查权限再调用一个不验证该权限的 API，仍然存在检查与使用之间的竞态（TOCTOU）。[SQLite 事务](https://www.sqlite.org/lang_transaction.html)允许在单数据库内串行化写事务；[etcd v3.6 Transaction](https://etcd.io/docs/v3.6/learning/api/#transaction)也支持在其键值存储内原子比较条件并执行操作。但在 etcd 中更新 epoch 并不自动约束另一个 SaaS 的 HTTP 写入。外部服务若不支持条件提交或可信执行权校验，就不能声称严格即时撤权；需结合其实际幂等契约、等待在途请求收敛、独立对账与必要的人工作业。补偿本身是新的副作用，需要独立授权。模型不得自行提高 epoch。

换成内容发布任务，文章 ID 可以防止重复发布，却不一定能阻止撤回批准后旧 worker 抢先发布。只有最终发布端能核验有效批准版本时，才具备相同的 fencing 迁移条件。这是理论示例，不是实际部署记录。对没有副作用的短任务，通常没有必要引入完整分布式协调系统。

### 2026-12-18 反例实验：唯一性与授权合规分离

原研究记录报告已运行 Python threading.Event、独立 SQLite 3.46.1 连接的确定性调度实验；主线程承担 B 及权威状态更新，A 在线程中执行。每个 fixture 建立独立数据库，初始 authority(epoch=1, allowed=1)，effects 包含 attempt、op、payload；固定虚构 tenant t1、op1、payload=100。A 先读取无记录及旧授权，通知主线程后等待。主线程修改 epoch 为 2，并按场景决定 allowed 与 A/B 顺序。除无去重对照外，effects 使用 UNIQUE(op)。每次提交开启 BEGIN IMMEDIATE；严格组在事务内重新读取并校验 allowed 与 epoch，非严格组使用缓存授权。使用 INSERT ... ON CONFLICT(op) DO NOTHING 识别重复；检查返回状态和最终写入者，而不仅是记录数量。

| 策略与调度 | A / B 返回 | 最终效果的执行者 |
| --- | --- | --- |
| 无去重，B 先提交 | committed / committed | B、A |
| 稳定 key，B 先提交 | duplicate / committed | B |
| 稳定 key，已被接管的 A 抢先 | committed / duplicate | A（按实验规则违规） |
| 同库原子授权与 epoch 检查，A 抢先 | blocked / committed | B |
| 稳定 key，撤销审批后 A 恢复 | committed / 未执行 | A（按实验规则违规） |
| 同库原子授权与 epoch 检查，撤权后 A 恢复 | blocked / 未执行 | 无 |

记录为 6/6 项预期断言通过，包括对照组中的错误行为；公开同步未独立重跑。超时由显式调度模拟，而非 SDK 定时器实测。固定 payload，因此没有验证不同 payload 冲突；也没有测试网络、分布式签名、独立审批服务同步、并发压力、真实 Temporal/LangGraph 或供应商幂等缓存。

### 判断修正、验收与后续

先前的权威 absent 查询是判断是否需要继续处理的依据，但不能单独证明新提交获准或排除在途写入。本轮的关键修正是：独立业务终态验收要同时检查数量、操作身份、批准内容、提交时执行资格和回执。在结果 unknown 时，找到匹配的既有回执则只对账；无充分证据时保留 unknown 并升级处理。费用边界应覆盖在途调用、重试、对账及人工处置，而不是只统计成功。

下一步验证同 key 不同 payload、跨租户、假 absent、事务失败及真实 SDK 的取消传播。完整 20-job × 2 operations 矩阵仍未执行，三次局部实验不能相加冒充该矩阵。

证据与归属：本轮新增追问、接管模型、反例和迁移示例属于研究分析；产品机制来自上述公开官方文档，6 项结果来自既有本地实验记录。原历史讨论及完整实验脚本未取得，不重建虚构的原始反论或归属。公开来源复核日 2026-12-18，文档首发日期未断言。研究门部分满足；阅读门仅静态检查，未进行读者反馈或跨模型复用验证。

## 历史研究档案（2026-11-20 至 2026-12-08）

以下为此前已公开的历史版本内容；以日期识别证据边界，不将早期“未执行”状态视为本日状态。历史关于恢复审批与权威 absent 的说明，须结合上文新增的实时授权与在途执行者边界理解。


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

Learn now：业务提交与本地 checkpoint 的间隙；Try now：扩展 payload 冲突/过期审批/无幂等供应商；Skip：暂不为小型只读项目部署完整编排平台。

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
