---
id: "fieldnote:2026-11-agibot-physical-reasoning-data"
title: "Field Note — AgiBot Physical Reasoning：Goal×State→Decision→Action 的数据与评测设计"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-28
source_urls:
  - "https://www.agibot.com/article/231/detail/129.html"
  - "https://github.com/OpenDriveLab/AgiBot-World"
  - "https://huggingface.co/datasets/agibot-world/AgiBotWorld2026"
  - "https://www.agibot.com/news/newsroom/post-129"
  - "https://www.agibot.com.cn/article/315/detail/253.html"
related_ids:
  - "concept:world-model"
  - "concept:agent-evaluation"
  - "event:2026-10-22-agibot-world-physical-reasoning"
  - "debate:world-model-vs-physical-simulator"
evidence_status: "source-reviewed design; synthetic example only; Release 4 sample audit and policy evaluation not run"
---

# Field Note — AgiBot Physical Reasoning：Goal×State→Decision→Action 的数据与评测设计

## 复核｜2026-12-28：画面相同，为什么动作应该不同？

设想机器人寻找钥匙，三只抽屉都关着。第一次到达与已经查看前两只但未找到钥匙时，相机画面可能一致。继续检查的动作却不同；若训练仅保存图片和下一动作，样本之间的矛盾不一定能靠增加数据量消除。缺失的是任务历史。

[AGIBOT Release 4 英文公告](https://www.agibot.com/news/newsroom/post-129) 介绍在同目标下变更初态、约束、进度及执行路径的数据设计；宣布日 10-22，网页日期 10-23。高层问答与低层轨迹分工允许分别研究计划选择及操作执行。数据卡的 Metadata Files、Features Schema、Annotation Layers 说明状态/动作、摄像头与分段标注的通用存储方式；未抽样验证 Release 4 特定文件覆盖。旧公告不可访问的记录及[中文说明](https://www.agibot.com.cn/article/315/detail/253.html) 保留，后者本轮未能直接复核。

关键反例：标注者可能知道钥匙在哪里，执行策略却尚不知道。如果把真值作为运行输入，评测就变成读取答案。需要独立区分训练监督、决策时可见的观察与记忆、以及评分真值。高层计划选择抽屉，低层策略打开并观察；打不开不等于查过，遮挡导致无法确认也不等于不存在。状态更新必须依据实际结果。

拟议测试：为相同初始画面设置不同检查历史、打开失败、遮挡、目标变化，比较固定序列、带历史策略、可主动确认的策略。不要把唯一参考路径误当唯一正确路径；分别记录目标达成、重复/遗漏检查、无效动作、未知状态。先合成测试，再用少量获许可样本验证时间对齐和字段在决策时的可获得性，防止答案泄漏。真实数据采样、模型训练、策略评测均未执行。数据卡标示 CC BY-NC-SA 4.0，不默认商业复用；不转载样本。

与 `debate:world-model-vs-physical-simulator` 的区别：真实演示提供已走过的路径，不自动提供未选择动作的反事实；生成模型增加感官变化，也不保证隐藏状态或历史一致。两者可以互补，不能互相证明。相同订单页面对应已提交待回执与尚未提交的区别同样需要权威状态和历史，而不是只读界面。可迁移的是观察、记忆、授权、结果判据的分离，而非照搬机器人动作。

本次抽屉反例是解释性虚构场景，参考公告的搜索用品例子而非厂商实测；原始历史逐轮讨论及精确锚点缺失。阅读正文与旧工程档案共同保留，实际效果、许可细节和历史论证完整性待验证。

---

## 历史公开档案（保留原判断）

# Field Note — AgiBot Physical Reasoning：Goal×State→Decision→Action 的数据与评测设计

> 公开工程研究笔记。不能将单一来源的实验/案例归因推广为独立生产结论。

> 
**历史复核 · ****2026-11-15**｜AGIBOT 官方 2026-10-22 Release 4 声明 + 官方 Hugging Face 2026 数据集卡。发布事实与公开数据格式可核；数据质量、模型在真实环境的泛化及商用有效性未独立复现。两份资料覆盖层级不同：通用 2026 数据集结构不应被自动当作 Release 4 每一子集的完全相同 Schema。


## 1. Problem / 为什么单一动作数据不够

传统机器人模仿数据更擅长“看到场景后执行某个动作”，但现实任务需在同一个目标下依据初始数量、遮挡、空间占用和任务进度改变步骤。酒店 minibar 补货到三瓶，需要先确认现有满瓶和空瓶；拿被盒子挡住的钥匙，则先判断可抓取性或移开障碍。若仅把每段视频映射为动作标签，会失去决策前提和执行中状态变化。

官方称 Release 4 从 manipulation difficulty 转到 decision-making complexity，包含同一目标、多种状态、多条执行分支与成功/错误样本。**这是厂商披露的设计，不代表模型已具备可靠的物理推理能力。**

## 2. Architecture / 可迁移的数据层

```txt
Goal / High-level instruction
  + Initial scene state (quantity, occlusion, occupancy, progress)
  + History / observations
  -> Task Frame: current subgoal & [start,end)
  -> Instruction Segment: skill, step & [start,end)
  -> Object grounding: camera + 2D bbox / spatial target
  -> Action trajectory: observation.state / action / timestamp
  -> Result label: success / wrong object / wrong quantity / missed prerequisite
  -> updated state -> next decision
```

官方 2026 Hugging Face 数据卡使用 LeRobot v2.1 格式：`meta/info.json` 定义 schema/path templates；`episodes.jsonl` 记录 episode、task、length；Parquet 保存 episode 状态/动作数据，MP4 保存不同摄像头画面；`key_frame` 与 `instruction_segments` 提供 Task Frame / bbox / step labels。**这是数据卡披露的通用结构；Release 4 专属字段和覆盖率仍应针对抽样文件确认。**

官方 Release 4 声明九类能力：attribute-constrained/context-conditioned selection、manipulation feasibility、precondition reasoning、goal-directed search、quantity/state reasoning、long-horizon planning、memory/state maintenance、subtask ordering。任务困难度 Easy/Medium/Hard 是发布方的分类。

## 3. 为什么这种设计有意义 / Alternatives

- 固定 scripted sequence 适用于稳定环境，但无法覆盖“同目标、不同初态”的路径选择。
- 纯视觉标签可支持对象检测，却无法还原“为什么先移动盒子”这种 precondition 与状态维护。
- 将高层决策与低层动作联动标注，允许分别测 decision correctness 与 manipulation success，失败更容易定位；但推理标注质量仍可能由标注人员判断偏差影响。
- 这是用于学习/评测的 demonstration data，不等于能够精确预测物理后果的 world simulator；不要把 Physical Reasoning 与生成式 World Model 混为同一种对象。

## 4. Quality / Cost / Approval gates（建议实验，尚未执行）

设计最小可复现的 **state-conditioned task evaluation**：

1. 先仅检查公开 dataset card 和 license；选定一项任务、两个初始状态，避免下载整个巨型语料。
2. 记录 `task_id`、`episode_index`、`initial_state`、`goal`、`subgoal`、`action`、`outcome` 和相关帧时间戳。
3. 由人工复核 state / action / outcome 是否时间对齐，若 bbox 或 step label 缺失就明确标记 missing，不生成假标签。
4. 做三种基线：(A) 固定动作序列；(B) 根据当前状态选择计划；(C) 状态选择 + 失败后重新规划。报告 goal success、precondition violation、quantity error、recovery rate、人工复核成本。
5. 隔离 train / validation 的场景、对象排列、任务族，防止同一场景近邻样本泄漏导致虚高。
6. 预算门：官方样本包标示约 7 GB；本地先用元数据/少量可用帧，小机器不做大模型全量训练。涉及真实机器人动作必须在仿真或人审批准的安全测试环境内执行。

## 5. Failure modes / 边界

- 训练集强调若干条件，模型可能记住背景，不是真正按目标推理；必须做 OOD / state perturbation。
- 视觉遮挡会使真实状态不可观察：应显式支持 unknown、主动探查和暂缓动作。
- 录制成功率不能等同自主执行率，轨迹演示包含人类控制和环境预置的可能性。
- 数据版本和说明可能变化；官方旧仓库 [OpenDriveLab/AgiBot-World](https://github.com/OpenDriveLab/AgiBot-World) 主要介绍 2024–25 Alpha/Beta/GO-1，**不能拿来证明 2026 Release 4 的每项实验结论**。
- Hugging Face 当前 License 显示 **CC BY-NC-SA 4.0**；不可默认将样本用于商用模型或交付，需核对实际许可及素材来源。

## 6. Transferability / 实用价值

- **Learn now：**从 “Goal → state → subgoal → action → observed result” 理解长期任务状态语义，应用到 AI Agent、Workflow、机器人。
- **Try now：**先抽一项任务做标注一致性与两种初态的决策对照表；不跑机器人。


- **Skip：**近期不做大规模 GPU 训练、全库下载、真实机器人部署。

## 原始来源 / Evidence

- [AGIBOT official release announcement — 2026-10-22](https://www.agibot.com/article/231/detail/129.html)
- [AGIBOT WORLD 2026 Dataset card / format / license](https://huggingface.co/datasets/agibot-world/AgiBotWorld2026)
- [Older AgiBot-World project — separate generation](https://github.com/OpenDriveLab/AgiBot-World)

Related Concept IDs: `concept:world-model; concept:agent-evaluation`. Related Event IDs: `event:2026-10-22-agibot-world-physical-reasoning`. Portable ID: `fieldnote:2026-11-agibot-physical-reasoning-data`.

关联：World Model（对比概念；并非同义），Agent Evaluation（可迁移评测方法）。
