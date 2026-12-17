---
id: "fieldnote:2026-11-anolisa-runtime-tokenless"
title: "Field Note — ANOLISA：Tool-output 压缩、运行隔离与可复现成本评价"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-17
source_urls:
  - "https://github.com/agentic-os-org/ANOLISA"
  - "https://github.com/alibaba/anolisa"
  - "https://developers.openai.com/api/docs/guides/prompt-caching"
  - "https://platform.claude.com/docs/en/build-with-claude/prompt-caching"
  - "https://agentic-os.sh/docs/user-guide/tokenless/"
related_ids:
  - "concept:agent-runtime"
  - "concept:context-engineering"
  - "concept:ai-finops"
  - "concept:agent-observability-trace"
evidence_status: "documented research and explicitly scoped experiments"
---

# 为什么 Agent 的工具输出变短了，账单却可能更贵？

2026-12-17 阅读版重构：工具结果压缩、宿主交接契约与缓存计费。基于 11 月 11 日的公开来源研究及 12 月 5 日缓存实验。历史完整论证材料缺失；以下新研究解读不冒充历史对话回填。

## 从一个订单分析任务开始

设订单 API 返回十条记录，另有诊断信息与空值。若任务只是计算金额总和，把全部 JSON 交给模型虽然简单，却会增加输入量，尤其在多轮重复使用时。也可以直接在数据库或普通程序中汇总，将金额、口径、数据版本和明细引用返回给模型。后者在单纯聚合场景更直接；若需要调查异常、切换维度或审计，仍需能够获得完整相关记录。是否引入压缩层，应由真实任务的证据需求决定。

[ANOLISA](https://github.com/agentic-os-org/ANOLISA) 的维护者描述了一组可选的 Agent 运行层能力：AW 连接 Agent 和 Provider，Tokenless 优化工具内容，AgentSight 观测运行，其他组件负责恢复及隔离。组件能力和宿主适配必须分别验收，不能从组合架构推断端到端生产可靠性。

## 压缩并不总是同一种操作

一种优化只改变表示，例如去掉 JSON 缩进，解析后的对象不变。另一种缩减返回部分记录，并把原始记录放在 Stash（暂存层），提供恢复入口；模型实际看到的已不是全集。还有一种通过命令改写或工具定义优化减少输入，它改变调用或交接链，必须确认没有丢失必要事实。

这里需要修正 11 月旧记录：[Tokenless User Manual](https://agentic-os.sh/docs/user-guide/tokenless/) 当前将 JSON 诊断字段、null 和空值保留为默认契约；不能继续把历史 README 的过滤示例当成当前行为。普通结构化响应和文件读取有不同处理条件。大数组缩减需要原始数据暂存；恢复受有效期、容量、存储路径、宿主及授权约束，某些形式的压缩也不可逆。以上是维护者文档描述，不是安装验证。旧报告的压缩率及任务节省数字仍是历史样本，分母不同，不能直接换算为全会话账单。

考虑一个独立构造的反例：十条订单中九条金额为 100，中间一条为 70，真实总额为 970。如果简单缩减器只保留头尾各两条，样本总额是 400。即使原始十条仍可回查，模型也可能误把样本当成全集。这不是 Tokenless 实际选样算法或已证实的产品故障。

解决方法不是要求模型猜得更准确，而是在接口契约标注 partial、原始记录数、来源版本及回查状态。全量聚合由权威计算接口或完整快照提供；恢复失败时，不把部分证据当作完整结果。

## 宿主为什么可能使压缩无法生效？

独立压缩程序能产生短文本，不代表宿主会把短文本送给模型。如果插件只能追加信息，原工具结果仍在上下文中。现行 Tokenless 手册的适配器说明将 Codex 与可替换工具结果的宿主区分：Codex 当前不支持该 PostToolUse 响应替换和 TOON 路径，命令改写是另一项能力。若掌控应用的工具调用链，则可以在应用层构造模型实际接收的结果，不必依赖某个宿主插件。

这构成一个可迁移的工程检查：定位真正的数据交接点，再确认中间件是否具有替换、观测、阻断权限。独立组件功能存在不等于最终输入已改变。

## 缓存如何让费用方向反转？

Prompt cache 复用相同请求前缀的计算状态，而不是保存答案或验证授权。[OpenAI prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching) 解释了前缀匹配、缓存断点及按模型区分的计费；[Claude prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) 还说明最小长度依模型变化，首次响应开始后缓存才可供并发请求复用。因此不能用一个固定阈值或默认一写多读来预测全部工作负载。

沿用 12 月 5 日条件模型：十次请求共享 1200 tokens 的前缀，压缩为 900 后低于假设的 1024 缓存门槛。普通输入单价设为 1，写入为 1.25，读取为 0.1，其他成本暂不计。未压缩且一写九读的成本是 2580，压缩后十次普通输入为 9000；如果十次均重新写入，未压缩反而是 15000。

| 前缀处理 | 普通输入 token 等价成本 |
| --- | ---: |
| 原始、无缓存 | 12000 |
| 原始、一写九读 | 2580 |
| 原始、五写五读 | 8100 |
| 原始、六写四读 | 9480 |
| 原始、十次写入 | 15000 |
| 压缩后、十次普通输入 | 9000 |

因此节省 25% 的输入长度可能使前缀费用相对稳定缓存增加约 249%，也可能在反复重写缓存时降低费用。这是条件化计算，不是任何供应商实际报价。并发情况下可以比较先执行一个有真实业务价值的请求再扇出其他任务，与直接并发的成本、延迟和吞吐；不必专门制造无意义的预热请求。稳定前缀版本化、动态尾部按证据需求处理，是待实际账单验证的设计方向。

## 从压缩率走向合格任务成本

实验链可以先用普通程序搭建：原始结果与版本 → 保真编码或标记为部分结果的缩减 → 宿主实际输入 → 恢复路径 → 独立业务结果核验 → 费用、延迟与通过率。

验收不仅检查金额，也检查实体集合、错误码、权限与证据范围。费用包括普通输入、缓存写读、输出、回查、失败重试、存储及运维。暂存过期、源版本改变和模型未发起回查应有显式处理；不同租户的敏感上下文不得混用，压缩不能替代审批或独立验收。

迁移到代码审查，简化 diff 足以定位某些候选问题，却不足以证明所有变更都未删除权限检查。迁移条件是结论要求的证据覆盖范围，而不是任务表面相似。下一研究问题：怎样在执行前识别哪些结论必须有全量证据，哪些可以依赖样本，并阻止缺失证据被默认为安全？

## 论证与实验档案（2026-12-17）

- 历史研究摘要：11 月 11 日关注工具输出和运行层成本；12 月 5 日发现缓存可能反转成本结论。完整历史讨论与贡献归属缺失，未推定原始提出者。
- 本次新增研究追问（AI 辅助分析）：宿主不能替换输出、可恢复却未恢复、并发未命中缓存，分别引出交接契约、完整性门与实际计费门。独立示例不代表供应商缺陷。
- 既有研究记录报告 Python 标准库单进程微实验 6/6 断言组通过：JSON 格式 575 字符变为 286 且解析相等；四条样本与十条暂存分离；400 与 970 聚合差异；模拟不支持替换的宿主仍返回原始数据；缺少暂存键不返回原始数据；费用模型 2580 < 9000 < 15000。此次公开同步没有重跑。字符数不等于 tokenizer token 数，原始完整实验脚本未随公开记录提供。
- 核心反例可复现：构造 id 0–9 的十条订单，id=5 金额 70，其他为 100；取头尾各两条，分别对样本和全集求和。格式比较使用 Python json.dumps 的缩进与紧凑分隔符，具体字符数取决于字段。费用计算使用 1200×(1.25W+0.1(10−W))，W 为写缓存次数。
- 未执行 ANOLISA 安装、真实宿主集成、实际并发、模型质量与生产账单测试。下一步先做同任务同版本的无付费模型对照，再在获准条件下验证真实 usage、时延及回查质量。
- 阅读门静态检查：具备需求、机制、取舍、实例和新研究问题；研究门部分满足，历史论证缺失，尚未做真实读者或跨模型复用验收。

## 历史公开研究档案

以下保留此前公开研究的技术记录；11 月描述不应当作当前默认行为，修正见上文。个人化应用建议不再保留。

## 问题

Coding Agent 的工具 Schema 与 tool output 会占用上下文和费用；工程执行还存在权限、环境漂移、执行回滚和诊断困难。ANOLISA 自称 Agent 工作负载的 OS 层，但其实际价值应拆成多个可验证组件，而不是仅凭“Agentic OS”标签判断系统成熟。

## 工程分层与工作流

```txt
Agent / existing framework
    ↓ Tool schema + tool output
Token-less: deduplicate / drop empty fields / compact (historical description)
    ↓ optional reversible lookup key
Model context (measure retained task evidence)
    ↘ AgentSight: trace / token / subagent / tool events
    ↘ Agent Sec Core: policy / sandbox boundary
    ↘ ws-ckpt: checkpoint / restoration
```

可独立启用 Token-less、AgentSight、SkillFS、Agent Memory、security 和 checkpoint 等组件；核心思想是对既有 Shell / Agent Framework 做侧车式增强，避免业务 Agent 全部重构。这里的“组合架构”是对官方组件说明的梳理，不代表全部组件已经完成端到端可靠集成验证。

## 实际机制与证据判断

- 历史描述：Tool responses 可以移除 empty/null/重复数据、过滤 `debug`/`trace` 等指定字段；被删减的数组项通过 `<<tokenless:KEY>>` 可再取回。**可恢复**不等于模型自动知道何时必须取回关键证据。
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


## 原始资料与关系

- [ANOLISA repo](https://github.com/agentic-os-org/ANOLISA)
- [旧 Alibaba 地址，现重定向](https://github.com/alibaba/anolisa)
- **Portable ID：**`fieldnote:2026-11-anolisa-runtime-tokenless`
- **Related Concept IDs：**`concept:agent-runtime`; `concept:context-engineering`; `concept:ai-finops`; `concept:agent-observability-trace`
- **Last reviewed：**2026-11-11

## 2026-12-05 复核：Compression × Prompt Cache 的非线性成本

问题：缩短工具响应或系统提示词未必降低 API 账单。缓存重用有最低长度、匹配边界和有效期，重写共享前缀或压缩到阈值以下可能失去折扣。2026-12-05 当时的 ANOLISA 仓库仍可核实其 Tokenless 组件定位；旧笔记的 317K/40.5% 原始样本数字本轮未在当前 README 找到，保留为 11-11 历史维护者陈述，不能当作当前版本基准。

架构：稳定的授权系统指令/工具 Schema/公共证据（版本化，明确 cache breakpoint）→ 动态任务和已授权 tool output（只压缩非关键字段）→ provider usage（普通输入、缓存写入、读取、输出、重试）→ 任务级正确性/证据完整率与实际账单归因。优先对动态尾部做压缩；前缀重写必须通过成本与质量双门。缓存不是长期记忆、权限验证或结果缓存。

依据：[OpenAI prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)（2026-12-05 查阅）说明新模型的最低长度、可选 breakpoint、写入与读取价格差异，并提示共享前缀未必是可重用缓存；[Claude prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) 同样说明分段、写入溢价与 TTL，具体模型费率与阈值不同。两者均是官方技术文档，而不是本项目实测。

实际本地实验（Python fractions，7/7 断言通过，零 API 调用）：仅比较 10 次请求的可复用前缀，假设 1200 tokens，压缩后 900，阈值 1024，写价 1.25、读价 0.1，以普通输入 token 等价费用计；排除相同动态尾部、输出、工具费用、质量差异。公式 C=1200×(1.25×W+0.1×(10−W))。原始无缓存 12000；900-token 压缩无缓存 9000；原始 1 写9读 2580；5写5读 8100；6写4读 9480；10写0读 15000。断言 8100<9000<9480 成立。即压缩 25% 后相对稳定缓存反而贵约 249%；但缓存全部重写时压缩更划算。费率为有官方文档依据的条件化模拟，不是供应商实际报价承诺，也未实测 tokenizer、模型答题质量或缓存命中。

复现实验：Python `from fractions import Fraction as F; cost=lambda w:1200*(w*F(5,4)+(10-w)*F(1,10)); assert [cost(w) for w in (1,5,6,10)]==[2580,8100,9480,15000]; assert cost(5)<9000<cost(6)`；另分别校验 1200×10 与 900×10。

质量/成本/审批门：用同模型、同任务、同数据版本对照，报告成功率、证据保留、实测 usage 分项、P95 延迟、每成功任务实际费用；冷/热缓存、超 TTL、前缀改动、Schema 改版、上下文压缩、回查失败分别测试。权限/隐私优先：不得为了缓存命中保留已撤销的证据或在不同租户间混用敏感上下文；高风险安装或付费调用需批准。失败模式：缓存写入溢价、断点不匹配、过期、动态时间戳插在前缀、压缩删掉关键记录、回查触发额外调用。工具专属：各 API breakpoint、TTL、token usage 字段；可迁移：按稳定性分层、质量/费用联合回归、版本化输入与账单对账。

