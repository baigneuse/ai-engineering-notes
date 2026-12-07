---
id: "fieldnote:2026-12-mcpfs-filesystem-tools"
title: "Field Note — mcpfs：按需工具发现与 Unix 文件接口"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-07
source_urls:
  - "https://github.com/openai/mcpfs"
  - "https://i10x.ai/news/openai-mcpfs-mcp-servers-filesystem-fuse-test"
  - "https://synon.co.jp/article/news/2026-12-07-github-ai-daily"
related_ids:
  - "concept:agent-harness"
  - "concept:agent-governance"
  - "event:2026-12-01-freehand-harness"
evidence_status: "research synthesis; distinguish reported local tests from unexecuted proposals"
---

# Field Note — mcpfs：按需工具发现与 Unix 文件接口

> 工程实践公开版：来源行为、作者主张、可复现实验设计和已执行的本地验证应分别对待。本文不代表生产级部署与独立基准复现。

## 2026-12-01 至 12-06：Evidence B

OpenAI Rust developer demo，Linux FUSE 或 VM virtio-fs；resource/skill → 文件，tool → 可执行脚本，search → 本地索引。按需查看 schema/帮助，避免每轮把大量工具定义塞入上下文。12/7快照约2.5k Stars、130 Fork、6 Issues、27 PR、主分支1 commit；第三方 12/7 报告前一日实测+1,247 Stars，非全周净增。独立媒体 i10X 报告12/5 Debian测试，升级 Rust 后编译28秒，文档 MCP server 5工具可用，工具清单3,224 bytes vs ls 89 bytes，非 token 或端到端费用对比。未亲测。[https://i10x.ai/news/openai-mcpfs-mcp-servers-filesystem-fuse-test](https://i10x.ai/news/openai-mcpfs-mcp-servers-filesystem-fuse-test) ; [https://synon.co.jp/article/news/2026-12-07-github-ai-daily](https://synon.co.jp/article/news/2026-12-07-github-ai-daily)

## Study and experiment

读 src/vfs/fusefs/virtiofs/tests，关注发现、缓存失效、异步取消与权限语义。用本地合成 MCP fixture 比较预载全部 schema 和文件按需读取，固定任务，测成功率、schema token、tool round trips、延迟、发现失败；另测超时后远端状态、重复写、权限与 remount 后 schema 更新。只读 mount 并不意味着工具无副作用；交互 OAuth、sampling、elicitation 不支持；不要用真实凭据或生产系统测试。无需重做协议。Learn now / Try isolated.
Related Concept IDs: concept:agent-harness; concept:agent-governance. Related Event IDs: event:2026-12-01-freehand-harness.
