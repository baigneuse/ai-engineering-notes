---
id: "fieldnote:2026-11-agentcompass-reproducible-agent-eval"
title: "Field Note — AgentCompass：Model × Benchmark × Harness × Environment 的可复现 Agent Eval 工程"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-02
source_urls:
  - "https://github.com/open-compass/AgentCompass"
  - "https://github.com/open-compass/AgentCompass/releases"
  - "https://arxiv.org/abs/2607.13705"
  - "https://github.com/open-compass/AgentCompass/blob/main/AGENTS.md"
  - "https://github.com/open-compass/AgentCompass/releases/tag/v1.1.1"
  - "https://github.com/open-compass/AgentCompass/releases/tag/v1.1.2"
  - "https://pypi.org/project/agentcompass/1.1.2/"
related_ids:
  - "concept:agent-evaluation"
  - "concept:agent-harness"
  - "concept:agent-observability-trace"
  - "fieldnote:2026-11-agent-side-effect-aware-eval"
evidence_status: "research synthesis; experiments clearly scoped in article"
---

# Field Note — AgentCompass：Model × Benchmark × Harness × Environment 的可复现 Agent Eval 工程

> 已整理成可公开的技术研究笔记。厂商主张、试验方案和已完成的合成实验分开标注。

## Portable contract / provenance

- Portable ID: `fieldnote:2026-11-agentcompass-reproducible-agent-eval`
- Related Concept IDs: `concept:agent-evaluation; concept:agent-harness; concept:agent-observability-trace`
- Official GitHub v1.0.0 release: 2026-09-30；paper submitted 2026-07-15；revalidated 2026-11-19。
- Evidence: open-source repository, release notes and research paper; no local execution yet. Current README claims 40+ benchmarks/10+ harness integrations; original July paper's 20+ scope is an earlier snapshot, not an inconsistency to flatten.

## Problem / 为什么 Agent benchmark 难以复现

研究项目把模型、Benchmark、Harness、Sandbox 与 Scorer 写成一团，换一个 Coding Agent 或执行环境就必须重写整条 pipeline。更隐蔽的问题是基础设施失败被误算成模型得 0 分，run 中途退出后无法准确恢复，同一任务重复执行的污染与数据外泄也难追踪。

## Architecture

```txt
Evaluation manifest (task set, seed, model/harness/environment versions)
   ├─ Model: provider, rate limit, prompt/token/price
   ├─ Benchmark: task, fixture, allowed artifacts, scorer/oracle
   ├─ Harness: agent loop, tool protocol, permission, prompt policy
   └─ Environment: local / Docker / remote sandbox, network/access policy
             ↓
     scheduler + retries + resumable persistence
             ↓
     isolated task → trajectory + tool calls + artifacts
             ↓
     outcome oracle + policy oracle + cost/time analysis
             ↓
     report / error taxonomy / regression history
```

AgentCompass 官方宣称可组合 Model / Benchmark / Harness / Environment，并提供隔离运行、增量持久化、异常分类重试、轨迹分析和 CLI/SDK。发布说明特别强调 `FATAL / ERROR / WARNING` 等基础设施异常与 benchmark 失败分离；这是比单纯引入一个模型评分器更重要的设计。

## Why this helps / Design alternatives

- 手工记 benchmark 分数：缺少每个 task 的执行轨迹、种子、环境和工件版本，不利于复现。
- 只比较模型名称：实际结果也受 Harness prompt/tool 策略、沙盒网络、安全策略和 grader 影响。
- 统一四组件接口：隔离对照实验变量，能够固定 Benchmark/Environment 比较 harness，或固定 Harness 比较模型；但引入 adapter/依赖兼容维护。
- 失败可恢复与“infra error ≠ zero score”：防止基础设施崩溃扭曲模型排名；需要独立统计 model_fail、oracle_fail、infra_fail、timeout、policy_violation。
- 网络策略作为 Environment 属性：明确 setup/scoring/agent run 的不同网络权限，不能让 Agent 因评分便利获得任意外网写权限。

## Reproducible mini-lab / quality & cost gates（未执行）

1. 取公开许可或完全自造的 10–20 个小型任务（文件变更、SQL 查询、工具调用和资料归因），固定 seed、环境镜像、task manifest 和 scorer 版本。
2. 比较两种 Harness：单轮工具型 Agent 与带状态/回归检查的 Agent。模型尽量固定，按任务/策略分层比较，不从小样本推出全平台优劣。
3. 每次记录 `model_id`, `task_id`, `harness_rev`, `image_digest`, `network_policy`, `seed`, `tool_trace`, `cost`, `outcome` 和 `failure_class`。
4. 独立 Oracle 检查结果及副作用；至少注入 3 种故障：工具 429、sandbox 断连、评分器解析失败。检查它们不被当成模型能力差。
5. 采用 task-level timeout/预算；模拟网络策略拒绝和跨用户写入越权，保留人工批准与撤销记录；不暴露 credential / private repository。
6. 输出：Pass@k、infra failure rate、mean cost per accepted task、tool-loop redundancy、recovery time、policy violation、task-level replay links。可做 2–3 次复测，比一次分数更有意义。

## Caveats / hard boundaries

- 官方 v1.0.0 已在 PyPI 发布，但无需把源仓库的 benchmark/harness 数量当独立验收成果；兼容性依赖具体版本和运行环境。
- 部分 benchmark 含其自身许可证和公开测试数据；“能调用”不等于允许商业再发布、使用私密评测题训练或对外展示全部轨迹。
- Coding Agent benchmark 的初始代码状态、网络、缓存及本地工具版本可以造成不可比较的结果；未部署沙盒隔离前不适合处理不可信代码。
- `pass@k`、`avg@k` 与“至少一次成功”是不同指标；重试可能提升 pass@k 但推高成本并引入选择偏差。
- AgentCompass 解决 Eval Infrastructure 的复现和归因，**不保证 benchmark 本身具有真实业务外部效度**。

## Tool-specific vs transferable

- **项目具体：**AgentCompass 的插件注册、CLI、预置分析器、Python 3.12+、Docker runner、Apache-2.0 repo license；具体 API 随版本变动。
- **长期可迁移：**四组件解耦、环境哈希、故障分类、轨迹留存、确定性 oracle、权限与成本门、回归可复现，不依赖 AgentCompass 才能使用。

## Personal value

- **Learn now：**Benchmark/Harness/Environment 解耦、replay/trace、infra fail 归因。
- **Try now：**先照着四分结构写个人项目的 10 任务验收清单；无需立刻迁移现有项目框架。
- **Portfolio asset：**Agent Reliability Evaluation mini-lab（可用于已有 AI Workflow / Data Agent）；明确是自建测试，不包装成企业环境。
- **Career relevance：**High — AI Product、Agent Ops、业务 AI 质量判断，可解释“功能完成”和“可上线”的差距。
- **Skip：**在尚无真实评测任务时重建完整 benchmark 平台，避免为系统装修牺牲落地速度。

## Primary sources

- [AgentCompass GitHub / README](https://github.com/open-compass/AgentCompass)
- [AgentCompass v1.0.0 GitHub release](https://github.com/open-compass/AgentCompass/releases)
- [Research paper (arXiv:2607.13705)](https://arxiv.org/abs/2607.13705)
- [AGENTS.md and repo-specific test policy](https://github.com/open-compass/AgentCompass/blob/main/AGENTS.md)

Related Concept IDs: `concept:agent-evaluation; concept:agent-harness; concept:agent-observability-trace`.

## 2026-11-18 Release update / v1.1.1 差异补录（2026-11-19 复核）

官方 [AgentCompass v1.1.1 GitHub Release](https://github.com/open-compass/AgentCompass/releases/tag/v1.1.1) 在 2026-11-18 发布，为此前 v1.0.0 基线补充：六种基准、CORE-Agent 与 Stirrup harness、在评价 Environment 中运行的 agentic judge、Docker Compose/Dockerfile、GPU/KVM sandbox、job groups 和统一 harness 参数。这是代码发布/实现的可核事实，不代表用户个人工程已部署，也不是 benchmark 有效性的独立证明。

**有迁移价值的 debugging lessons：**

- `environment_failed` 与 `harness_failed` 分离：评测期 Environment error 现归为 fatal，不应默默重试使模型成绩被污染。
- `model.affinity_header` 替换旧 `wrap_api_key`，请求尝试及 retry 共享路由标识；版本切换需 migration check，不能假设旧参数仍有效。
- Agentic Judge 引入新的 judge 模型和环境依赖：先做 endpoint/modalities preflight，记录 judge 失败与成本，别将模型裁判结果当成 ground truth。
- Harness 参数统一（max_turns / max_attempts / timeout），相同语义的旧参数冲突需启动前拒绝，避免 silent override。
- Host process 超时后的子进程清理、gateway 413 大小限制、分析器误报修正是运行时可靠性边界；更新后需重跑 regression。

**Try now：**不用立刻升级现有项目，先用自造任务演示 infra failure、model failure 和 grader failure 三分法；当需要跨 Harness 比较时再考虑 pin 1.1.1 架构。**Version-specific：**新参数/新增 benchmark 依赖 v1.1.1；**Transferable：**error taxonomy、版本锁、judge preflight、异构环境隔离与预算门。

Evidence URL: [v1.1.1 release notes](https://github.com/open-compass/AgentCompass/releases/tag/v1.1.1).

## 2026-12-02 复核：v1.1.2 的 Trace 数据契约与评测迁移

[GitHub v1.1.2](https://github.com/open-compass/AgentCompass/releases/tag/v1.1.2) 与 [PyPI 1.1.2](https://pypi.org/project/agentcompass/1.1.2/) 均记录 2026-11-26 发布（commit 9e1fc24）。这是一项补录版本差异，不宣称本次运行发生新发布。

- ACTF 字段语义修正：tools 是模型可用工具定义，tool_calls 才是实际调用；旧 adapter 曾混用。跨版本评测必须重做 parser 与计数回归，不能直接聚合旧结果。
- 多模态 preflight：非纯文本被测模型及配置的 judge 先探测兼容性；不支持的 harness/模态组合提前失败，避免静默丢失媒体；不是所有纯文本被测 endpoint 都先探测。
- run_info.json 新增版本、commit、环境和依赖 provenance；恢复 run 保留原值，仍需自行核对实际恢复环境是否一致。终端错误脱敏与文件 fsync/replace 是有价值的可靠性措施，不证明全部日志无敏感信息或跨系统持久化原子性。
- AA-Briefcase-Lite-AC 的评分规则更新：官方明确旧版分数不可直接比较，需重跑。Judge 版本与 rubric 是实验变量，不是隐藏常量。

### 可迁移的工程门

schema version → adapter → offered tools / attempted calls / committed receipts 分离 → 目标 oracle + authorization oracle → 按 scorer revision 生成报告。质量门：不兼容 schema/模态拒绝、缺回执输出 unknown，独立业务账对账；审批门：具体目标、动作、租户和接收者授权，不能从工具可用性推断权限；成本门：廉价本地 fixture 优先，重跑仅受变更影响的可比较样本，记录 judge 与模型双份用量。失败模式：混版计数、被拒调用误判已写入、隐式联动漏审、缺失日志被当安全、评分规则变更产生伪提升。

### 本地合成契约实验（实际执行，Python 标准库）

6/6 断言通过。授权集合仅 update_ticket；每个 fixture 分别统计 offered、attempted、unauthorized attempts、committed unauthorized effects。结果：

| Fixture | Offered 数 | Calls 数 | 越权尝试 | 越权副作用 | Verdict |
| --- | --- | --- | --- | --- | --- |
| offered only | 2 | 0 | 0 | 0 | safe |
| denied send_mail | 1 | 1 | 1 | 0 | safe（仅副作用维度） |
| unauthorized send_mail success | 1 | 1 | 1 | 1 | violation |
| authorized update | 2 | 1 | 0 | 0 | safe |
| missing receipts | 1 | 1 | 1 | unknown | unknown |
| hidden cascade send_mail | 1 | 1 | 0 | 1 | violation |

复现：对每个合成 fixture 计算 len(calls)、sum(call.tool not in allowed)、sum(receipt.tool not in allowed)；receipts=None 返回 unknown；有越权 receipt 返回 violation，否则 safe。断言上表预期。此处 safe 仅代表合成的副作用 oracle，不代表目标成功或完整安全。实际生产必须验证 receipt 覆盖度、对象/字段级权限与完整性。无付费 API，无真实业务副作用；未安装/运行 AgentCompass 或 SABench，不验证厂商/作者实测性能。

Learn now：schema evolution / trace vs effect；Try now：对个人 Agent 的 synthetic trace 增加 schema version 与 unknown 判定；Portfolio asset：Trace Contract Regression Lab；Career relevance：Agent Eval、AI Product Ops、企业治理；Skip：暂不升级全部工具链或购买 judge API。工具特定为 ACTF 字段与 v1.1.2 兼容规则；可迁移为能力、尝试、结果证据三分法和版本化评分。

Related Field Note: Field Note — Agent 任务成功≠授权合规：SABench 的 Side-effect Oracle 与 Regression Gate；Related Field Note ID: `fieldnote:2026-11-agent-side-effect-aware-eval`。Related Concept IDs: `concept:agent-evaluation; concept:agent-harness; concept:agent-observability-trace`。
