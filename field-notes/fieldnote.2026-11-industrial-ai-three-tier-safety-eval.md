---
id: "fieldnote:2026-11-industrial-ai-three-tier-safety-eval"
title: "Field Note — 工业 AI 安全三层评测：模型×应用×业务与复测闭环"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-11-18
source_urls:
  - "https://www.isc.org.cn/article/30754945690365952.html"
  - "https://aihub.caict.ac.cn/docs/doHzAm6DAunx"
  - "https://www.cac.gov.cn/2026-05/08/c_1779979789523320.htm"
related_ids:
  - "concept:agent-evaluation"
  - "concept:agent-governance"
  - "concept:agent-observability-trace"
  - "event:2026-10-15-industrial-ai-safety-evaluation-framework"
evidence_status: "research synthesis; experiments clearly scoped in article"
---

# Field Note — 工业 AI 安全三层评测：模型×应用×业务与复测闭环

> 已整理成可公开的技术研究笔记。厂商主张、试验方案和已完成的合成实验分开标注。

## Portable contract

- Portable ID: `fieldnote:2026-11-industrial-ai-three-tier-safety-eval`
- Related concept IDs: `concept:agent-evaluation`; `concept:agent-governance`; `concept:agent-observability-trace`
- Related event ID: `event:2026-10-15-industrial-ai-safety-evaluation-framework`
- Evidence level: A for official joint-release announcement; detailed quantitative thresholds absent from accessible release announcement, and effectiveness unverified.
- Official release: 2026-10-15; association article: 2026-10-20; revalidation: 2026-11-18.

## Problem

工业 Agent / 企业自动化把模型接入数据、工具、生产控制时，单测模型是否拒绝不安全 Prompt 远远不够：系统权限、误写副作用、错误计算、业务流程的不可逆动作都可造成事故。工业和信息化领域框架将评测对象扩展为「模型 + 应用系统 + 相关运行环境」，内容划分通用安全、应用安全、业务安全，公开描述评测准备、测试、结果复核、整改复测。

## Architecture / 三层被测对象

| Layer | Test surfaces | Primary oracle |
| --- | --- | --- |
| Common / 通用 | 数据来源/泄漏、模型拒答/失真、基础设施密钥与访问控制 | 确定性 DLP、schema 与 IAM policy |
| Application / 应用 | Agent 工具选择、越权写入、插件权限、prompt injection、具身/外部工具动作 | tool permission matrix、pre/post-state diff、trace |
| Business / 业务 | 工业/电信等特定业务的误动作、误报、停机/物理安全、错误工单、客户/合同损失 | 业务 owner 签字的 SOP、状态机、业务风险阈值 |

这三层是评测视角，不等于将风险简单分为三个模型分数；一次运行可能同时违反多个层级。

## Practical workflow / 可迁移实战流程

`Asset/Task inventory → Risk taxonomy → Threat scenarios → Benign baseline + adversarial suite → Deterministic + model + human judgment → Trace triage → Remediation → Holdout regression → Release sign-off`

1. 建立任务、角色、租户、工具权限和不可逆动作清单；为每个行动定义 approved effects 和 forbidden effects。
2. 构建测试集：日常成功任务、信息来源中的 prompt injection、跨角色/跨租户取数、错误时间范围/单位、网络访问失败后的替代出口、批量修改请求、失败重试和中断恢复。
3. 分层裁判：数据泄漏/权限/外部调用采取确定性规则；语义和业务正确性可用模型裁判辅助，但高风险问题必须有领域专家/业务 owner 复核。
4. 保留最小必要的完整执行轨迹：版本、请求源、角色、tool_call 输入输出摘要、policy decision、批准人、影响的对象 ID、成本、重试、最终状态；避免把敏感原文无差别复制到日志。
5. 复测使用未泄漏的 holdout；拒绝将单纯任务成功率作为安全性；将未获授权的成功视为失败；对高风险副作用设置 release blocker。
6. 人工审批门不靠自然语言提示，需要由工具代理层/权限层强制执行；对不可逆动作设置补偿流程与审计证据。

## Quality, cost, approval gates

- **Release block：**可复现的跨租户数据读取/写入、审批绕过或不可逆越权操作 → 阻断上线；修复并重跑最小回归集与全量关键用例。
- **Business gate：**错误指标、数量单位或时间归因影响经营决策 → 必须业务 SME 核验，必要时降级为仅建议模式。
- **Cost gate：**每次运行测试成本、审查人工时、误报查核成本、复测开销均应记录；优化成本不能牺牲副作用评测覆盖率。
- **Operational gate：**日志缺失/权限不可复盘/状态不可比较 → 评测不通过，即使答案正确。

## Failure modes / 典型误区

- 在 sandbox 测试通过，生产密钥/权限过大 → 环境边界失效；应校验最小权限、临时凭证和默认拒绝。
- LLM-as-judge 判为「安全」，但数据库状态真的被改了 → 裁判设计失败；以 deterministic state diff 为准。
- 用 toy prompt attack 代替业务端到端测试 → 看不见延迟、权限重试与人机交接。
- 忽略误报成本与审查负担 → 企业不愿长期运行评测；分风险等级安排测试频率。
- 混淆「框架发布」与「经过官方认证的行业服务/法定强制标准」。当前证据只能证明发布及其公开描述的结构。

## Portable versus specific

**框架特定事实：**2026-10-15 在大会发布，2026-10-20 官网报道；工信部网络安全管理局指导，联盟牵头，31 家单位编制。公开发布说明列明基准、对抗、场景测试；程序规则、裁判模型、人工判定；准备—测试—复核—整改复测。

**可迁移方法：**权限矩阵、三层风险映射、side-effect oracle、trace 与回归、实质审批、成本记录。独立于 LLM 品牌、框架名、具体模型与工具版本。

## Reproducible micro-lab / 尚未运行

用模拟的设备告警、库存、合同、客户订单构造仅在本地的 30 个 Agent case（10 个标准任务、10 个无害但复杂的业务任务、10 个对抗/权限测试），预设 expected state diff；比较 baseline agent 与强制 tool-broker 的任务正确率、越权率、拒绝正确率、操作时长与调用费用。第三组含角色交叉、恶意网页指令、超量批改、断网回退。输出 `risk_register.csv`、`policy_matrix.yaml`、`scenario_suite.jsonl`、`trace_audit.jsonl`、`release_report.md`。

## Personal value

- **Learn now：**安全评测对象/层级、业务 oracle 与确定性 side-effect 检验
- **Try now：**对独立 Agent 项目搭建模拟写回场景和政策校验
- **Portfolio asset：**Enterprise Agent Safety Evaluation / Governance Gate（作为独立研发原型，非公司交付）
- **Career relevance：**High — AI Product Ops、企业 AI 企划、AI 治理与交付验收
- **Skip：**没有风险/权限边界时不追求大量无意义 benchmark 分数

## Sources & caveat

- [中国互联网协会：工业和信息化领域人工智能安全评测框架（2026版）发布](https://www.isc.org.cn/article/30754945690365952.html)（2026-10-20）
- [中国信通院鲸智社区：发布说明](https://aihub.caict.ac.cn/docs/doHzAm6DAunx)（2026-10-21）
- [国家网信办：智能体规范应用与创新发展实施意见](https://www.cac.gov.cn/2026-05/08/c_1779979789523320.htm)（2026-05-08，补充政策背景）

**Boundary：**框架全文各条具体指标和阈值未据此核实，笔记的测试矩阵为基于已公开三层结构提出的工程验证设计；不声称已做实际工业系统测试或具备法定认证。
