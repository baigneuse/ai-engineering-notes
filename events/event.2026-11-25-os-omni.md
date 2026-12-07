---
id: "event:2026-11-25-os-omni"
title: "OS-Omni：跨平台长任务与持久状态评测"
type: event
category: ["Eval / Observability","Agent / Harness / Runtime"]
status: "Developing"
event_date: 2026-11-25
last_reviewed: 2026-11-30
source_urls:
  - "https://arxiv.org/abs/2611.34232"
related_ids:
  - "concept:agent-evaluation"
  - "concept:agent-harness"
evidence_strength: "B — Strong but incomplete"
evidence_type: "Source claim"
source_type: "Paper"
---

# OS-Omni：跨平台长任务与持久状态评测

> 事件日期：2026-11-25。此页保存相关证据与研究判断；来源声称的效果并非独立复现。

## Paper evidence

11/25 arXiv v1；六个平台各48任务、12跨平台任务，共300。提供环境初始化、平台 adapter、trace、可执行 final-state evaluator 与受控服务状态。作者报告平均67.54交互步，最强被测 Claude Opus 5.5 68.5% vs human 77.3%；iOS/macOS 落后人类逾25个百分点，Linux 不同。分数依赖被测 harness、任务分布和环境，未独立复现。

## 新意和实施

不仅 GUI 单步点击，而是跨应用/设备的持久状态与可检查的最终成果。用同一虚拟业务任务分别跑 API、CLI、GUI，验收数据库状态、附件、无重复写入、授权范围，而非截图或 Agent 自述。加入延迟/超时与任务中断后的恢复；记录成功率、错误副作用、人工接管、时延和费用。Learn now；先做几个合成任务，无需搭完整六平台。

## Source

[https://arxiv.org/abs/2611.34232](https://arxiv.org/abs/2611.34232)
