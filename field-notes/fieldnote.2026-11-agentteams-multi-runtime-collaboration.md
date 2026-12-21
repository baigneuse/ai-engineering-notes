---
id: "fieldnote:2026-11-agentteams-multi-runtime-collaboration"
title: "Field Note — AgentTeams：异构 Agent 协作、人工接管与权限分界"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-20
source_urls:
  - "https://github.com/agentscope-ai/AgentTeams"
  - "https://github.com/agentscope-ai/AgentTeams/releases/tag/v1.2.6"
  - "https://github.com/agentscope-ai/AgentTeams/releases/tag/v1.2.4"
  - "https://github.com/agentscope-ai/AgentTeams/blob/main/docs/usage/worker-guide.md"
related_ids:
  - "concept:agent-control-plane"
  - "concept:agent-runtime"
  - "concept:agent-governance"
  - "concept:agent-observability-trace"
  - "debate:agent-control-plane-standard"
  - "fieldnote:2026-11-durable-agent-execution-idempotency-replay"
  - "fieldnote:2026-11-private-to-public-kb-publishing-gates"
evidence_status: "public source reviewed; partial argument reconstruction; handoff design abstracted; concurrency and end-to-end tests not run"
---

# Field Note — AgentTeams：异构 Agent 协作、人工接管与权限分界

## 阅读正文 · 2026-12-20：从共享交付物到可审计的任务交接

12-12 的研究转折是先辨认人工协调已经承担哪些编排职责，再决定是否引入平台。共享 Git 产物提供版本与交付证据，但不能自动管理任务状态。进一步的设计问题是：不同助手在独立会话或运行时工作时，如何交接任务而不传输完整上下文？

一种低成本设计是分离消息通道和持久任务账本。任务合同包含目标、获准材料范围、当前进度与验收条件；执行者按任务编号读取并记录状态、成果版本、摘要、已知限制和下一步；审查者读取相同版本后形成验收回执。任务编号标识工作，消息编号标识一次传输。重发沿用同一 task ID；续做使用新 task ID 并指向父任务。这是通用工程抽象，不是对特定私有系统的披露。

为什么两种身份都要保存？只按消息编号去重，重复派发同一任务可能被当成新任务；只按任务编号去重，无法追查每次投递是否成功。类似地，artifact version 用来定位交付物，acceptance receipt 用来证明已完成规定验收；通知“完成”不能代替成果存在和质量证据。

### 反例：稳定 ID 不提供排他执行权

两个 worker 同时读取同一 task ID 的 pending 状态，并分别开始执行。即使任务编号唯一，仍可能双重执行。需要有单一受控执行者或具备原子条件的认领机制，并在必要时处理过期认领与旧执行者；外部副作用还需独立授权及回执。这与此前关于幂等与执行权的研究相连：`fieldnote:2026-11-durable-agent-execution-idempotency-replay`。任务交接的授权不能自动扩大为外部操作授权。

| 对象 | 职责 |
| --- | --- |
| task ID | 稳定业务任务身份 |
| message ID | 某一次传输和重试的证据 |
| artifact version | 精确交付版本 |
| acceptance receipt | 独立验收状态 |
| claim/version | 认领及状态更新的并发控制 |

已有 [AgentTeams v1.2.6 发布说明](https://github.com/agentscope-ai/AgentTeams/releases/tag/v1.2.6) 提供条件版本更新和人工介入等产品机制的公开依据；此处的任务合同及并发反例是后续 AI 辅助工程分析，而非该项目已验证的行为。原研究包含非公开实施与手动记录，公开版不披露这些材料或将其用作可独立验证的证据，也不推断自动收发和长期可靠性已通过。原“人工编排”洞察的匿名归属与完整历史反论缺口保留在后文。

下一步用无外部副作用的文稿审查 mock 测试重复投递、双认领、失效成果、续做父子关系、缺回执、取消及超时。比较人工交接分钟、重复执行率、经验收成果数量、实际费用及维护开销。尚未运行该矩阵；若人工协调没有成为瓶颈，不必先引入重型调度器。预算、认领、授权、成果版本和验收是各自独立的约束，不能用单一 task ID 代替。


---

## 历史公开研究档案（截至 2026-12-12；其中的状态以当时为准）
> 精选公开工程研究。原始来源、可迁移架构、测试设计和实际执行结果分别保留证据边界。

> 
**证据状态：**官方开源仓库、Worker 指南和 2026-11-08 v1.2.6 Release Notes 已复核；功能属于项目发布说明，未独立运行或审计。


## 问题与为什么值得研究

不同团队已有不同 Agent runtime（OpenClaw / QwenPaw / Hermes / 实验性 DeepSeek Harness）。把它们全部改写成一个框架成本高；仅靠群聊又难统一任务状态、权限、凭证、人工介入和回滚。AgentTeams 提供一个可审查的多 Agent 协作样本，而不是验证了某个产品已经是行业标准。

## 架构 / 可迁移工作流

```txt
Human / Dashboard (Identity / Role)
     ↓ Matrix room & project request
Manager / Team Leader  →  TeamHarness task state + audit
     ↓ assignment and version-controlled updates
Worker containers (runtime adapters)
     ↓ tools via MCP / controlled gateway
External systems  →  artifacts / traces / failure events
     ↑ human pause / approve / edit / resume
```

- **Control Plane：**Manager / Controller 负责资源和 Worker 生命周期；Team Leader 应协调任务，而非拥有其他 Worker 的管理权。
- **Data Plane：**Worker 在自身 runtime 执行；Matrix 提供人可加入的通信房间，网关集中处理模型与外部凭证，文件区与共享存储完成交付物交换。
- **State / Concurrency：**项目与任务需要状态转换历史、版本条件更新、Loop budget、人工 intervention；否则并发回复可能覆盖更新状态。
- **Observability：**把 task→turn→model request→tool call 关联起来；以“消息已发出但 Agent 无回应”为诊断样本区分消息送达、权限拒绝、Worker readiness 和执行失败。

## 近期证据与工程限制

2026-11-08 官方 [v1.2.6 release](https://github.com/agentscope-ai/AgentTeams/releases/tag/v1.2.6) 明确描述：Dashboard v1.4.0、可选的 QwenPaw/Hermes 原生 Trace、暂停恢复、人工事项 inbox、模型授权服务端校验、存储同步和升级预检。实验性 DeepSeek Harness Worker v0.1.1 不等于生产可靠。此前 [v1.2.4 release](https://github.com/agentscope-ai/AgentTeams/releases/tag/v1.2.4) 还明确提醒：状态持久化不等于所有异常均可自动恢复，实验性运行时缺少完整 E2E 验证。

## 质量 / 成本 / 人工审批门

1. 定义同一个任务的唯一 ID，记录人类委派、Worker 接受、工具动作、产物、验收结果；工作流失败时能按 ID 追溯。
2. 测试失联、消息乱序、双重批准、重复提交、配置漂移、部分 Worker 停机；要求幂等状态转移与失败后人工接管。
3. 接入最小权限网关；验证 Worker 不会从日志、工具回显或共享目录拿到真实密钥。模型授权应由服务端拒绝非法变更，不仅是前端限制。
4. 每个任务设置 token / runtime / retrial budget；评估成本按“经人工验收的成功任务”而不是按启动次数。
5. 对外部写入（发信、删文件、改客户资料）保持逐动作审批及审计；把无需审批的只读动作和高危动作分级。

## Failure Modes / 替代方案

- Room 协作≠真实权限隔离；聊天记录≠完整 Trace；暂停派发≠停止所有进行中的外部副作用。
- 大量 Worker 可能引发消息循环、任务竞态和上下文污染；统一 gateway 也可能变成集中故障点。
- 如果只有一个 Agent 和简单串行流程，用普通 workflow engine/队列更廉价；不要为了“多 Agent”而引入多容器、Matrix 与额外运维。

## 工具专属 vs 可迁移

- **专属：**Matrix 房间、TeamHarness、QwenPaw/Hermes adapter、AgentTeams Controller 的 CLI/CRD、Dashboard 版本组合。
- **可迁移：**角色边界、版本化 task state、credential boundary、human interrupt、artifact provenance、trace correlation、budget+approval gate。

## 工程学习价值

- **Learn now：**研究 manager/worker 权责分离、任务状态机、Matrix 消息故障、E2E 授权。
- **Try now：**仅在隔离 sandbox 用两个 mock workers 测试“任务分派→失败→人工批准→重试”，不需要先搭完整生产集群。
- **Skip：**短期不追多运行时兼容细节和未经验证的吞吐/安全宣传。

## 来源与可迁移关系

- [官方项目](https://github.com/agentscope-ai/AgentTeams)
- [Worker architecture / guide](https://github.com/agentscope-ai/AgentTeams/blob/main/docs/usage/worker-guide.md)
- [2026-11-08 release](https://github.com/agentscope-ai/AgentTeams/releases/tag/v1.2.6)
- **Portable ID：**`fieldnote:2026-11-agentteams-multi-runtime-collaboration`
- **Related Concept IDs：**`concept:agent-control-plane`; `concept:agent-runtime`; `concept:agent-governance`; `concept:agent-observability-trace`
- **Related Debate IDs：**`debate:agent-control-plane-standard`
- **Initial review：**2026-11-11

## 2026-12-12 · 认知分支：先识别编排机制，再决定是否引入编排平台

### 问题、前提与转折

11-11 初版从异构 runtime 的组织机制出发：既有工具如何协作，是否必须统一框架或自建平台？随后出现一个改变问题前提的洞察：由人分派各 AI 的任务，并以版本化成果物进行交接，本身就构成一种人工多 Agent 编排，而非尚未开始编排。由此应先问哪些协调职责已由人和共享工具承担、哪些责任缺失，再问需不需要机器调度器。

概念区分：Human-orchestrated Multi-Agent Collaboration 由人决定顺序、交接和验收；共享 Git 产物提供工程状态与版本，共享知识层保存决策与证据。与 Blackboard Architecture 有相似处（参与者通过共享成果物协作），但这只是结构类比，不证明既有流程具有形式化黑板系统的控制机制。

这一问题重构来自研究参与者的原创洞察，AI 辅助完成命名与结构化映射；不是 AgentTeams 项目提出的原始结论。历史讨论中已知的重要约束是 API 费用及自建成本。后续关于框架和开发方式的完整答复及反论未取得；本条仅部分恢复论证，不能宣称这些分支已经结案。私人对话原文和锚点不公开。

### 公共证据：机器编排究竟替代什么？

[AgentTeams v1.2.6 发布说明](https://github.com/agentscope-ai/AgentTeams/releases/tag/v1.2.6)（2026-11-08）描述了暂停/恢复任务派发、循环预算、结构化人工处理、条件版本更新、通知送达结果及服务端模型授权。它们分别对应人工协调中的调度、中止、预算、交接竞态、接收确认与权限检查。[Worker Guide](https://github.com/agentscope-ai/AgentTeams/blob/main/docs/usage/worker-guide.md) 描述独立 Worker 通过 Manager/Matrix 通信、共享存储、AI Gateway 和 MCP 接入。后者是可变的 main 文档，不能把今天的 runtime 支持追溯成 v1.2.6 当时的能力。

以上是项目自身公开说明，12-12 已复核；未独立运行或审计，不构成自动编排效率、可靠性或安全性的实测证明。

### 新分析：替代路径与失败条件

- Git commit 可以固定交付物，但不自动成为统一任务状态；共享知识层也不能自动充当执行状态机。
- 两个 Agent 同时依据旧 commit 修改、通知完成而产物缺失、只看最终 diff 而漏审测试或权限，都可能使协作失败。
- 人工调度适合低频、角色明确的流程，减少额外基础设施和权限复杂度；反面是注意力、延迟、交接错误与人为协调成本。自动 Manager 只有在可量化的协调负担足以抵消运行时、观测和维护成本时才有明确收益。这个成本阈值是待验证的判断，不是已测定的规律。
- 自动化同样需要版本检查、人工接管、权限边界及真实产物验收；订阅内交互不代表外部 API 免费，也不保证异构 runtime 互通。

### 下一步：同一组任务的可审计对照（设计，未执行）

用无外部副作用的 mock 项目：人工分派 task_id、base commit、验收条件 → Agent A 独立分支交付 commit、测试结果与已知限制 → 人或 Agent B 按准确版本审查 → 人批准合并 → 知识层仅保存可复用决策与证据。随后加入条件版本更新、幂等交接、失败队列及预算，最终在相同任务集上比较人工串联与自动 Manager。

| 验收场景 | 应观察的证据 |
| --- | --- |
| 错误 base commit、并发修改 | 拒绝陈旧状态或显式解决冲突 |
| 重复交接 | 同一 task_id 不重复提交 |
| 已通知但缺少 artifact | 不标记验收完成 |
| 测试失败或未批准写入 | 阻止合并，保留原因 |
| 成本与质量比较 | 经验收成功数、人工交接分钟、实际模型费用、运维时间 |

最小权限及共享区限制独立于调度方式。未经授权的外部写入不得执行。工具专属：Matrix、TeamHarness 和 runtime adapters；可迁移：任务标识、版本基线、交接证据、审批、成本和验收门。相关延伸：`fieldnote:2026-11-durable-agent-execution-idempotency-replay`（恢复与副作用证据）及 `fieldnote:2026-11-private-to-public-kb-publishing-gates`（发布验收）。

**当前证据边界：** 初版及论证转折保留；新分析与历史已知片段分开，完整历史反论仍缺。实验未执行，未完成跨模型实际复用测试。此处不主张人工或自动编排普遍优越。
