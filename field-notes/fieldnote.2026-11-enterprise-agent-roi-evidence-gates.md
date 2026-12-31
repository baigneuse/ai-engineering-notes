---
id: "fieldnote:2026-11-enterprise-agent-roi-evidence-gates"
title: "Field Note — Enterprise Agent ROI：Production Adoption、真实分母与验收门"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-31
source_urls:
  - "https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai"
  - "https://www.snowflake.com/en/lp/radical-roi-generative-ai-short-form/"
  - "https://www.nber.org/papers/w33795"
related_ids:
  - "concept:agent-evaluation"
  - "concept:ai-finops"
  - "concept:agent-governance"
  - "fieldnote:2026-11-production-data-agent-evidence-map"
evidence_status: "source-reviewed; synthetic microexperiment rerun 2026-12-31 (9/9); production validation not performed; historical argument partial"
---

# AI 每周节省两小时，为什么财务报表上可能一分钱也没有？

阅读版 · 2026-12-31。基于 2026-11-16 企业 Agent ROI 研究及本轮重新核源。旧研究完整保留于下方；新推演是 AI 本轮研究，不代表已恢复历史论证。

## 从一百张工单开始

一家公司每周处理一百张同类客户工单。过去，每张工单平均耗费二十分钟，管理层决定引入 Agent 读取客户信息、准备回复，再由人员核验。试点团队展示了成功生成回复的截图，但业务负责人需要回答的是：继续投入这个系统，是否真的比维持原流程划算？

先把失败也放进同一本账。假设八十张工单顺利处理，每张占用五分钟人时；十张需要更仔细复核，每张十五分钟；另外十张因异常退回人工，每张三十分钟，包含此前的无效尝试。原先一百张共用二千分钟，现在共用八百五十分钟。这里假定两组最终均达到相同业务验收标准；若存在尚未完成的工单，就不能直接使用这组比较。模型输出速度不是这里的指标，人工处理和修正后的整条流程才是。

此时可以说释放了一千一百五十分钟人时。但不能直接说节省了相应工资。如果团队是固定薪酬，没有减少加班、外包或人员需求，也没有把释放的时间转化为可衡量的新增产出，现金支出可能完全不变。反之，若原来排队积压严重，释放的时间可以减少延期损失或帮助新增客户，价值可能很大。**同一项技术产生了相同的时间收益，却可能产生相反的经济结论。** 时间是容量指标，实际节支、增加的贡献利润和非财务改善属于不同账本；不能把它们重复相加。

## 这不是调查报告之间的矛盾

旧笔记把采用、生产、个体效率和企业财务影响分开，这一点仍成立。本轮复查两份报告，并补上一个容易忽略的时间口径。

[McKinsey 2026-08-25 全球调查](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai) 于 2026-05-04 至 06-08 收集 97 国 1,719 名参与者的回答，按各国 GDP 加权。大型企业受访者中有 40% 表示在至少一个职能扩展了 Agent，小企业为 22%；37% 的全部受访者报告 AI 对企业 EBIT 有正面贡献。它们是不同问题及分母，不可用 37% 除以 40% 推算 Agent 投资成功率。报告还指出，个体效率的自述改善远比企业层财务影响普遍。它提供的是企业观察地图，不是随机干预或经审计的因果效应。

[Snowflake/Omdia 2026 调查](https://www.snowflake.com/en/lp/radical-roi-generative-ai-short-form/) 的方法说明则显示：数据实际采于 2025-08-13 至 09-17，完成问卷的 2,050 人来自已经在生产中使用 GenAI、员工至少 500 人的组织，且受访者有影响未来 AI 采购的能力。32% 报告已有 agentic solution 在生产，92% 的正回报说法属于早期 GenAI 采用者，而非所有企业的 Agent 净收益。报告年份和调查发生年份也不同；不可拿它同 McKinsey 的 2026 年数据直接拼成一条增长曲线。这是本轮新增核实的样本与时间限制，不是对原报告数值的改写。

更强的设计是什么？[Dillon 等，Shifting Work Patterns with Generative AI，NBER Working Paper 33795](https://www.nber.org/papers/w33795)（2025-05 初版，2025-11 修订）的作者摘要报告了覆盖 66 家企业、7,137 名知识工作者的随机访问实验。后半期使用工具的处理组人员每周少花约两小时处理邮件，研究没有检出任务数量或构成的变化。它支持个体时间改善与组织任务改变可以分离，并不证明所有生成式 AI 都无法增加产出；这是办公辅助工具、特定观察期的研究，本轮核对作者摘要，未阅读论文全文或复算统计估计。也不把使用者的描述性结果误写为全体随机分组的无条件平均效应。

## 一个会改变投资结论的质疑

原方案计算了 fully loaded cost（全成本）与 accepted outcome（业务验收通过的结果）。但如果收益仍按释放的全部人时入账，即便成本端已完整，ROI 也可能虚高。

沿用一百张工单的合成例子，假设每分钟可兑现价值为两单位，新增系统费用五百单位。定义兑现比例 r 为本期经业务证据确认真正转化为可货币化收益的释放容量占比；这里特意将其他影响设为零，避免同时计入工资节约和新增产出。净收益 = 1150 × 2 × r − 500。当 r 为零、二分之一、全部时，净值依次是 −500、650、1800；约 21.7% 才达到盈亏平衡。这不是通用市场阈值，而是使具体业务假设可被否证的预算边界。固定工资本身并未减少，未兑现的时间可以另行记作容量或福利指标，不能冒充当期利润。真实项目还需纳入平台运维、工程摊销、审批、重跑、错误损失和机会成本；这里的人时已经扣除了复核重跑，不能再次按同一人工费用扣减。

进一步换到预防错误的流程：若一百次暴露中最终没有事故，不能从零事故直接推出避免了多少损失。假设每次潜在事故损失一千，原风险为 5%、干预后为 1%，模型给出期望避免损失四千；若原风险本就为 1%，同样看到零事故却对应零增量收益。观察结果相同，反事实不同。概率是合成假设，不是从本期零事件估计出来的。对罕见、高损失风险应记录危险暴露、险情、控制触发、损失严重度、历史同类风险与不确定区间。不要为了做实验撤掉必须存在的安全控制；可采用安全的影子测试、历史回放、分阶段增加附加措施与风险相当的对照。控制部门可能创造真实价值，正因为如此，更需要证明风险下降的机制，而不是只拿没有事故或者拦截次数作证明。

## 把测量装进产品，而不是事后做一张漂亮报表

产品上线前先明确 eligible population：所有符合条件的工单，包括未使用 AI、拒绝、超时、人工接管和回滚的任务。为每张工单建立唯一身份、任务类型与难度、原始处理时间、版本、实际执行者、结果验收、人工复核时间、费用以及后续处理记录。将系统运行账、业务结果账、财务兑现账以任务或业务单元关联；切勿把 Trace 中的 successful tool call 当成最终完成。

比较阶段先用历史数据建立基线，再在无副作用的影子模式测试结果质量，随后在合规的业务单元做可比较的分阶段部署。若能随机分配则预先定义分析口径，否则可用匹配或差分中的差分（比较处理组和对照组在部署前后的变化），但必须检查部署前趋势、业务难度、季节性、组间溢出、采用者自选择及其他同期变化。相同粒度、相同验收、相同期间才有可解释的比较。预先定义何时扩容、重做或停止；未经授权不做生产写入或付费实验，安全审批不能为了达到 ROI 目标省略。

工具专属的是各调查分类、各厂商 usage 字段与系统日志格式；可迁移的是全量任务分母、过程质量、成本归属和真实价值兑现的分离。下一次研究可以问：如果流程的瓶颈已移到下游审批，释放上游人时是否仍能提高整个系统的吞吐？需要以端到端周期、在制品积压及接受结果来验证，而不只是测量局部速度。


## 本轮论证档案与实际实验

历史依据：11-16 原公开研究保留了从基线到生产结果、全成本和因果比较的设计。历史论证材料不完整（anchor_missing），不补造缺失贡献。本轮新增研究由 AI 提出：即便完整计算成本，容量的估值仍可能错，且零事件的反事实未被识别。两份原调查方法与 NBER 作者摘要推动上述修正，不能证明合成场景中的实际收益。

实际运行 Python 标准库 fractions（2026-12-31），9/9 合成断言通过。复现代码：

```py
from fractions import Fraction as F
baseline = 100*20
agent = 80*5 + 10*15 + 10*30
released = baseline-agent
assert baseline == 2000
assert agent == 850
assert released == 1150
net = lambda r: released*2*r-500
assert net(0) == -500
assert net(F(1,2)) == 650
assert net(1) == 1800
assert net(F(5,23)) == 0
avoided = lambda p0,p1: 100*(p0-p1)*1000
assert avoided(F(1,100),F(1,100)) == 0
assert avoided(F(5,100),F(1,100)) == 4000
```

本实验仅验证给定假设下的算术与判据，没有模拟随机分组、罕见事件置信区间、真实业务成本、模型或 API；原 30–50 个任务的三组比较方案尚未执行。阅读门静态检查：读者可从工单理解容量与收益，追问下游瓶颈；研究门部分满足，原始论证待回填，未做真实跨模型或独立读者验收。

Related Concept IDs: concept:agent-evaluation; concept:ai-finops; concept:agent-governance
Related Field Note IDs: fieldnote:2026-11-production-data-agent-evidence-map
原 Source URL、ID、关联、证据状态保持；复核日期 2026-12-31。


### 公开同步复核（2026-12-31）

两份调查的采样期与受访者范围已重新核对。NBER 工作论文页面直开失败，使用其公开搜索索引中的 2025-11 修订摘要核对，未作全文统计复算；部分作者在研究期间任职于工具供应商，属应保留的利益关联。9/9 Python 断言独立复跑通过，仅验证假设下的算术，非因果实证或生产 ROI。

---

## 历史公开研究档案（保留原技术论证，删节非技术个人用途）

> 公开工程研究笔记。不能将单一来源的实验/案例归因推广为独立生产结论。

> 
**Historical revalidation / 2026-11-16**

研究问题：“企业 Agent 从 PoC 进入核心业务闭环的真实采用率与 ROI 证据”。本次采用 2026-08-25 McKinsey 原始调查及 Snowflake/Omdia 2026 调查。可核实报告与研究口径，但样本的数字是受访者自述而非经审计的 Agent 净现金流；不把 GenAI 总体 ROI 偷换成 Agent ROI。


## Problem / 业务问题

“用了 Agent”、“PoC 跑通”、“Agent 在生产”、“个人效率提升”、“部门净收益”和“企业 EBIT 改善”是不同的证据层。将这些混成一个采用率或 ROI，会把试点演示包装成已成熟的自动化资产。

研究问题应拆为 adoption funnel、operational outcome、net economic value 与 auditability 四条线，不只问是否上了生产。

## Evidence map / 两个原始样本与分母

### McKinsey — The state of AI in 2026（发表 2026-08-25）

2026-05-04 至 06-08 收集 97 个国家/地区的 1,719 位参与者意见，按 GDP 权重调整。受访大型企业（年营收逾 10 亿美元）中，40% 报告至少在一个职能扩展 AI agents，小企业为 22%；注意这不是“40% 企业已全公司自治”。37% 受访者报告 AI 对企业 EBIT 有正面贡献，符合其高绩效定义者约 6%；这些关于 AI 整体的数字**不能归属于 Agent 产品**。20% 报告 AI 运营成本限制了使用。仅自述个人生产率提升也不等于全流程净收益。

来源：[McKinsey Global Survey](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai)

### Snowflake / Omdia — The ROI of Gen AI and Agents 2026

此研究以既有 GenAI 应用者为中心：全球 2,050 位参与 AI 战略、上线或优化的专业人士完成问卷。网页称 32% 受访者已有 agentic solutions 在生产；92% 早期 GenAI 采用者表示产生正回报，但后者指 GenAI 投资，不是经核验的 Agent-specific ROI。样本刻意聚焦采用者、决策相关人员，因而**不可当成所有企业的随机总体**。未来 12 个月的 Agent 回报预期更不是已实现结果。

来源：[Snowflake/Omdia study](https://www.snowflake.com/en/lp/radical-roi-generative-ai-short-form/)

## Workflow / 可迁移的 Agent ROI evidence funnel

```txt
Workflow inventory + volume + accountable business owner
  -> baseline (human/RPA) with timestamps, error/exception rates
  -> shadow / human-reviewed pilot: no unapproved writes
  -> production cohort: active users and real transaction counts
  -> outcome ledger: accepted, corrected, reversed, failed, escalated
  -> fully loaded costs: tokens + tools + infra + engineering + review + remediation
  -> causal comparison: matched cohort / phased rollout / difference-in-differences
  -> owner signoff: quality, controls, costs, EBIT or growth KPI
  -> monitor drift and re-evaluate scale/stop decision
```

**比较单位**应是同一类业务场景、相同粒度的可验收 outcome，而不是“Agent 跑了 N 次”或“生成了多少文字”。先定义每次执行的审核通过条件、真实使用频度、人工兜底与异常损失。

## Quality / cost / approval gates

- Entry：已指定业务 owner，度量原有周期时间、错误/重工率、业务价值，预先记录失败成本。
- Pilot：输出可追溯、可抽样人工复核；明确弃答和升级人工条件；不能用极少数成功案例充当生产能力。
- Production：记录总请求、成功提交、业务验收通过、退回/更正、异常、人工审批、权限阻断；按业务单元分组，并区分上线与活跃。
- Economics：`net_value = attributable_benefit - fully_loaded_cost - expected_error_loss`；保存 ROI 分子分母、归因假设与期间，区分 forecast / measured / audited。
- Stop：业务价值不清、审批时间吞噬节省、任务质量退化、无法追踪副作用、成本控制无确定性硬门，暂停扩容。

## Failure modes

- 供应商案例成功选择偏差；不同调查对 “production / scale / ROI” 的定义不一致，样本和时间窗不同。
- 效率自评与 EBIT 的因果链缺口：释放时间不一定兑现为人工成本减少或新增收入。
- 测试容易避开低频异常；维护数据质量、权限、规则冲突、重试/人工审核成本未计入。
- 只在被批准的成功任务上算单次成本会忽略完整任务池的 failure / escalation tax。
- “Agent 能问答” ≠ 有权限在跨系统事务里执行、校验和回滚。

## Transferability / 合成实验设计

用匿名/合成 CRM＋工单＋营销请求数据做 30–50 个真实类型的任务 fixture，比较人工 baseline、只读协助、Agent+人工审批。每组保存流程开始/结束、实际改动 diff、审核/复核、错误恢复、API 费用与人时；以每个 accepted outcome 净成本和任务完成率报告。为不接入真实客户数据和外部发送系统设定边界。展示方法论，不把模拟结果伪称企业客户 ROI。

## Sources & portability

- [McKinsey, 2026-08-25](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai)
- [Snowflake/Omdia 2026, respondents selected for GenAI adoption](https://www.snowflake.com/en/lp/radical-roi-generative-ai-short-form/)
- 相关：Field Note — Production Data Agent 证据地图：Ingestion→Governance→Metric Views→Genie 的采用边界

Related Concept IDs: `concept:agent-evaluation; concept:ai-finops; concept:agent-governance`
Related Field Note IDs: `fieldnote:2026-11-production-data-agent-evidence-map`
Portable ID: `fieldnote:2026-11-enterprise-agent-roi-evidence-gates`
