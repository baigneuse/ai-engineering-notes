---
id: "fieldnote:2026-11-anolisa-runtime-tokenless"
title: "Field Note — ANOLISA：Tool-output 压缩、运行隔离与可复现成本评价"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-05
source_urls:
  - "https://github.com/agentic-os-org/ANOLISA"
  - "https://github.com/alibaba/anolisa"
  - "https://developers.openai.com/api/docs/guides/prompt-caching"
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-caching"
related_ids:
  - "concept:agent-runtime"
  - "concept:context-engineering"
  - "concept:ai-finops"
  - "concept:agent-observability-trace"
evidence_status: "documented research and explicitly scoped experiments"
---

# Field Note — ANOLISA：Tool-output 压缩、运行隔离与可复现成本评价

> 精选公开工程研究。原始来源、可迁移架构、测试设计和实际执行结果分别保留证据边界。

> 
**证据状态：**2026-11-11 复核官方 GitHub README / repository；功能与收益数字均属于维护者陈述，未做独立性能或安全复现。旧地址 `github.com/alibaba/anolisa` 已重定向到 `agentic-os-org/ANOLISA`。


## 问题

Coding Agent 的工具 Schema 与 tool output 会占用上下文和费用；工程执行还存在权限、环境漂移、执行回滚和诊断困难。ANOLISA 自称 Agent 工作负载的 OS 层，但其实际价值应拆成多个可验证组件，而不是仅凭“Agentic OS”标签判断系统成熟。

## 工程分层与工作流

```txt
Agent / existing framework
    ↓ Tool schema + tool output
Token-less: deduplicate / drop empty fields / compact
    ↓ optional reversible lookup key
Model context (measure retained task evidence)
    ↘ AgentSight: trace / token / subagent / tool events
    ↘ Agent Sec Core: policy / sandbox boundary
    ↘ ws-ckpt: checkpoint / restoration
```

可独立启用 Token-less、AgentSight、SkillFS、Agent Memory、security 和 checkpoint 等组件；核心思想是对既有 Shell / Agent Framework 做侧车式增强，避免业务 Agent 全部重构。这里的“组合架构”是对官方组件说明的梳理，不代表全部组件已经完成端到端可靠集成验证。

## 实际机制与证据判断

- Tool responses 可以移除 empty/null/重复数据、过滤 `debug`/`trace` 等指定字段；被删减的数组项通过 `<<tokenless:KEY>>` 可再取回。**可恢复**不等于模型自动知道何时必须取回关键证据。
- 项目 README 报告一次任务节省 317K tokens / 40.5%，以及 tool response 65.8%、schema 47.3%、组合 62.9% 压缩；这些采用不同分母，**不能**宣称用户 API 总账单直接下降 62.9%。
- AgentSight 基于 Linux eBPF 的运行观测和检查点/安全层是特定部署环境能力；不能默认适用于任意云端、Windows 或低权限环境。
- [官方仓库](https://github.com/agentic-os-org/ANOLISA) 的 README、`AGENTS.md`、各组件指南和 `benchmark/` 才是后续独立复现入口。

## 质量门 / 成本门 / 审批门（建议实验）

1. 用 30 个真实但脱敏的工具响应建立 baseline：原始 input tokens、最终答案准确率、引用证据完整率、任务成功率、调用成本与时延。
2. 开启压缩，对照同一模型/同一任务/相同温度，记录压缩 tokens 与实际 billable tokens；按成本/通过任务而非单条输出率比较。
3. 设立不可压缩字段：错误码、权限拒绝原因、记录 ID、时间戳、数值、单位、来源 URL 与 policy decision；否则模型可能错误地判断“没有异常”。
4. 测试 nested JSON、长数组、极小对象、工具格式变更及需要从 `<<tokenless:KEY>>` 回查的任务；无法回查时必须 fail closed 或提供原始证据。
5. 当压缩对准确率/安全判断不利时回退；开启任何 shell / sandbox / checkpoint 安装前核对代码来源和权限，且需要人工批准高风险动作。

## Failure Modes / 适用边界

- 缺失值与零值被混淆，紧要日志字段被删；模型拿不到完整错误链，压缩“成功”却导致任务失败。
- 若 retrieval 机制不可用，所谓 reversible marker 只剩指针；日志/Trace 本身可能暴露密钥。
- 安装多个 runtime 组件引入权限、系统兼容和维护成本；eBPF 能观察到事件不自动等于已识别业务错误。
- 在短任务或小响应场景，压缩引入额外处理与操作复杂度，可能得不偿失。

## 工具专属 vs 可迁移

- **专属：**`anolisa` CLI、Token-less adapter、AgentSight eBPF、具体过滤规则、ws-ckpt 和 SkillFS。
- **可迁移：**evidence-preserving context compression、trace→cost attribution、fallback / reversible lookup、runtime isolation、risk-based approval。

## 用户价值

- **Learn now：**压缩机制和证据保真，而不是先学完整 Agentic OS。
- **Try now：**为已有作品中的一次 mock Agent 工具调用写“压缩前后→事实一致性→成本”的小实验；不需要实际安装该系统。
- **Portfolio asset：**Context Optimizer Evaluation & Regression Bench（明确标注自建实验）。
- **Career relevance：**AI/数据产品平台、LLM Ops、AI FinOps 和工程治理。
- **Skip：**没有 Linux sandbox 与开发机性能余量前暂不折腾 eBPF / kernel 级整合。

## 原始资料与关系

- [ANOLISA repo](https://github.com/agentic-os-org/ANOLISA)
- [旧 Alibaba 地址，现重定向](https://github.com/alibaba/anolisa)
- **Portable ID：**`fieldnote:2026-11-anolisa-runtime-tokenless`
- **Related Concept IDs：**`concept:agent-runtime`; `concept:context-engineering`; `concept:ai-finops`; `concept:agent-observability-trace`
- **Last reviewed：**2026-11-11

## 2026-12-05 复核：Compression × Prompt Cache 的非线性成本

问题：缩短工具响应或系统提示词未必降低 API 账单。缓存重用有最低长度、匹配边界和有效期，重写共享前缀或压缩到阈值以下可能失去折扣。当前 ANOLISA 仓库仍可核实其 Tokenless 组件定位；旧笔记的 317K/40.5% 原始样本数字本轮未在当前 README 找到，保留为 11-11 历史维护者陈述，不能当作当前版本基准。

架构：稳定的授权系统指令/工具 Schema/公共证据（版本化，明确 cache breakpoint）→ 动态任务和已授权 tool output（只压缩非关键字段）→ provider usage（普通输入、缓存写入、读取、输出、重试）→ 任务级正确性/证据完整率与实际账单归因。优先对动态尾部做压缩；前缀重写必须通过成本与质量双门。缓存不是长期记忆、权限验证或结果缓存。

依据：[OpenAI prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)（2026-12-05 查阅）说明新模型的最低长度、可选 breakpoint、写入与读取价格差异，并提示共享前缀未必是可重用缓存；[Claude prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) 同样说明分段、写入溢价与 TTL，具体模型费率与阈值不同。两者均是官方技术文档，而不是本项目实测。

实际本地实验（Python fractions，7/7 断言通过，零 API 调用）：仅比较 10 次请求的可复用前缀，假设 1200 tokens，压缩后 900，阈值 1024，写价 1.25、读价 0.1，以普通输入 token 等价费用计；排除相同动态尾部、输出、工具费用、质量差异。公式 C=1200×(1.25×W+0.1×(10−W))。原始无缓存 12000；900-token 压缩无缓存 9000；原始 1 写9读 2580；5写5读 8100；6写4读 9480；10写0读 15000。断言 8100\<9000\<9480 成立。即压缩 25% 后相对稳定缓存反而贵约 249%；但缓存全部重写时压缩更划算。费率为有官方文档依据的条件化模拟，不是供应商实际报价承诺，也未实测 tokenizer、模型答题质量或缓存命中。

复现实验：Python `from fractions import Fraction as F; cost=lambda w:1200*(w*F(5,4)+(10-w)*F(1,10)); assert [cost(w) for w in (1,5,6,10)]==[2580,8100,9480,15000]; assert cost(5)<9000<cost(6)`；另分别校验 1200×10 与 900×10。

质量/成本/审批门：用同模型、同任务、同数据版本对照，报告成功率、证据保留、实测 usage 分项、P95 延迟、每成功任务实际费用；冷/热缓存、超 TTL、前缀改动、Schema 改版、上下文压缩、回查失败分别测试。权限/隐私优先：不得为了缓存命中保留已撤销的证据或在不同租户间混用敏感上下文；高风险安装或付费调用需批准。失败模式：缓存写入溢价、断点不匹配、过期、动态时间戳插在前缀、压缩删掉关键记录、回查触发额外调用。工具专属：各 API breakpoint、TTL、token usage 字段；可迁移：按稳定性分层、质量/费用联合回归、版本化输入与账单对账。

Learn now：前缀缓存与压缩的成本反转；Try now：用现有 mock Agent 的脱敏 tool output 设计 30 样本对照；Portfolio asset：Cache-aware Context Optimization Bench；Career relevance：AI FinOps、Agent Harness、RAG/平台工程；Skip：目前不装全套 ANOLISA、不花费 API 验证。Related Concept IDs 保持原有 concept:agent-runtime; concept:context-engineering; concept:ai-finops; concept:agent-observability-trace。
