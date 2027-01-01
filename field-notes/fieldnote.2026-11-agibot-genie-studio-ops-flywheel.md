---
id: "fieldnote:2026-11-agibot-genie-studio-ops-flywheel"
title: "Field Note — Genie Studio 2.0：机器人技能飞轮、任务编排与舰队运维的实际验收门"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2027-01-01
source_urls:
  - "https://www.agibot.com.cn/article/315/detail/254.html"
  - "https://www.agibot.com/news/newsroom/post-130"
  - "https://genie.agibot.com/geniestudio"
  - "https://arxiv.org/html/2503.24278v2"
  - "https://proceedings.mlr.press/v305/zhou25a.html"
  - "https://auto-eval.github.io/"
related_ids:
  - "concept:agent-evaluation"
  - "concept:world-model"
  - "event:2026-10-23-agibot-genie-studio-2-release"
evidence_status: "official announcement and AutoEval paper reviewed; synthetic Python 6/6 rerun 2027-01-01; historical SQLite result recorded; real robot integration untested"
---

# 抽屉已经打开了，为什么机器人还不算完成任务？

2027-01-01 · 阅读版补强。以下是新的 AI 研究解读，历史技术论证保留在后部；未恢复的历史论证不作补造。

设想机械臂正在接受开抽屉测试。如果复位程序没有关好抽屉，下一轮即使机械臂什么也没做，结束照片仍然可能满足成功条件。图像分类器没有看错，错误发生在用结束状态替代本次状态转移的那一步。

## 从单项技能到连续作业

在 CNC 上下料场景中，识别、抓取、移动只是整个任务的一部分。设备状态、工件身份、PLC（可编程逻辑控制器）及 MES（制造执行系统）的交互回执共同决定本次作业是否完成。模型精度无法替代这些条件。

[AGIBOT 英文公告（2026-10-26）](https://www.agibot.com/news/newsroom/post-130) 将 Genie Studio 2.0 分为 Flywheel（数据与模型迭代）、Agent（技能及流程编排）、Monitor（舰队运行及故障管理）。分层的价值是让故障有不同的修复路径：识别错误可能需要修订训练数据，外部系统未回执则应检查接口及状态机，设备故障不能仅靠重训解决。厂商披露 PIA 试验线单操作成功率超过 99.9%、节拍不超过 13 秒，尚无可独立重建全需求分母的明细。旧档案记录中文首发为 10-23，本轮中文原址无法打开，不重新认证该日期。

## 为什么评测装置也需要接受评测？

[AutoEval v2（2025-04-02）](https://arxiv.org/html/2503.24278v2) 与 [CoRL 2025 正式记录](https://proceedings.mlr.press/v305/zhou25a.html) 提供了独立的方法研究（不是 Genie Studio 实测）。其自动评测架构同时包含任务队列、策略执行、结果分类和环境复位。论文 §3 讨论复位验证，§5.3–5.4 报告长期运行中的硬件故障与错误复位；§5.4 的失败分析针对茄子放入水槽的任务，并非本篇抽屉合成案例。复位错误可以令后续试验获得虚假成功。不能因此说作者忽略了复位。

旧判断是技能成功不等于工作流成功，应以独立结果 oracle（判定基准）和需求/尝试双账本验收。新反例说明，即使结束状态 oracle 完全准确，也不能单凭它判定状态变化属于本次任务。必须核对初态、终态及动作归属。如果旧策略更容易使环境无法恢复，静默排除复位失败还会改变策略比较的分母，甚至影响排名。此为机制推论，尚未运行排名误差注入实验。

但并非所有任务都要求发生变化。如果业务契约只是确保抽屉保持开启，初态已打开可记为无需动作的业务完成；它不是一次成功打开抽屉的能力证据。生产环境也不必每次恢复到完全相同的状态，而应证明前序业务已合法终结、下一需求具备执行条件。

## 五条合成试验：终态准确仍可高估能力

| 试验 | 初态 | 终态 | 归属有效 | 仅终态 | 状态转移门 |
| --- | --- | --- | --- | --- | --- |
| A | 关闭 | 打开 | 是 | 通过 | PASS |
| B | 打开 | 打开 | 是 | 通过 | INVALID_START |
| C | 关闭 | 关闭 | 是 | 失败 | FAIL |
| D | 未知 | 打开 | 是 | 通过 | UNKNOWN |
| E | 关闭 | 打开 | 否 | 通过 | FAIL |

E 的否表示已有证据证明结果由任务外动作造成；如果只缺少归属记录，应为 UNKNOWN。这里的归属布尔值是合成假设而非传感器实测。

```python
rows = [('A','closed','open',True),
        ('B','open','open',True),
        ('C','closed','closed',True),
        ('D',None,'open',True),
        ('E','closed','open',False)]
def gate(r):
    if r[1] is None:
        return 'UNKNOWN'
    if r[1] != 'closed':
        return 'INVALID_START'
    return 'PASS' if r[2]=='open' and r[3] else 'FAIL'
results = [gate(r) for r in rows]
checks = [
    sum(r[2]=='open' for r in rows) == 4,
    results == ['PASS','INVALID_START','FAIL','UNKNOWN','FAIL'],
    sum(x=='PASS' for x in results) == 1,
    sum(x in ('PASS','FAIL') for x in results) == 3,
    sum(x=='UNKNOWN' for x in results) == 1,
    results[4] == 'FAIL'
]
assert all(checks)
```

2027-01-01 公开同步实际独立复跑 Python：6/6 断言通过。终态判定 4/5，具备明确初态且可判断的 A/C/E 三项中 1/3 通过，全五项需求中已验证通过数为 1/5。后两者不可混称同一成功率，也不可静默丢弃未知或无效初态。样例不验证真实机器人的能力、复位可靠性或归属测量。

## 迁移：评测前置条件、业务归属与成本

软件 Agent 的新增订单测试同样可能因残留 fixture 而虚假成功。若订单已存在，最终查询只证明状态存在，不证明本次提交成功；需要隔离起点、需求 ID 与尝试 ID、独立提交回执，并区分创建、无需动作、失败与未知。

连续作业应保留重试、人工接管、停机、未执行需求和质量拒收。复位检测及人工抽查会增加每个有效试验的成本，自动重试又消耗设备时间；应分别优化有效评测样本成本及单位合格产品全成本。评测通过不等于真实设备操作授权。

下一研究问题：当复位与结果判定均由学习模型实现时，怎样通过少量独立人工标注、跨时间校准及事件记录发现相关误差？可用固定合成 fixture 注入错误复位、错误判定、重复尝试及未知归属，检查不同策略排名是否稳健。该实验尚未执行。

证据与归属：上述新反例及迁移设计是 AI 研究分析；外部论文是作者报告的实验，厂商指标是厂商主张，均非本地独立产品实测。历史完整论证缺失（anchor_missing），不虚构贡献归属或原文锚点。实际跨模型复用、读者验收、真实设备集成及原三工位十异常实验均未执行。阅读门静态通过，研究门部分满足。

公开证据定位：AutoEval v2 §3、§5.3–5.4；CoRL 2025 正式论文记录；AGIBOT 英文公告 2026-10-26。保留原中文来源历史记录，当前不可直开。

## 历史技术档案（2026-11-19、2026-11-30）

## Portable contract

- Portable ID: `fieldnote:2026-11-agibot-genie-studio-ops-flywheel`
- Related Concept IDs: `concept:agent-evaluation; concept:world-model`
- Related Event ID: `event:2026-10-23-agibot-genie-studio-2-release`
- Source date: 2026-10-23（官方中文首发日）、2026-10-26（英文公告），revalidated 2026-11-19。
- Evidence: 官方产品架构和厂商案例可核；成功率、7 天 / 14 天、仿真差异、24×7 等指标均为厂商主张，未独立复现。

## Problem / 从机器人 Demo 到可持续现场作业

单项 manipulation skill 即使在实验室成功，也不保证完成含 PLC/MES、AGV、设备安全联锁和异常恢复的整条工作流。真正的交付单位应是 `site × workflow version × device fleet × operational outcome`，而非单条模型准确率。核心痛点包括环境迁移、设备接入、异常追责、现场人工接管及复用部署。

## Architecture / Flywheel × Agent × Monitor

```txt
Site requirements + equipment / safety contract
  ├── Flywheel: robot/simulation/open data → train/fine-tune → sim eval → real-robot validation
  ├── Agent: skills + navigation + perception + tool/PLC/MES connectors → workflow DAG/state machine
  └── Monitor: robot/fleet telemetry → task ledger → alerts → remote diagnosis / HITL
                     ↓
           anomalies + verified failures
                     ↓
       dataset issue / workflow patch / model retrain
                     ↓
         staged regression → approved rollout
```

官方说明 Flywheel 连接真机数据、Genie Sim、AGIBOT WORLD 数据和 GO-2/VLA/RL 训练；Agent 以可视化编排技能节点并进行仿真测试；Monitor 追踪多机任务、状态、异常与远程调试。出现错误时，不能一律“重新训练模型”：应区分感知、动作、业务编排、外部系统、环境、硬件/网络原因并选择对应修复层。

## Why this decomposition works / 和替代方案的比较

- 只做 VLA/模型精调：解决部分感知动作能力，不能保证 PLC 握手、MES 幂等、安全联锁和人机协作。
- 只做固定 RPA 式流程：稳定工序效率高，但现场物料和遮挡变化时需明确补救与状态感知。
- 分层 Flywheel/Agent/Monitor：将模型能力、业务流程与生产运行事件分开归因；异常作为可重放资产积累，技能节点和工厂接口能被版本化复用。代价是跨层日志关联、版本追踪、同步/延时及现场整合成本上升。
- 模拟成功不等于真实部署：视觉世界模型、动力学仿真、真实硬件和安全认证都要分开验收。

## Deployment acceptance / 质量、成本与审批

为一条“取件→上料→启动 CNC→卸料”的工作流设计 Stage Gates（建议方法，不是厂商承诺）：

1. **Contract：**定义工件种类、夹具、公差、MES/PLC 协议、权限、机器急停及人工接管条件，记录站点与责任人。
2. **Offline：**对照失败视频与真值检查目标选择、碰撞、摆放误差和缺少前置步骤；隔离训练与测试场景。
3. **Sim → Real：**跨不同光照、反光、障碍、载荷做 holdout；保存模拟与真机结果分母和相同条件，不从一次“误差＜10%”推断全面 sim2real gap。
4. **Approved staged rollout：**机器人动作和 PLC 写入需本地安全控制和授权；先只读观察、受控低速试验，再有限批次；触发安全事件停止执行。
5. **Operations：**每个任务绑定 workflow/model/skill/connector 版本；监控 task pass/fail、MTBF、MTTR、人工接管、Cycle Time、rework/scrap、停机时间和质量问题。
6. **Economics：**将硬件折旧、集成工程时、维护、现场培训、复测、停机损失和人工审核纳入每个可验收成功动作成本；比较固定程序基线与人工基线。

## Failure modes & evidence boundary

- 反光金属造成视觉误检；包装/夹具更换造成位姿漂移；AGV/PLC 回执丢失导致重复执行；Monitor 报警与现场动作不同步；断网后“至少一次”重试导致重复装卸。
- Failure replay 须保留 sensor timestamps、control decision、外部系统 ack 和人工动作记录。涉及工厂/个人的摄像资料须获得授权，不能直接公开或上传第三方 API。
- 厂商报告 PIA 线单次操作成功率＞99.9%、≤13 秒与 24×7 验证；需要进一步明确分母、计数周期、人工补救、设备故障及质量拒收。广州地铁 60+ 设备并不直接证明独立处理复杂任务。
- **Genie Master：**历史队列此称呼未在本轮核验的 AGIBOT 官方产品文档中确认；保留为未识别别名，不臆断为独立产品。

## Practical micro-lab（未运行）

不需要真实机器人。用自建 JSON state machine 仿真 3 个工位、10 个异常（缺件、反光误判、重复 MES 指令、网络断开、夹具偏差等）。建立 correlation-id 贯穿 skill trace、external ACK、operator action、outcome；比较 fixed workflow 与 state-aware recovery 的完成率、错误副作用、time-to-recovery 与人工接管成本。公开复现实验只使用合成数据。

## Sources

- [AGIBOT 中文官方 2026-10-28 文章（记载 10-23 发布）](https://www.agibot.com.cn/article/315/detail/254.html)
- [AGIBOT 英文官方发布 2026-10-26 与案例](https://www.agibot.com/news/newsroom/post-130)
- [Genie Studio official product page](https://genie.agibot.com/geniestudio)

关联事件：AGIBOT unveils Genie Studio 2.0: Flywheel, Agent and Monitor for embodied AI operations。

## 2026-11-30 追加复核：AutoEval 与生产运行指标的分母审计

**历史问题：** 厂商披露的单操作成功率、节拍与 24×7 验证，能否证明无需人工干预的连续商业作业？原始 [AGIBOT 英文公告（2026-10-26）](https://www.agibot.com/news/newsroom/post-130) 在 PIA pilot line 报告操作成功率超过 99.9%、每次操作不超过 13 秒并完成全天候验证，但未给出逐任务原始分母、剔除规则、人工接管日志或独立审计。维持厂商主张。

**独立研究方法参照（不是 AGIBOT 实测）：** Zhou et al., AutoEval，2025-03-31 预印本，2025-04-02 v2，2025 CoRL 正式论文。作者将真机策略评测任务排队、自动成功判定、场景复位与人工复核结合。在一个抽屉场景的 24 小时实验中，约 850 个 episode、3 次人工介入；报告的逾 99% 人工评测时间节约依赖响应及复位耗时假设。另发现电机过热导致评分漂移、复位失效导致误判成功；电机故障试验会重跑且不纳入其有效策略评测分母。此处理可用于策略能力评测，但不能直接用于衡量商业生产可用性。作者结论不是独立复现，也不支持跨场景或实际工厂推广。

### 可迁移架构：独立运行账本与评测环境验收

Demand ID + 环境/设备/策略版本 → 初态校验 → 执行（每次 attempt 独立编号）→ 独立结果 oracle → 记录重试/人工接管/基础设施失败 → reset 校验 → 任务结果与日历时间账本 → 版本化验收。

- 同时保留首次成功、最终完成、无人工完成、条件策略成功四个指标；设备故障不能从生产需求分母静默剔除。未执行任务、返工、重复动作、质量拒收和人工接管也必须有独立状态。
- 复位与结果判定须独立于被测策略：复位失败可能让下一次测试一开始就满足目标。随机抽查成功及失败视频并与人工真值比对，按场景、班次、设备及版本分层；对自动判定误差与样本相关性给出不确定性。
- 时间口径分开：每次操作 cycle time、含重试/接管的端到端需求延迟、计划运行时段可用率及单位合格品日历时间吞吐量。成本纳入停机、人工接管、返工、复位、硬件磨损及审核，不用单操作耗时直接估算 ROI。
- 质量门：不允许未知初态、违规动作、安全告警、无独立质量验收的结果被视为通过。审批门：真实机器人操作必须由现场负责人批准并使用合规硬件安全措施，评测系统不得覆盖安全联锁。
- 工具专属：Bridge-AutoEval 的 WidowX、学习式视觉 classifier 与 reset policy。可迁移：任务级与 attempt 级双账本、独立 oracle、环境复位检验、人工干预与故障完整归因。

### 实际执行的本地 SQLite 合成反例（2026-11-30）

100 条需求：70 首次成功、10 自动重试成功、10 人工辅助重试成功、5 任务失败、5 基础设施失败；共 120 次 attempts。实际运行 SQLite 内存库，汇总断言 (100,120,90,95,80,70,10) 通过。

| 口径 | 结果 |
| --- | --- |
| 剔除基础设施失败后的完成率 | 90/95 = 94.74% |
| 全需求最终完成率 | 90/100 = 90% |
| 无人工介入完成率 | 80/100 = 80% |
| 首次完成率 | 70/100 = 70% |
| 人工接管占比 | 10/100 = 10% |

复现逻辑：jobs(id, outcome, attempts, assisted, first_pass)，按上述五组分别插入 70/10/10/5/5 行；attempts 为 1/2/2/1/1，assisted 仅第三组为 1，first_pass 仅第一组为 1。SQL 聚合 count(\*)、sum(attempts)、sum(outcome='success')、sum(outcome!='infra_failure')、sum(outcome='success' and assisted=0)、sum(first_pass)、sum(assisted)。本次只证明口径选择可改变结论，不是机器人性能实验，不验证 AutoEval 或 AGIBOT 成功率。下一步用合成事件日志加入 reset 失败、超时、重复动作和日历停机，验证独立 oracle。

**来源与证据：** [AutoEval arXiv v2，§5.3–5.4 / §7](https://arxiv.org/html/2503.24278v2)；[CoRL 2025 正式论文](https://proceedings.mlr.press/v305/zhou25a.html)；[研究者项目页](https://auto-eval.github.io/)（原页面所列任务有效期至 2026-01-01，当前服务状态未核）；[AGIBOT 厂商公告](https://www.agibot.com/news/newsroom/post-130)。历史议题仍待独立现场数据。

Portable ID: `fieldnote:2026-11-agibot-genie-studio-ops-flywheel`；Related Concept IDs: `concept:agent-evaluation; concept:world-model`；Related Event ID: `event:2026-10-23-agibot-genie-studio-2-release`。
