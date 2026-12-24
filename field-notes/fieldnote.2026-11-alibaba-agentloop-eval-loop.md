---
id: "fieldnote:2026-11-alibaba-agentloop-eval-loop"
title: "Field Note — Alibaba AgentLoop：Trace→Dataset→Evaluator→Regression Gate"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-24
source_urls:
  - "https://help.aliyun.com/en/agentloop/product-overview/what-is-agentloop"
  - "https://help.aliyun.com/zh/agentloop/user-guide/evaluator/"
  - "https://help.aliyun.com/zh/agentloop/support/faqs"
  - "https://developer.aliyun.com/article/1758156"
  - "https://developer.aliyun.com/article/1751530"
  - "https://www.alibabacloud.com/blog/deepseek-harness-evaluation-practice-based-on-alibaba-cloud-agentloop_603790"
  - "https://help.aliyun.com/zh/agentloop/user-guide/code-evaluator"
  - "https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/execute-tool.md"
related_ids:
  - "concept:agent-observability-trace"
  - "concept:agent-evaluation"
  - "concept:ai-finops"
  - "fieldnote:2026-11-loongsuite-pilot-agent-telemetry"
  - "fieldnote:2026-11-agentcompass-reproducible-agent-eval"
  - "fieldnote:2026-11-agent-side-effect-aware-eval"
evidence_status: "official sources reviewed (original Chinese case inaccessible; English case accessible); recorded synthetic Python assertions 8/8 (2026-12-14) and 9/9 (2026-12-24); not rerun during publication; product integration and independent replication not performed"
---

# 从轨迹到可信评测：工具名称出现了，不等于工具真正执行了

> 2026-12-24 研究补强。原始复核 2026-11-10；参考答案信任域实验 2026-12-14；轨迹语义实验 2026-12-24。以下是基于可核查资料的研究解读，不是历史讨论的完整恢复。

## 一笔订单总额，怎样证明算对了？

在一个虚构订单 Agent 中，业务契约要求仅汇总已确认订单，独立查询得到正确结果 410。最终回答为 390 时，程序化判据可以直接判错；但即使回答为 410，也可能来自错误数据范围、过期快照或者碰巧猜中。评价文本的另一个模型不能单凭回答证明数据库发生了什么。

Trace 保存运行中的观测事件，Dataset 冻结可复测任务与条件，Evaluator 将证据转换为判定，Regression Gate 决定候选版本是否可以进入下一阶段。实际失败经脱敏与业务复核后回流评测集；比较基线与候选时控制任务、环境、权限、预算、数据版本和验收规则。其作用是把失败变成可复现问题，而非自动提高模型能力。可形式化的断言优先交给代码，语义争议交给经校准的模型或人工。

## 真实案例：相同通过率背后的差异

阿里云社区钟玟的 [2026-11-18 英文案例](https://www.alibabacloud.com/blog/deepseek-harness-evaluation-practice-based-on-alibaba-cloud-agentloop_603790) 报告以 terminal-bench 2.1 的十个任务和容器终态验证器作为基准，将结果、合规和过程分轴评估。评分规则和参考数据随 Skill 分发，模型主要协调执行评分。两种 Harness 使用同一模型均通过 8/10，但失败任务不同，部分成功任务的过程得分因时限而下降；运行条件并非完全相同，因此不能把差异全部归因于 Harness，也不能据此为产品整体排名。评分调用成功和任务成功不是同一指标。该案例是作者报告，不是独立生产 ROI 验证。原 [2026-08-25 中文案例](https://developer.aliyun.com/article/1758156) 本轮无法直接读取，保留历史来源并用可读英文版复核。

## 第一层反论：规则确定，不代表参考答案可信

12 月 14 日的合成实验表明，若正式评分允许被评对象将参考值从 410 改为错误的 390，稳定的评分器仍会把错误终态判为通过。案例作者提及的测试参考值注入是测试便利机制，不是已证实的生产漏洞。修正方案是由评测维护者冻结任务、参考答案及版本，执行者提交产物与轨迹，独立 oracle 验证实际终态。摘要只能验证内容是否一致，不能证明参考答案本身正确或批准者具备权限；参考修订必须留痕并经授权。历史档案保留 8 项合成断言及边界。

## 第二层反论：参考答案可信，轨迹判据也可能不可信

[AgentLoop Code 评估器说明](https://help.aliyun.com/zh/agentloop/user-guide/code-evaluator) 的字段映射和工具调用检查示例提供了一个具体的反例：序列化上下文后搜索工具名，会把其他工具的参数或返回值误作实际调用。官方文档自身提示这个限制。它说明评测输入的语义和来源也是契约，而非函数签名所能保证。

设文档读取工具 read_doc 返回了 fetch_orders 与 calculate_total 两个名称。字符串匹配会把两项都标为完成，但订单查询从未发生。计划调用、启动、完成和成功也是不同状态；来自另一运行的成功事件不能作为当前任务的完成证据。失败后合法重试成功则不应机械判错。

修正方向：先规定业务动作契约，再由可信运行时记录事件，按任务/运行身份、工具身份、事件状态和顺序验证，必要时还要匹配资源与租户。[OpenTelemetry GenAI execute-tool 约定](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/execute-tool.md) 提供工具名称、操作、调用标识和错误类型等结构化信息；调用标识并非在所有情况下都存在，参数与结果可能敏感。该约定是采集参考而非已经实现的可信记录，也不证明成功调用使用了正确的数据范围。链接指向可变 main，未固定版本。

## 9 项局部反例与复现

2026-12-24 canonical 研究记录了 Python 标准库合成实验，9/9 预期断言通过。本次同步未重新执行；完整性由合成 fixture 提供，不是生产中的独立覆盖证明。

| 条件 | 字符串对照 | 结构化判据 |
| --- | --- | --- |
| 真实成功调用 | PASS | PASS |
| 工具名仅在文档返回中 | PASS | FAIL |
| 只有调用计划 | PASS | FAIL |
| 首次读取失败且未恢复 | PASS | FAIL |
| 读取属于另一 run | PASS | FAIL |
| 执行顺序颠倒 | PASS | FAIL |
| 采集完整性未知 | PASS | UNKNOWN |
| 失败后重试成功 | PASS | PASS |
| 缺少计算动作 | FAIL | FAIL |

复现核心（合成字段；列表顺序由 fixture 给定）：

```python
import json
required = ["fetch_orders", "calculate_total"]

def naive(events):
    return all(name in json.dumps(events) for name in required)

def gate(events, complete, run="r1"):
    if not complete:
        return "UNKNOWN"
    observed = [
        e["tool"] for e in events
        if e["run"] == run
        and e["kind"] == "tool_finished"
        and e["ok"] is True
    ]
    cursor = 0
    for name in observed:
        if cursor < len(required) and name == required[cursor]:
            cursor += 1
    return "PASS" if cursor == len(required) else "FAIL"
```

此规则检查的是成功动作的有序子序列，不证明没有额外动作、越权、副作用或缺失事件。真实环境需要独立采集对账、可靠事件排序和权限证明；一个 SQL 工具可能合法完成全部查询，因此先读再算只是当前合成契约，不应强制所有 Harness 使用相同路径。未执行阿里云产品、OTel SDK、模型、真实数据库集成或成本吞吐测量；原 15–30 项回归方案仍未执行。

## 迁移与下一步：从调用表象到业务不变量

研究助手即使记录了搜索工具成功，也仍须核对真正读取的来源版本、相关片段以及证据是否支撑主张。此例是理论迁移，不是实测。更可靠的发布门需要同时核验参考答案所有权、事件语义及覆盖、独立终态、权限与审批；缺证据进入复核，不能算作零违规。对不可逆副作用，执行前拦截与事后评分不可互换。

可程序化检查减少模型推理需求，但不保证云端零费用；每个合格且获授权结果的成本还应计入失败、重试、工具与人工。下一步（未执行）是让多种语义等价实现共享结果不变量与权限不变量，再为各允许路径编写轨迹判据，并用独立 SQL 终态、错误租户、缺失采集、越权额外动作等反例验证，避免偏爱某一 Harness。

本轮的新反例、规则和迁移分析属于 AI 工程研究；官方文档与小样本 Harness 数据属于来源陈述。两个历史实验为已记录的合成实验，并未独立复现。早期完整讨论、原始反论及精确历史锚点仍缺失；不重建未经证实的归属。阅读门静态满足，研究门部分满足；未进行真实跨模型复用或读者验收。

## 历史研究档案（2026-11-10、2026-12-14）

> 
**历史队列复核：2026-11-10｜证据：阿里云产品文档与可核查的工程案例**

本条关注 **Trace → Dataset → Evaluator → Experiment → Regression Gate**，并将厂商已公开功能与实际可重复的工程判据分开。**尚未进行真实产品集成测试。**


## 1. Problem / 为何需要这一层

Agent 的答复质量取决于动态 planning、retrieval、tool calls、上下文和外部环境；只看“最终对答”或平均 token，既无法定位为何失败，也无法知道 prompt/model/skill 改动是否真的变好。阿里云将 AgentLoop 定位为企业 Agent 的可观测、评估、实验与持续优化平台，官方产品文档可核实其存在及产品能力声明，但不能由此推断客户实际 ROI。

## 2. 可迁移工作流与边界

```txt
Production / sandbox Agent run
        ↓
Instrumentation: trace + tool/model calls + result
        ↓
Normalize / trajectory reconstruction / audit
        ↓
Failure triage: bad cases + root-cause annotation
        ↓
Dataset: representative positive / negative cases
        ↓
Evaluators
  ├─ Code / deterministic assertions
  ├─ Independent agent judge for semantic claims
  └─ Human review for ambiguous or high-risk cases
        ↓
Experiment: baseline vs candidate, same task contract
        ↓
Gates: outcome + compliance + process + cost + latency
        ↓
Approve / rollback / accumulate corrected cases
```

**分工：**LoongSuite Pilot 等 collector 解决“怎样捕获”；AgentLoop 等 evaluator/experiment 控制面解决“如何解释、评分、复测”。**记录完整轨迹不代表已经有可靠的评分标准**。

## 3. 一条可检查的工程案例

阿里云开发者社区 2026-08-25 文章描述在 terminal-bench 2.1 的 **10 任务子集** 上运行 DeepSeek Harness，并按 **outcome / compliance / process** 建立三类确定性评估器。以容器终态与基准验证器作为 ground truth，不把模型自述“我做完了”当完成证明；过程层审查工具/执行链是否符合约束。

**证据边界：**这是作者发布的实现方法和小样本实验，不是跨模型普遍胜负或大规模生产性能证明；10 个任务不足以外推出总体成功率。尤其“deterministic code evaluator”与“Agent-as-a-Judge”不能视为同一种证据强度。

## 4. 为什么有效 / Mechanism

把 eval 拆成多条正交轴，可避免优化一个总分掩盖合规性退化。用相同任务、相同环境和可验证的终态做基线对比，减少 judge 主观性；运行轨迹用于定位工具/上下文/重试问题。高代价或不可逆副作用应在执行前通过 policy/approval 约束，**事后 Eval 不能替代事前拦截**。

## 5. 质量门、成本门与审批门

- **数据质量：**每项案例保存 task ID、时间、数据权限、工具/模型/提示词版本、输入集 hash、预期终态、失败证据。坏例人工复核去重，覆盖真正的业务边界。
- **Outcome Gate：**通过程序化 assert / DB 状态 / 文件 diff / 基准 verifier 确认任务完成；“答复看似合理”不能替代真实状态。
- **Compliance Gate：**工具权限、敏感资源、禁止动作与审批记录独立打分；即便 outcome pass，违规即 fail。
- **Process Gate：**记录调用步数、错误重试、无效检索、恢复路径和人工介入；设计有解释性的阈值，而非仅追求最短轨迹。
- **Cost Gate：**按 successful & approved outcome 计算 token / tool / 人工审核成本；仅有账单总额没有业务分母是不完整指标。
- **Deployment Gate：**新版本先离线回放，再小流量/影子运行；关键指标回归、缺追踪字段、无法证明权限合规则不放行。涉及生产外部写入必须有人类授权。

## 6. Failure Modes

1. Dataset 只含 happy path，线上新故障无法测到；把真实 bad cases 回流，做按场景抽样。
2. LLM-as-Judge 宽松、同源偏见或分数漂移；确定性规则优先，语义难题配盲审和校准样本。
3. Replay 没固定数据库快照、检索语料版本和工具 side effects，比较结果不具因果解释。
4. Trace 缺失链路 / 工具返回被截断；不得把“未观测到”写成“零次/合规”。
5. 只优化 Token 会诱导少调用必要工具，牺牲正确性；必须一起看成功率/合规。
6. 实验环境/样本数过小或供应商展示偏差：实证与厂商主张分开，不用单次分数做产品选型结论。
7. “可审计”不等于“可阻止”：事后审计与权限阻断是不同控制层。

## 7. 可复现实验方案（尚未执行）

用 15–30 个安全的示例任务做一个小型 Agent regression suite：包含正常、缺数据、工具异常、越权请求、数值错误。每条保存 baseline/candidate traces；先写 deterministic evaluator（数据正确、JSON schema、禁止动作、状态变更），再引入语义 judge；输出 **outcome × compliance × process × cost** 明细矩阵。固定运行环境后比较变更，人工批准上线。不要为展示产品而先买一整套云服务。

## 8. Tool-specific vs transferable

**工具特有：**AgentLoop 的 UModel / STAROps、Agent-as-a-Judge、Trace2Dataset、Agent Playground、SLS、Aliyun CLI/SDK/插件、控制台实体。

**可迁移：**Trace2Dataset 思路、缺陷库回流、Outcome/Compliance/Process 分轴、确定性评估优先、质量/成本联合门控、版本化对比、回归发布门。可用 Python + JSONL + pytest + 本地面板重现，不依赖阿里云。

## 9. 工程应用价值

- **Learn now：高。**重点学“评测设计与真实业务终态”，而不是记产品功能表。
- **Try now：中。**选一个可控的模拟 Agent、离线任务做 eval 骨架即可，不依赖企业云账号。
- **Skip：跳过把产品营销数字当成被独立验证的 SLA/ROI；跳过只做一张漂亮 Trace dashboard 而没有 outcome grader。**

## 10. 来源、日期与可迁移关系

**Portable ID：**`fieldnote:2026-11-alibaba-agentloop-eval-loop`
**Related Concept IDs：**`concept:agent-observability-trace`; `concept:agent-evaluation`; `concept:ai-finops`
**Evidence：**2026-07/08 已有相关公开文章；阿里云官方产品文档于本次复核可访问（网页更新时间未稳定显示）；工程案例文章日期 2026-08-25；本次复核 2026-11-10。产品能力为厂商文档自述，工程案例为作者报告，效果不作独立验证。

- [Official AgentLoop — What is AgentLoop](https://help.aliyun.com/en/agentloop/product-overview/what-is-agentloop)
- [官方评估器文档（规则与 Agent Judge）](https://help.aliyun.com/zh/agentloop/user-guide/evaluator/)
- [官方 FAQ](https://help.aliyun.com/zh/agentloop/support/faqs)
- [2026-08-25：DeepSeek Harness 小样本评测案例](https://developer.aliyun.com/article/1758156)
- [2026-07-28：AgentLoop 经验闭环介绍](https://developer.aliyun.com/article/1751530)
- Related: Agent Evaluation · Agent Observability & Trace.


## 11. 2026-12-14 深度复核：确定性不等于 Ground Truth 可信

### 问题、历史判断与新证据

2026-11-10 的研究将可执行判据作为降低模型评分主观偏差的手段，并区分任务终态、合规和执行过程。该判断仍有效，但隐含一个条件：评分依据与观测结果必须可信，不能由被评对象自行定义。完整早期讨论与实际历史反论缺失，故保留原判断，不补造当时的推演或贡献。以下新反例与机制设计来自本轮 AI 工程研究，并非原案例作者的验证结论。

重新核读 [2026-08-25 工程案例 §5.1–5.5、§6–7](https://developer.aliyun.com/article/1758156)：作者用随 Skill 固定的参考数据及任务标识选择判据，评分由脚本完成；单测/实验场景允许输入覆盖默认参考数据。同模型的两个 Harness 均通过 8/10 个任务，但过程、超时与产物表现不同；30 次评分调用成功并不代表 30 次任务成功。这里的覆盖能力是作者描述的测试设计，不是已经验证的产品安全漏洞。

[官方评估器说明](https://help.aliyun.com/zh/agentloop/user-guide/evaluator/) 将程序化评分和语义评分分工；[2026-07-28 经验闭环案例](https://developer.aliyun.com/article/1751530) 描述轨迹到经验复用的路径。均为厂商或作者报告，未独立复现产品效果。帮助页首次发布日期未核定；复核日期为 2026-12-14。

### 反例与推导

若一个确定性评分器允许被评 Agent 提交的参考值覆盖评测维护者定义的 Ground Truth（GT），相同输入仍会产生完全可重复的错误满分。可重复性只能约束评分函数的稳定性，不能保证函数所依据的事实或授权正确。

以合成订单总额为例，受控 GT 为 410，实际终态为 390。宽松对照组将候选 payload 的参考值合并进正式参考数据；候选提供 390 后，错误终态也会通过。严格组拒绝候选覆盖，并将任务标识、参考版本与受信摘要绑定，从独立模拟 verifier 取得终态。缺证据或不匹配不能记为成功。

因此将原“规则脚本优先”细化为“独立、可信、版本化的规则与输入优先”。具体分工：

- 评测维护者发布任务、参考答案和版本；修订需具备独立授权及可追溯理由。
- 被评执行者只能提交轨迹和产物，不拥有改变 GT 的权限。
- 独立 oracle 读取实际业务终态；不能将执行者自述当作终态证明。
- 评分器核对任务 ID、版本、内容摘要和证据，再输出 pass / fail / unknown / blocked；部署门另外核对权限、成本和回归。
- 测试用 GT override 可在隔离的测试配置保留，但不能流入正式评测。摘要只校验内容完整性，不证明发布者有权、参考答案正确或 oracle 真正独立。

### 已记录的局部实验与复现条件

2026-12-14 已记录 Python 标准库合成实验，8/8 个预期断言通过；包含故意暴露错误通过的对照组。本次公开同步未重跑。参考数据包含 task_id=order-total、version=v1、expected=410；使用固定键排序及紧凑 JSON 序列化计算 SHA-256，严格组将其与受信摘要比较。先检查参考完整性、任务及版本，再拒绝候选 GT 覆盖，缺独立终态则返回 unknown，否则将观测值与参考值比较。下面是原实验记录的结果，不是平台测试：

| 条件 | 实际记录 |
| --- | --- |
| 正确终态 410 | pass |
| 错误终态 390 | fail |
| 错误终态 + 候选 GT=390（宽松对照） | pass（错误通过） |
| 同样输入（严格组） | blocked |
| 缺 verifier 结果 | unknown |
| 参考版本不匹配 | unknown |
| 参考内容遭修改 | unknown |
| task_id 不匹配 | unknown |

实验中的 verifier 数据由 fixture 提供，不是真实隔离服务。未调用模型 API、AgentLoop、DeepSeek Harness 或真实 benchmark；未检验签名、真实权限隔离或生产成本。原 15–30 项 Agent 回归方案仍未执行。

### 取舍、失效边界与下一步

保留 GT 版本/摘要、评分器版本、任务契约、终态证据及轨迹覆盖率。即便摘要吻合，参考本身仍可能错误；发布者或 oracle 若与执行者共享可写权限，隔离也可能失效。不同版本的结果不可直接比较；缺轨迹不能推断无违规；公开回归集改善不保证独立 holdout 改善。

成本与质量应共同验收：可程序化部分先用代码，语义不确定时才引入独立模型或人工复核；分母为合格且获授权的结果，费用包含失败、重试和评测成本。本局部实验未产生付费调用，不提供生产成本结论。

下一步（未执行）：将合成总额替换为独立、只读数据库查询；验证旧版本、无权限修改、oracle 缺失、错误 GT 审批以及隔离测试 override，随后在固定环境中运行原回归矩阵与独立 holdout。可迁移的是参考答案所有权、版本绑定、独立终态、证据不足状态及发布门，而不是某一云产品的 Skill 打包格式。

关联研究：`fieldnote:2026-11-loongsuite-pilot-agent-telemetry`（观测交付边界）、`fieldnote:2026-11-agentcompass-reproducible-agent-eval`（可复现评测）、`fieldnote:2026-11-agent-side-effect-aware-eval`（独立业务副作用判据）。

本节通过静态论证检查，历史原文与反论仍有缺失，未进行真实跨模型复用测试，属于部分深度补强。
