---
id: "fieldnote:2026-11-eian-video-workflow"
title: "Field Note — Eian: Claude Code × Codex × Seedance AI 视频工作流"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-29
source_urls:
  - "https://xarticles.io/articles/claude-code-codex-seedance-ai"
  - "https://chunduai.com/tutorials/claude-code-seedance-video"
  - "https://x.com/EianLu/status/2118317430665613741"
  - "https://docs.byteplus.com/en/docs/modelark/create-video-generation-task-api"
related_ids:
  - "concept:ai-finops"
  - "concept:agent-evaluation"
evidence_status: "third-party single-shot report; 5 synthetic cost assertions rerun; original full text and actual video workflow unverified"
---

# 审核比重拍还贵：多模型视频工作流究竟在优化什么？

2026-12-29 · 研究深化；原 2026-11-09 公开笔记保留于文末。

设想一段五秒海边动画：猫在台阶上听到海鸥叫声，耳朵动一下，镜头缓慢推近。角色是否一致可以在静帧阶段发现，但动作自然程度、镜头节奏与音画同步要等视频生成后才能判断。问题不是增加多少个审核 Agent，而是哪一种错误能在哪个阶段被可靠地发现。

## 从提示词转向制作合同

Eian 2026-11-05 分享了 Claude Code、Codex、Seedance 与代码后期的分工（[文章索引](https://xarticles.io/articles/claude-code-codex-seedance-ai)，[原帖](https://x.com/EianLu/status/2118317430665613741)；本轮索引仅可见引言，原帖无法直接读取）。其流程细节主要由 [11-06 的第三方单镜头复现](https://chunduai.com/tutorials/claude-code-seedance-video) 支持。分镜明确角色、视角与动作，首尾帧固定可见状态，文字约束中间过程，成片才是最终验收对象。

两幅各自正确的图片也可能对应不同的运动解释：角色移动与摄影机变焦有时会产生相似的位置变化。复现者报告，审核 Agent 对镜头推近方向曾作出相反判断；使用本地测量工具之后才解决该问题。复现者还遇到原定图像工具不可用的情况，改用图像 API。这既是评审证据不足的例子，也是工具可用性与宿主配置不同的反例，不是全部工作流的独立实证。

可计算的命题应该由确定性测量支持，风格与叙事仍需要判断。审核角色默认只读已批准素材，必要时在隔离位置运行计算；制作角色另行获得生成与写入授权。成片由独立视角观看、试听，抽帧不能验证全部运动和声音。

## 什么时候前置审核反而不划算？

旧笔记强调把错误留在便宜的阶段修正。但第三方报告的一次实验中，四轮审核估算为 1.37 美元，Seedance 2.5 单次生成约 1.17 美元。这是特定历史实验的估算和报告，非当前报价或本研究实付账单。它显示前置审核本身也可能是昂贵的工作。

构造一个简化模型。单次生成成本 c；未审核的每次失败概率 p；一次性审核费用 a；审核后失败概率 q。假定独立重试直至成功、单次价格固定，且失败只产生重新生成成本：

- 不审核：c / (1-p)。
- 审核：a + c / (1-q)。

取报告中的 a=1.37、c=1.17，并**假设** q=0.2，则审核路线期望费用为 2.8325 美元。若 p=0.5，不审核只需期望 2.34 美元；若 p=0.7，则需 3.90 美元。由两式相等可解得临界 p 约 58.7%。失败概率完全是假设，不是视频实验测得的成功率。

因此，“更早检查”只是候选策略，审核要减少足够多的返工才有成本收益。若重试相关、审核每次都收费、质量标准变化、有重试上限或时间损失显著，上式不再足够；应按实际条件重新建模。

可以先检查尺寸、素材版本、可测的帧对齐和明确约束，再将剩余问题交给主观审核。审稿循环要有预算、轮次上限和独立的付费批准。记录实际支出与素材版本，才能判断审核是否在改善生产而非制造额外工作。

## 从视频迁移到其他工程

例如数据库发布前，重复阅读 SQL 并不能替代固定输入的查询回归测试；需求中不明确的业务口径又不能只靠测试解决。应按错误类型选择证据：可测的实现错误、需要领域判断的规格错误和只有运行后才能观察的结果错误。下一次研究应估计各类审核能减少多少返工，而非单纯统计审核通过次数。

## 论证演化与复现

旧 11-09 笔记提出分阶段质检与独立终审。原作者的工作流、第三方的单镜头报告、本次 AI 提出的费用反例与概率模型是不同证据层。历史精确锚点及原始作者全文未恢复，不将新增推导归给原作者或读者。旧档案中“越早越省”是需要限定的经验法则，不是普适定理。

本次公开同步独立复跑 Python Decimal 算例，5/5 断言通过：

```python
from decimal import Decimal as D
c, a = D('1.17'), D('1.37')
cost = lambda p, g: g + c / (1 - p)
assert a > c
assert cost(D('.2'), a) > cost(D('.5'), D(0))
assert cost(D('.2'), a) < cost(D('.7'), D(0))
assert cost(D('.2'), a) == D('2.8325')
assert a / c > D(1)
print(1 - c / cost(D('.2'), a))
```

未生成视频、调用模型 API 或检查真实账单，未复现整片、多 Agent 协作或进行独立观众验收。[BytePlus API 文档](https://docs.byteplus.com/en/docs/modelark/create-video-generation-task-api) 本次仅能确认页面及更新日期，不能核对当前参数及价格。原文索引、第三方报告及未能打开的历史原帖均保留来源状态。

## 历史档案｜2026-11-09（旧公开版保留）

以下为原有研究记录，其中关于越早检查越节约的论断由上文补充成本反例。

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

制作通用演示或产品介绍视频时，可以直接借用“脚本 → 静帧 → 视频 → 代码后期”的方法，不需要一开始就投入大量视频抽卡成本。

### 可复用工程模式

可以把这套模式迁移成一个更通用的 **Cost-aware Agent Workflow Pattern**，加入现有 Agent Eval / Governance 研究：每个 stage 设置质量门、成本门和人工审批。

### 系统设计价值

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
