---
id: "event:2026-10-15-industrial-ai-safety-evaluation-framework"
title: "China industrial and ICT AI safety evaluation framework 2026 released"
type: event
category: ["Safety / Governance","Eval / Observability"]
status: "Confirmed"
event_date: 2026-10-15
last_reviewed: 2026-11-18
source_urls:
  - "https://www.isc.org.cn/article/30754945690365952.html"
  - "https://aihub.caict.ac.cn/docs/doHzAm6DAunx"
related_ids:
  - "concept:agent-evaluation"
  - "concept:agent-governance"
  - "concept:agent-observability-trace"
  - "fieldnote:2026-11-industrial-ai-three-tier-safety-eval"
evidence_strength: "A — Primary / formal"
evidence_type: "Verified fact"
source_type: "Official"
---

# China industrial and ICT AI safety evaluation framework 2026 released

> 事件日期：2026-10-15。保留原始来源与证据分级；未经独立复现的效果主张不得视为客观验证。

## Portable evidence record

- Portable ID: `event:2026-10-15-industrial-ai-safety-evaluation-framework`
- Date of release: 2026-10-15; announcement published 2026-10-20; reviewed 2026-11-18.
- Related concept IDs: `concept:agent-evaluation`; `concept:agent-governance`; `concept:agent-observability-trace`.
- Field note ID: `fieldnote:2026-11-industrial-ai-three-tier-safety-eval`.

## Confirmed release

2026 人工智能产业大会 10 月 15 日发布《工业和信息化领域人工智能安全评测框架（2026版）》。工信部网络安全管理局指导，中国人工智能产业发展联盟牵头，包括中国互联网协会等 31 家单位参与编制。

协会官网列出：被测对象为模型、应用系统及相关运行环境；评测内容为通用安全、应用安全、业务安全；测试方式为基准、对抗、场景测试；结果评定方式包含程序化规则、裁判模型、人工判定；实施流程为准备、测试、复核、整改复测。

## Evidence boundary / not yet verified

官方发布消息足以核实框架名称、结构与发布日，**不能**证明该框架属于已经生效的强制国家标准、所有行业已按此执行、其具体评分阈值为何、或者真实生产安全性能提高了多少。尚未凭完整框架文本逐条核实操作细则。

## Engineering implication (interpretation)

将 prompt-level safety 评价延伸至 runtime tool actions、对象状态变化与业务后果；评价结果应有独立 deterministic oracle、业务专家复核、整改后的回归闭环。具体测试矩阵属于衍生工程设计，不是官方原文中的逐条操作规程。

## Sources

- [中国互联网协会官方发布说明](https://www.isc.org.cn/article/30754945690365952.html) (2026-10-20)
- [中国信通院鲸智社区](https://aihub.caict.ac.cn/docs/doHzAm6DAunx) (2026-10-21)
