---
id: "event:2026-12-01-freehand-harness"
title: "Freehand：模型能力与 Harness 约束的交互效应"
type: event
category: ["Agent / Harness / Runtime","Eval / Observability"]
status: "Developing"
event_date: 2026-12-01
last_reviewed: 2026-12-07
source_urls:
  - "https://microsoft.github.io/FreeHand/"
  - "https://github.com/microsoft/FreeHand"
  - "https://arxiv.org/abs/2612.02442"
related_ids:
  - "concept:agent-harness"
  - "concept:agent-evaluation"
  - "debate:model-vs-harness-capability"
evidence_strength: "B — Strong but incomplete"
evidence_type: "Source claim"
source_type: "Paper"
---

# Freehand：模型能力与 Harness 约束的交互效应

> 事件日期：2026-12-01。请分别看待正式发布、原始来源主张及尚未独立验证的效果数字。

## Evidence and boundaries

作者在五域、三个前沿模型家族的11组设置报告相对原厂 harness 平均高5.1分、成本低49%；较弱模型在 Terminal-Bench 4 的方向相反。架构：约200词描述性 prompt、bash、模型自行编辑上下文文件、资源计量；模型选择批处理、超时和何时丢弃冗余输出。单个财报示例从9.09M输入token/\$13.09降至1.16M/\$2.66，得分相同，不代表普遍节约。源码 alpha 无 sandbox 或审批，不能以此证明生产控制不必要。

复现设计：固定模型×任务×预算，对比原厂、极简、极简+外部确定性权限控制；强弱两档，重复运行；记录正确率、token、耗时、禁止副作用、恢复及维护成本。另测上下文压缩丢失约束、脚本错误、超时失控。将自主决策和不可绕过的运行时策略分开。Learn now / Study code。源码 [FreeHand 源码](https://github.com/microsoft/FreeHand)；[论文 arXiv:2612.02442](https://arxiv.org/abs/2612.02442)；关联 debate:model-vs-harness-capability。

## Source

[https://microsoft.github.io/FreeHand/](https://microsoft.github.io/FreeHand/)
