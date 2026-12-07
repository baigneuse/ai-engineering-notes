---
id: "fieldnote:2026-11-eian-video-workflow"
title: "Field Note — Eian: Claude Code × Codex × Seedance AI 视频工作流"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-11-09
source_urls:
  - "https://xarticles.io/articles/claude-code-codex-seedance-ai"
  - "https://chunduai.com/tutorials/claude-code-seedance-video"
related_ids:
  []
evidence_status: "public-source workflow synthesis; cost and quality not independently benchmarked"
---

# Field Note — Eian: Claude Code × Codex × Seedance AI 视频工作流

> 公开工程研究。已将私人定制建议泛化为通用实践用途。具体性能与成本尚未独立复现。

> 
这条值得收录，不是因为它在 X 上爆火，而是因为它把多模型视频生成从“不断抽卡”改造成了一套有角色分工、前置质检和成本门控的可复用生产流程。


## 这是什么

Eian（@EianLu）在 2026-11-05 发布长文，展示用 **Claude Code + Codex + Seedance + ffmpeg/Python** 从想法走到成片的完整 AI 视频工作流。

公开镜像与二次实测资料显示，其核心分工是：

- **Claude Code：导演 / orchestrator** — 写故事、分镜、所有生成提示词，检查图片与视频，最后调用代码完成后期。
- **Codex：画师** — 生成角色设定、样帧、每个镜头的首帧/尾帧。
- **Seedance：动画师** — 将首尾帧和提示词转为视频片段。
- **Human：老板 / gatekeeper** — 定方向、确认视觉风格、批准付费生成、做最终验收。

## 真正值得学的不是“三个工具”

核心原则是 **把错误挡在昂贵环节之前**：

```txt
Idea
→ Story / storyboard
→ Text review
→ Character + key frames
→ Image review
→ Paid video generation
→ Video review
→ Code-based post production
→ Cold final review
```

这本质上是一个 **cost-aware staged pipeline**：能在文字阶段修的错误，不进入图片；能在图片阶段修的错误，不进入按秒收费的视频生成。

## 质量门（Quality Gates）

### Gate 1 — 剧情 / 分镜

在出图前先确认：故事结构、镜头顺序、角色行为、场景连续性。

### Gate 2 — 静帧

在付费视频生成前检查：人物一致性、左右方向、物体比例、构图、服装/道具连续性、首尾帧能否自然过渡。

### Gate 3 — 视频片段

生成后再检查动作是否符合预期、镜头运动、形变、连续性与节奏。能通过剪辑/代码修复的问题优先修，不立即重新生成。

### Gate 4 — Cold Review

最后让一个没有参与前面制作过程的新 Agent / 新视角看成片，模拟第一次观看的观众，降低“做久了自己看不出问题”的盲点。

## 为什么它是 Agent / Workflow 知识，而不只是 AI 视频教程

这套设计可抽象成：

**Orchestrator → Specialist models/tools → staged review gates → costly action approval → automated post-processing → independent evaluator**

它可以迁移到很多企业/个人工作流：

- 报告生成：outline → evidence check → draft → number check → final render；
- Coding Agent：plan → code → unit test → integration test → deploy approval；
- 数据分析：hypothesis → data quality → calculation → interpretation → executive output；
- RAG：retrieval → evidence check → synthesis → citation verification；
- 图片/3D/游戏资产：concept → low-cost preview → expensive render → QA。

## 成本思想

视频是非常适合观察 Agent 成本控制的场景，因为后端生成通常直接按时长/调用收费。

这套流程实际上在优化：

$$
Expected\ Cost = \sum_i P(error_i \ survives\ to\ stage\ j) \times Cost_j
$$

越早发现错误，越能避免它进入高成本 stage。

这和企业 Agent 的 AI FinOps、approval gate、progressive validation 是同一类思想。

## 可迁移实践价值

### Learn now — 高

重点学 **工作流设计，不是视频 prompt**：怎么让不同模型各做最擅长的部分；怎么安排 review gate；怎么把 expensive action 放到流程后面。

### Try now — 中高

如果以后做作品集演示、创作项目或产品介绍视频，可以直接借用“脚本 → 静帧 → 视频 → 代码后期”的方法，不需要一开始就投入大量视频抽卡成本。

### Portfolio / 个人资产 — 高

可以把这套模式迁移成一个更通用的 **Cost-aware Agent Workflow Pattern**，加入现有 Agent Eval / Governance 研究：每个 stage 设置质量门、成本门和人工审批。

### Career relevance — 高

它非常适合解释 **AI 企画不等于选一个模型**：真正产生 ROI 的 often 是任务拆解、模型路由、质量门、成本控制和 human approval 的组合。

## 不应该照抄的部分

- 工具组合会很快变化，Claude/Codex/Seedance 不是长期知识本身。
- X 上的互动量只能证明传播，不证明所有结果都可复制。
- 审美与创意仍高度依赖人类方向选择。
- 不同视频 API、模型版本和定价会改变具体成本。

## 来源与证据

- 原作者：Eian（@EianLu），X 长文，2026-11-05。
- [可访问的文章镜像](https://xarticles.io/articles/claude-code-codex-seedance-ai)
- [第三方拆解与实测](https://chunduai.com/tutorials/claude-code-seedance-video)

**Evidence status：** 工作流公开存在与结构可核实；具体传播数字、成本和模型效果会随时间/平台变化，不作为稳定知识。
