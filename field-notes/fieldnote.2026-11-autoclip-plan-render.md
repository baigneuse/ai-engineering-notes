---
id: "fieldnote:2026-11-autoclip-plan-render"
title: "Field Note — AutoClip：语义切片、编辑计划与本地渲染分层"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-11-30
source_urls:
  - "https://github.com/zhouxiaoka/autoclip"
  - "https://github.com/zhouxiaoka/autoclip/releases"
  - "https://github.com/arielshakaramiro/trending-ai-repos"
related_ids:
  - "concept:agent-harness"
  - "concept:agent-evaluation"
  - "event:2026-11-25-solve-vision-with-code"
evidence_status: "research synthesis; distinguish reported local tests from unexecuted proposals"
---

# Field Note — AutoClip：语义切片、编辑计划与本地渲染分层

> 工程实践公开版：来源行为、作者主张、可复现实验设计和已执行的本地验证应分别对待。本文不代表生产级部署与独立基准复现。

## Source / traction

11/23–28 第三方榜单 tracker 记录连续6日上榜、累计榜单新增4,974 stars（不是严格净增量）。11/29–30 repo 快照18.6k stars、2.7k forks、1,648 commits、30 open issues、9 open PR。README 有样片、文档、桌面/CLI/MCP、公开构建；项目自述主要由单人维护，存在 bus factor，实际生产用户数未验证。v1.6.4 11/29 pre-release 新增参考素材到可复用模板、预览与撤销，以及 prepare_media/render_from_plan 免额外 API key 的分段接口和插件；仍 beta，不假定订阅登录符合所有服务条款，不建议绕过 OS 签名警告。来源：[https://github.com/zhouxiaoka/autoclip/releases](https://github.com/zhouxiaoka/autoclip/releases) ; [https://github.com/arielshakaramiro/trending-ai-repos](https://github.com/arielshakaramiro/trending-ai-repos) .

## Transferable pipeline

授权源视频→字幕已有则复用，否则 ASR→带时间码的 transcript→LLM 提名语义完整段落/编辑计划→FFmpeg 本地切片、字幕和排版→审核/输出。桌面 Tauri、React + FastAPI，MCP/CLI 与 GUI 分开。参考素材的模板抽象成色彩、字型、运动与布局；本地渲染≠全链本地，云分析可能发送 transcript、帧或音频。创新在实用分层、统一界面、可编辑模板及工具集成，而非 ASR/FFmpeg/LLM 摘要本身。

## Quality / cost gates

使用自己有权使用的5–10分钟录屏，抽查字幕时间码和多语言专名；检查 clip 开头/结尾、原话含义是否因省略前提而反转、9:16 裁切是否遮住信息、音画同步与字幕安全区；输出前人工批准，不自动发帖。README 报告 Apple Silicon 上既有字幕 103分钟→10 clips 7.5分钟/估计 LLM 0.09元；无字幕 172分钟→10 clips 29.5分钟/0.20元；排除 cloud ASR、AI image 和人工审核，未独立复测。低配置设备优先已有字幕/小素材，比较本地转码墙钟时间与人工审核。不要安装未经核验的 pre-release 或将私有视频传到未知 provider。Try selectively / Learn now / personal asset；不要求再开发一个平台。

Related Concept IDs: concept:agent-harness; concept:agent-evaluation. Related Event IDs: event:2026-11-25-solve-vision-with-code.
