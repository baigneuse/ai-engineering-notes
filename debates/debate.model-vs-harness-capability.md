---
id: "debate:model-vs-harness-capability"
title: "How much Agent capability comes from the model versus the harness?"
type: debate
category: "Agent / Harness / Runtime"
status: "Open"
last_reviewed: 2026-11-09
source_urls:
  - "https://openai.com/index/a-thousand-fewer-paths-to-root/"
  - "https://www.deepseek.com/harness/en/"
  - "https://microsoft.github.io/FreeHand/"
  - "https://github.com/microsoft/FreeHand"
  - "https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents"
related_ids:
  - "concept:agent-harness"
  - "concept:agent-loop"
  - "concept:agent-evaluation"
  - "event:2026-12-01-freehand-harness"
  - "event:2026-12-01-aws-greenlight"
evidence_strength: "B — Strong but incomplete"
evidence_status: "open methodological debate; conclusions may change"
---

# How much Agent capability comes from the model versus the harness?

> 开放研究问题。支持论点、反例和证据缺口并列保留，不把待验证判断写成共识。

## 核心问题

Agent 的成功究竟主要来自更强模型，还是来自复杂的 Harness、工具编排、Skill 和工作流？

## “Harness 很重要”一侧

长任务需要状态、工具、沙箱、恢复、权限和监控。即使模型很强，没有运行基础设施也很难稳定进入生产。

## “模型变强后 Harness 可以变轻”一侧

OpenAI 在 Linux 漏洞研究中报告：较弱模型通过额外技巧库与重编排可提高表现，但更强模型在轻量 orchestration 下反而超过复杂脚手架版本，说明部分 Harness 复杂度可能只是补模型能力不足。

## 当前判断

两边不是互斥关系。更合理的分工可能是：

- **能力脚手架**随着模型变强可以减轻；
- **生产基础设施**（权限、状态、沙箱、审计、恢复、成本）不会因为模型更聪明而消失。

因此应该把 Harness 拆成“帮助模型思考”与“确保系统可运营”两类能力再讨论。

## 什么证据会改变判断

需要同一批真实任务上，系统性比较不同模型 × 不同 Harness 复杂度的可复现实验，并同时测任务成功率、成本、失败类型和维护负担。

## 相关资料

[OpenAI — A thousand fewer paths to root](https://openai.com/index/a-thousand-fewer-paths-to-root/)

[DeepSeek Harness](https://www.deepseek.com/harness/en/)

## 2026-12-01 新证据：Freehand

微软研究与高校合作的 Freehand 预印本，在五域、11组前沿模型设置报告平均 +5.1分、成本 -49%；较低档模型反而从原厂预设中受益（Terminal-Bench 4）。该结果直接支持 Model × Harness 交互假说，但未证明所有 workflow 或生产控制都应删除。项目 alpha 没有内置 sandbox 或审批；效能对照不等于治理对照。进一步区分策略自由度、执行接口、上下文管理与强制权限/预算，做固定任务和模型的消融，并以非法副作用、恢复、成本和正确率共同验收。

12/1 AWS Greenlight 提供相反方向的互补证据：策略提取与确定性工具调用检查，不需要替模型规定求解步骤。两个方向可组合，尚待同一工作负载独立复现。

Related Event IDs: event:2026-12-01-freehand-harness; event:2026-12-01-aws-greenlight. Sources: [https://microsoft.github.io/FreeHand/](https://microsoft.github.io/FreeHand/) ; [https://github.com/microsoft/FreeHand](https://github.com/microsoft/FreeHand) ; [https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents](https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents)
