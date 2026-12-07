---
id: "fieldnote:2026-12-visual-harness-source-comparison"
title: "Field Note — Maarten Grootendorst：四种 Agent Harness 源码对照"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-07
source_urls:
  - "https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses"
related_ids:
  - "concept:agent-harness"
  - "concept:agent-memory"
  - "debate:model-vs-harness-capability"
evidence_status: "research synthesis; distinguish reported local tests from unexecuted proposals"
---

# Field Note — Maarten Grootendorst：四种 Agent Harness 源码对照

> 工程实践公开版：来源行为、作者主张、可复现实验设计和已执行的本地验证应分别对待。本文不代表生产级部署与独立基准复现。

## 2026-11-30; Evidence B — version-pinned source walkthrough, not benchmark

Independent ML author compares TinyAgent v0.1.1, Pi v1.2.0, OpenCode v2.0.29, Hermes 0e427d7, OpenClaw v2026.10.3 through 30+ diagrams. Pi minimal extensible loop; OpenCode shared server and sessions; Hermes learning/skills feedback; OpenClaw multiple chat channels and assistant integration. Source explains differences in prompt assembly, tools, state and memory; no comparative success/cost proof. Code changes quickly.

## Reusable study workflow

Pin commit/version → trace one tool call from user message through context building, model request, tool dispatch, state persistence and next loop → map interfaces and control boundaries → compare identical task, time/token budgets, state restart, approval and trace replay → retain diagram and references. Don't infer better performance from code size or number of features; check permissions and external state separately. Learn now / architecture reading. Related Concept IDs: concept:agent-harness; concept:agent-memory. Related Debate IDs: debate:model-vs-harness-capability.
