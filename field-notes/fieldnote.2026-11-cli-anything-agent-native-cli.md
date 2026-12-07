---
id: "fieldnote:2026-11-cli-anything-agent-native-cli"
title: "Field Note — CLI-Anything：将 GUI 软件转换为 Agent-native CLI"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-11-30
source_urls:
  - "https://github.com/HKUDS/CLI-Anything"
  - "https://arxiv.org/abs/2606.03854"
  - "https://github.com/arielshakaramiro/trending-ai-repos"
  - "https://github.com/HKUDS/CLI-Anything/pulls"
  - "http://HARNESS.md"
  - "http://TEST.md"
related_ids:
  - "concept:agent-harness"
  - "concept:agent-evaluation"
  - "event:2026-11-25-os-omni"
evidence_status: "research synthesis; distinguish reported local tests from unexecuted proposals"
---

# Field Note — CLI-Anything：将 GUI 软件转换为 Agent-native CLI

> 工程实践公开版：来源行为、作者主张、可复现实验设计和已执行的本地验证应分别对待。本文不代表生产级部署与独立基准复现。

## Source / traction

既有项目（论文 2026-06 [https://arxiv.org/abs/2606.03854](https://arxiv.org/abs/2606.03854)），非本周首发。第三方 trending tracker 11/23–28 报告连续6日上榜、累计榜单新增5,366 stars（非完整 GitHub 净增量），11/29–30 repo 快照68.1k stars、6.3k forks、893 commits、114 open issues、约228 open PR；PR 列表可见多名贡献者在11/26–28 提交实际修复（3MF 单位转换、Audacity 音频解码、LibreOffice master page、ComfyUI API）。关注度与代码活动可信，生产使用/下载数未独立验证；PR backlog 意味维护压力。来源：[https://github.com/arielshakaramiro/trending-ai-repos](https://github.com/arielshakaramiro/trending-ai-repos) ; [https://github.com/HKUDS/CLI-Anything/pulls](https://github.com/HKUDS/CLI-Anything/pulls) .

## Architecture and tradeoffs

核心不是生成 shell 命令，而是从真实软件 API/源码建立命令树、状态/项目文件、JSON 输出、可重复测试、原生渲染 backend，再增量扩展 CLI。读 cli-anything-plugin/[HARNESS.md](http://HARNESS.md) 与单软件 agent-harness/tests/[TEST.md](http://TEST.md)；真实渲染避免假替代导致效果丢失。CLI/typed API 更容易组合与回放，GUI 更通用但易被 UI 变更打断；开发 wrapper 有初始成本、版本兼容维护、权限与状态变更风险。

## Reproduction design

选 Blender 或 LibreOffice 的3项操作，用固定输入比较 GUI、CLI、原生 API；验收原生程序输出、schema、exit code、尺寸或文档结构、错误处理和重复执行，记录时间、token、人工修复。不要让 generated wrapper 自行执行未知依赖或访问真实凭据。可对 seat geometry 导出使用同样方法但不冒充真实场馆校准。Learn now / Try selectively / Career relevance。测试未实际执行。

Related Concept IDs: concept:agent-harness; concept:agent-evaluation. Related Event IDs: event:2026-11-25-os-omni.
