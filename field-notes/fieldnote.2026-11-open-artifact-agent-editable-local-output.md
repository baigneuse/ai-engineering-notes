---
id: "fieldnote:2026-11-open-artifact-agent-editable-local-output"
title: "Field Note — Open Artifact：Local-first 可编辑成果物与 Agent 双向反馈"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-11-23
source_urls:
  - "https://github.com/JimLiu/open-artifact"
related_ids:
  - "concept:agent-harness"
  - "concept:agent-governance"
  - "concept:agent-evaluation"
  - "concept:agent-observability-trace"
evidence_status: "research synthesis; local tests only where explicitly stated"
---

# Field Note — Open Artifact：Local-first 可编辑成果物与 Agent 双向反馈

> 公开的技术研究记录。来源主张、可迁移方法、待执行实验及已执行实验的边界以正文为准。

## What was found

- [JimLiu/open-artifact](https://github.com/JimLiu/open-artifact) 的公开源码，2026-11-23 GitHub 快照：351 Stars、47 Forks、100 commits、1 open issue，仓库内含 E2E 测试、CLI、MCP/plugin host adapters 和中英文 README。缺乏上一周相同口径 snapshot，不能量化 star velocity；低 issue 数也可能是新项目未有大量用户，不应视作生产成熟。
- 自称继承并重构 `baoyu-design`；并不是“本周发明了 Agent Artifacts”。聚焦 agent-/model-agnostic 的成果物保存格式与人机反馈闭环。
- Related Portable IDs: `concept:agent-harness`, `concept:agent-governance`, `concept:agent-evaluation`, `concept:agent-observability-trace`.

## New / useful architecture

Agent 生成普通本地文件 → local daemon 将它展示成可编辑的类型化 artifact → 人工直接移动画布/改文本/加 comment → “Send to agent” 把明确批注送回 agent context → agent 仅修改要求的部分 → 导出标准文件。支持 slides, design, design system, whiteboard, sheets, dashboards, docs, motion；每类有自己的 content schema/CLI/editor。核心资产不是 LLM prompt，而是**结构化持久 artifact + 人工编辑器 + delta/comment-to-agent round trip**，使 agent 结果真正有版本、可复用且可迁移。

## Practical test

1. 先选一个小的 3 页产品说明 deck 或一张图表（只用假数据），通过官方 quickstart 在本地生成。
2. 直接在编辑器修改某个标题、页面顺序、颜色；检查导出的 PPTX/PDF 与导入后的源文件是否一致。
3. 留两个定位到元素的 comments：一个纯排版、一个涉及事实；让 agent 回改后比较源文件 diff（只应有指定区域被改）。
4. 构造误触/失效：网络断连、daemon 重启、多个 editor 同时变更、角色不符的评论、导出字体缺失；记录 merge conflicts、数据丢失风险。
5. 若接到真实工作流，必须检查 local daemon 只监听本地、auth/CSRF/路径遍历、敏感文档不被 agent 或外部插件间接上传，产物保存位置/备份与版本控制。

## Costs, caveats, actual usage

局部修改和批注减少“整份重生成”的返工；代价是格式/渲染一致性，8 种类型的维护成本，daemon 插件信任边界，PPTX/Excel 等复杂导出兼容性。项目有足够可读架构与 e2e 测试值得看代码（协议、daemon、每类 schema、comment plumbing），但初期 Stars/Forks 非成熟度保证；我们未独立安装测试。

## Portfolio / relevance

**Try now / Build into personal asset**：结合需要版本化和双向批注的产品演示/分析报告做一次 3 页 prototype；可用它学习 Agent UI 与 artifact contract，不要在缺乏需求时全套迁移你的 Notion 知识库。
