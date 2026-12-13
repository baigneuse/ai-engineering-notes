---
id: "fieldnote:2026-11-loongsuite-pilot-agent-telemetry"
title: "Field Note — LoongSuite Pilot：跨 Coding Agent 采集、隐私与追踪质量门"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-13
source_urls:
  - "https://github.com/alibaba/loongsuite-pilot"
  - "https://github.com/alibaba/loongsuite-pilot/blob/main/docs/overview.md"
  - "https://github.com/alibaba/loongsuite-pilot/blob/main/docs/output-event-schema.md"
  - "https://github.com/alibaba/loongsuite-pilot/blob/main/docs/agent-onboarding.md"
  - "https://github.com/alibaba/loongsuite-pilot/blob/main/docs/http-output.md"
related_ids:
  - "concept:agent-observability-trace"
  - "concept:agent-evaluation"
  - "concept:ai-finops"
  - "fieldnote:2026-11-durable-agent-execution-idempotency-replay"
evidence_status: "official-document-contract; local synthetic fault injection recorded (5/5); Pilot integration not tested"
---

# Field Note — LoongSuite Pilot：跨 Coding Agent 采集、隐私与追踪质量门

> 工程笔记精选公开。资料引用、厂商声明、建议实验与实际实测均保持来源与边界区分。

> 
**历史队列复核：2026-11-10｜证据：官方开源仓库与技术文档（A，项目能力声明；未独立实测）**

不是“让 Agent 变聪明”的框架，而是跨 Coding Agent 的本地 telemetry 采集和格式归一化层。重点研究 **能观察到什么、观察不到什么、哪些字段不能拿默认值填假数据**。


## 1. 解决的实际问题 / Problem

Claude Code、Codex、Cursor 等 Coding Agent 各有自己的 hook、session、日志结构。只看最终代码差异，很难定位失败是模型推理、工具调用、重试，还是上游上下文；不同 Agent 的 Token 成本也难直接比较。LoongSuite Pilot 解决的是**采集与归一化**，不是自动完成评价，也不是保证安全的拦截器。

## 2. 可复用工作流 / Architecture

```txt
Supported coding agents
  ├─ hooks / plugins
  └─ native logs / local session files
          ↓
Local discovery + collector (LoongSuite Pilot)
          ↓
Normalize → shared GenAI event schema
  ├─ llm.request / llm.response
  ├─ tool.call / tool.result
  ├─ skill.use / tool.approve
  ├─ time_unix_nano / observed_time_unix_nano
  └─ trace_id / span_id / parent_span_id (when available)
          ↓
Privacy capture policy + masking
          ↓
Local JSONL | HTTP | SLS | OTLP traces
          ↓
Dashboard / post-hoc query / eval dataset / audits
```

系统内建本地 Dashboard；JSONL 为默认出口。仓库文档披露跨 Agent 的支持矩阵和 Windows 专门支持表：**通用支持不意味着特定 Windows 客户端已获得官方测试**。对无法暴露精确 token 的 Agent，该字段可以缺失，不能补“0”当作免费调用。

## 3. 为什么有效 / Mechanism

关键不是模型，而是 **anti-corruption layer**：把异构采集格式投影成稳定事件合同，并以 session / turn / span 关联。业务问题才能从“哪个助手回复更好”具体化为“哪类工具失败、重试多、每次成功任务成本多少”。事件时间与采集时间分离，避免把延迟上报误认为事件发生在后来。

Pilot 可将 local-first 采集与远端观察后台拆开；HTTP/SLS/OTLP 是可替换的出口，而不是产品的核心价值。

## 4. 质量门、成本门和审批门

- **Gate A · coverage：**先选一个受支持 Agent，跑 3 个已知任务，确认 input、request、tool call、result 的期望事件出现；必需字段与推荐字段分别统计覆盖率。若代理没有 usage，不填零、不脑补费用。
- **Gate B · privacy：**默认先禁用敏感正文采集，只检查元数据；审查 prompts、tool arguments、tool results、user/session metadata 的脱敏。对远端 HTTP/SLS 启用单独授权，先 local JSONL 验证后再导出。
- **Gate C · trace link：**核对同一任务的 session/turn、span 父子关系、时间戳以及重试记录。上游 traceparent 是可选、按客户端支持的 fail-open 功能，不能假设子 Agent、PowerShell、MCP 工具全能串起来。
- **Gate D · operating cost：**量化采集CPU/内存、日志增长、保留天数、导出频率。可用 “observed usage coverage” 而非只看 token 总量评价数据质量。
- **Gate E · installation approval：**安装会部署 hooks/plugins，须先审查脚本、影响范围和回滚路径；不在工作设备或客户仓库上擅自安装。

## 5. Failure Modes / 失效边界

1. 新 Agent 版本改变原生日志结构，导致静默漏数；应保存 adapter version、做兼容回归。
2. 多 Agent 事件 schema 看似统一，但丢失 Agent 特有语义：保留扩展字段与来源类型，不把“标准化”误作完全等价。
3. 事件缺失 / 采集器失联被误判为“没有调用”或“Token 为零”；区分 not observed、unsupported、zero。
4. content masking 漏掉路径、用户标识、session key 等元数据；敏感信息不只在 message body。
5. 工具“成功返回”不等于用户目标成功，必须另接终态验证 / Eval。
6. 一键脚本与背景进程增加维护负担；如本机资源有限，优先读架构和 schema，再考虑隔离环境实装。

## 6. Tool-specific vs transferable

**工具特有：**LoongSuite Pilot 的各 Agent hook、`agents.d/`、安装方式、JSONL 目录、SLS、Windows matrix、Node 版本要求。

**可迁移：**Agent-agnostic event contract、事件时间 vs observed time、trace linkage、必需/可选字段覆盖率、privacy-by-default、local-first、observability 与 quality eval 解耦。

## 7. 最小复现实验（尚未执行）

在隔离测试机上选 1 个工具、2 个正确任务 + 1 个可控失败任务。收集 JSONL → 检查 event coverage → 制成 trace timeline → 手工给 outcome/compliance/latency 打标签 → 对比“仅最终答案”与“含轨迹”的故障定位能力。**本条仅为研究方案，尚未执行。**

## 8. 学习与应用价值

- **Learn now：高。**先学 telemetry schema、span 关联和缺失值语义。
- **Try now：低至中。**资源受限时，不建议常驻更多进程；在隔离环境试验更合理。
- **Portfolio asset：中高。**可做 Agent Trace Inspector，比较多种编码助手的工具轨迹、重试与成本覆盖率。
- **工程关联：**连接 AI 运维、评测、治理与成本管理。
- **Skip：跳过盲目全量记录私有 Prompt、把 Star/营销表述当性能证据、急于连接 SLS 收费服务。**

## 9. 证据与关联

**Portable ID：**`fieldnote:2026-11-loongsuite-pilot-agent-telemetry`
**Related Concept IDs：**`concept:agent-observability-trace`; `concept:agent-evaluation`; `concept:ai-finops`
**Evidence：**官方仓库和文档证实项目及公开声明的功能；本地可靠性、具体开销和隐私覆盖未独立实测。初版发布日期未从原始来源稳定核实，不作为 Event Date。

- [Official repository](https://github.com/alibaba/loongsuite-pilot)
- [Product overview](https://github.com/alibaba/loongsuite-pilot/blob/main/docs/overview.md)
- [Output event schema](https://github.com/alibaba/loongsuite-pilot/blob/main/docs/output-event-schema.md)
- [Agent onboarding — quality gates](https://github.com/alibaba/loongsuite-pilot/blob/main/docs/agent-onboarding.md)
- [HTTP export / privacy](https://github.com/alibaba/loongsuite-pilot/blob/main/docs/http-output.md)
- Related: Agent Observability & Trace · Agent Evaluation.

## 10. 2026-12-13 复核分支：采集 checkpoint 不等于持久化交付

### 问题、前提与判断修正

11 月 10 日的研究以官方文档为基础，关注跨 Agent 事件合同、缺失值语义与采集覆盖率；当时未实际安装 Pilot。此次将问题进一步拆开：一个能够恢复读取游标的 collector，是否也能证明已读事件全部抵达持久化 sink？早期讨论材料和精确历史锚点不完整，因此不重建未取得的反论或个人贡献。以下新分支是 AI 辅助技术复核与实验设计，不是独立产品实测。

2026-12-13 复核了 [Agent onboarding](https://github.com/alibaba/loongsuite-pilot/blob/main/docs/agent-onboarding.md)（公共文档 blob `9d18bbf41b090c13860228e669a1a34dd4741a45`）和 [Output event schema](https://github.com/alibaba/loongsuite-pilot/blob/main/docs/output-event-schema.md)（blob `6964d98067c9e8a302b37b6a4bca13741af41ac9`）。日期是文档复核时间，不是功能首次发布日。

- **来源声明：** 共同 input 生命周期在 BaseInput 将批次送入 InputManager 队列后保存输入状态，并不等待 flusher 的确认。指南承认崩溃边界可能产生少量遗漏或重复，并主张保持各 adapter 的交付语义一致。这是明确的项目取舍，而非此次发现的产品 bug。
- 指南同时要求区分未观察到与已删除：不完整扫描或 I/O 错误保留 checkpoint；确认文件替换或截断后才重设游标；半条 JSONL 不能被当成已消费的完整记录。首次发现历史数据是回放还是基线化也必须明确。
- Schema 中的 `agent_turn` 表示观察范围仅到 Agent 输入或 turn 边界，并非没有发生模型或工具执行的证明。Qoder 子任务的关联依赖原生身份；证据不足时保持未关联，而不是按时间邻近猜测。

**推导：** 源记录存在、已读、已排队、sink 已持久化和下游可查询是五个不同状态。如果先持久化 checkpoint、再写入 sink，二者之间的崩溃可能使重启后跳过尚未交付的数据。反向排序则可能产生重复；稳定事件 ID 与资源端去重有助于处理重放。因此，游标已追上文件或者 trace 看起来完整，都不是审计无遗漏的充分证据。

**取舍：** 开发诊断可以接受明确界定的损失窗口；成本归因、合规审计等更高风险用途需要独立的交付合同、覆盖率和对账证据。没有理由为所有低风险遥测默认引入高成本的可靠消息基础设施。

### 已记录的本地合成故障注入（5/5 预期断言）

2026-12-13 的研究记录包含一次 AI 设计并执行的 Python 标准库微实验（tempfile、sqlite3、subprocess），此公开同步未重新运行。两个独立临时数据库各有 checkpoint（off=0）与 events（id 为主键）；子进程用退出码 77 模拟进程突然终止。父进程核对退出码、启动两次恢复进程并独立查询持久化状态。另外以临时 JSONL 文件测试完整记录与半条追加记录。

| Fixture | 记录的观察值 |
| --- | --- |
| 对照：先提交 checkpoint、写 event 前崩溃 | off=1；events=0；恢复两次仍遗漏 |
| 实验组：event 与 checkpoint 同一 SQLite 事务，commit 前崩溃 | 恢复两次后 off=1；events=1 |
| 第一条完整 JSONL + 第二条未完成 | off=9；第二条未消费 |
| 补齐第二条并追加换行 | 仅消费第二条，offset 到文件末尾 |
| 再读文件末尾 | 0 条，无重复 |

复现逻辑：对照先 commit(offset)，在 insert(event) 前退出；实验组 begin → insert(event) → update(offset) → commit 前退出，重启发现 off=0 后正常重做并提交。读取 JSONL 时以字节偏移 seek，只解析截至最后一个换行的完整记录，并据完整字节数推进 offset。

五项断言包含对预期失败的正确识别，不代表两种交付策略均正确。实验没有安装或运行 Pilot，没有测其源码、真实 hooks、多进程 spool、跨系统 sink、断电/fsync、真实开销或隐私覆盖；不能据此估计 Pilot 的实际损失概率。第 7 节真实三任务测试仍未执行。

### 迁移设计与下一步

native event → parser（文件世代与完整记录）→ stable source/event identity → durable inbox/outbox + checkpoint（同库事务或明确 ACK）→ sink 幂等 upsert → 独立计数与覆盖率对账 → evidence dashboard。

同一 SQLite 事务不等于跨服务 exactly-once；跨服务仍需定义重投递、资源端去重、确认及对账。后续应分别测试轮转、同路径替换、队列饱和、权限错误、隐私删除、保留期限、部分采集以及真实资源消耗。质量门应区分遗漏、重复、未关联、无权限及 unknown；不完整扫描不删除 checkpoint，远端交付不可确认时不声称审计完成。成本门记录磁盘增长、CPU/内存、持久化延迟与积压；安装 hook、读取历史、保留正文、远端导出需要分开授权，优先使用合成数据。

**证据状态：** 公共文档合同已核对；局部合成实验有研究记录；真实产品集成与跨模型复用测试未执行。保留原判断及其边界，历史材料缺口仍待补充。

**Related Field Note ID：** `fieldnote:2026-11-durable-agent-execution-idempotency-replay`（交付边界与重放语义的类比，非相同系统的实验证明）。
