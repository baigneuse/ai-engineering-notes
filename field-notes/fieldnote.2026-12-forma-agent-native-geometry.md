---
id: "fieldnote:2026-12-forma-agent-native-geometry"
title: "Field Note — Forma：声明式几何与 Agent-native CAD"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-07
source_urls:
  - "https://github.com/wrong-nebula/forma"
  - "https://upcurrent.dev/github-trending-archive/"
related_ids:
  - "concept:agent-harness"
  - "concept:agent-evaluation"
  - "debate:programmatic-vs-generative-visual-reasoning"
evidence_status: "research synthesis; distinguish reported local tests from unexecuted proposals"
---

# Field Note — Forma：声明式几何与 Agent-native CAD

> 工程实践公开版：来源行为、作者主张、可复现实验设计和已执行的本地验证应分别对待。本文不代表生产级部署与独立基准复现。

## Evidence B/C — public code, author benchmarks

12/2 创建，12/7快照约11.1k Stars、894 forks、167 commits、46 issues、88 PR。第三方12/3记录约+4,028日新增；不能推断留存或生产采用；贡献者数量/发布稳定性未独立核实。[https://upcurrent.dev/github-trending-archive/](https://upcurrent.dev/github-trending-archive/) 。GPL-3.0-or-later。Rust/WASM，Forma-Pipe 声明式几何、语义 face/edge selector、严格 manifold CSG、事务快照、几何检查、无 GPU 渲染、GLB/STEP等输出；不是完整 Blender 等价实现。README 标题1.2MB而正文~1.7–1.8MB native，版本与构建目标要锁定。作者报告特定12模型测试 token 3.49倍减少及通过率95.5–100%；未独立复现，不外推到完整建模、材质、动画、IFC或任意复杂曲面。

## Workflow / quality gates

固定尺寸及单位→生成声明式脚本→严格 eval→lint/inspect（闭合、非流形、孔、壁厚、碰撞）→多视角和截面→导出→独立库重读核验；变更保留事务快照，比较原脚本、渲染和目标容差。读 grammar/、crates/、`bench/stress_matrix_100.py`、`docs/VERIFICATION_REPORT.md` 与 tests/。比较 Blender bpy 与 Forma 在10个自己生成的未见机械形状上，衡量几何正确率、token、耗时、可编辑性、失败恢复。要审查依赖与GPL分发义务。Try selectively / Study code。Related Concept IDs: concept:agent-harness; concept:agent-evaluation. Related Debate IDs: debate:programmatic-vs-generative-visual-reasoning.
