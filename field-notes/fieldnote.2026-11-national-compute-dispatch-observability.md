---
id: "fieldnote:2026-11-national-compute-dispatch-observability"
title: "Field Note — 全国一体化算力网：监测、调度、结算与算电协同的验证边界"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-30
source_urls:
  - "https://www.nda.gov.cn/sjj/swdt/mtsy/0828/20260828204453751416091_pc.html"
  - "https://wap.miit.gov.cn/jgsj/xgj/yjtxyhlht/art/2026/art_9005d2a4f273477497b42ac760cf9e54.html"
  - "https://www.nda.gov.cn/sjj/swdt/xwfb/0912/20260912153754624614528_pc.html"
  - "https://www.ndrc.gov.cn/wsdwhfz/202510/t20251020_1401085_ext.html"
  - "https://www.nda.gov.cn/sjj/swdt/xwfb/1225/20261225215628469257796_mobile.html"
  - "https://www.nda.gov.cn/sjj/swdt/mtsy/1229/20261229211208326345812_pc.html"
  - "https://www.miit.gov.cn/zwgk/zcwj/wjfb/tz/art/2026/art_1e5f954ec70a44499acf63655c34b35e.html"
related_ids:
  - "concept:ai-finops"
  - "event:2026-08-28-national-compute-dispatch-platform"
evidence_status: "source-reviewed; synthetic microexperiment rerun 2026-12-31 (8/8); production validation not performed; historical argument partial"
---

# 算力已经在地图上了，为什么一个任务仍可能无处可跑？

阅读版 · 2026-12-30。原始研究：2026-11-19。这篇文章重读监测、调度和结算的差异；新增算例和工程推论由本轮 AI 提出，不代表已恢复历史论证。原研究的公开技术档案附后。

## 从一张看起来很充足的供给地图开始

设想一个小型研究团队有一项需要 40 GB 显存的推理任务。它在算力平台上找到三个供给方，发现算力总量很大、最低报价也很低。团队真正要解决的却不是「哪里有 GPU」，而是「这份输入能否在允许的区域、预算和期限内变成一份通过验收的输出」。如果先按算力总量或报价排序，再检查剩余条件，很容易把根本无法运行的资源当成最优方案。

这个区别正是旧笔记关注的全国一体化算力网的研究价值。国家数据局 2026-08-28 转载央视报道，超过 20 家调度主体进入试验验证平台、145 万 PFLOPS（FP16）纳入监测。PFLOPS 是每秒浮点运算次数的规模指标，FP16 指 16 位浮点精度。它可帮助描述设备的理论运算供给，却没有告诉我们有多少显存空闲、哪些卡在同一高速互联域、任务能否迁移、谁拥有操作权限。报道说明的是监测范围及主体入驻，不是已成交或已完成的任务量。来源：[2026-08-28 报道](https://www.nda.gov.cn/sjj/swdt/mtsy/0828/20260828204453751416091_pc.html)。

工信部 2026-01-27 成文、02-06 公布的节点建设通知则提供了另一层证据：国家节点已建成发布，区域和行业节点按统一身份、接口与交易规则推进。这意味着资源发现、资源标识、选择与跨主体撮合有制度和接口建设路径；并不意味着所有区域节点都已互通，或某一平台已经拥有对供应商 GPU 的执行控制权。[工信厅信管函〔2026〕35号](https://www.miit.gov.cn/zwgk/zcwj/wjfb/tz/art/2026/art_1e5f954ec70a44499acf63655c34b35e.html)。

## 最便宜的卡，可能连候选名单都进不了

把问题缩小到三个合成供应商，币种统一为虚拟成本单位。任务需要 40 GB 单卡显存，数据仅获准在指定区域使用。要求资源上报距当前不超过 30 秒。这里用简化单卡条件说明机制；真正的多卡任务还需考察并行方式、拓扑、通信性能与软件兼容性。

| 供给方 | 报价/小时 | 显存 | 上报延迟 | 区域许可 | 有效执行成本假设 |
| --- | --- | --- | --- | --- | --- |
| A | 2 | 24 GB | 2 秒 | 允许 | 22 |
| B | 4 | 48 GB | 2 秒 | 允许 | 8 |
| C | 1 | 80 GB | 90 秒 | 禁止 | 不可选 |

A 的显存不足，C 虽报价最低且显存较大，但状态过期、区域权限不满足。只有 B 可进入本轮候选。这里不应给 C 一个较差的综合分数再与 B 比较，因为权限限制不是能够由低价抵消的偏好，而是硬约束。

进一步质疑：假如任务改成 16 GB，A 也能运行，B 是否还值得选？在合成假设下，A 需要 4 小时，数据移动成本为 6，另有一次等量重跑成本 8，总成本为 2×4+6+8=22；B 只需 2 小时、数据已经在本地，不重跑，总成本为 4×2=8。B 单价是 A 的两倍，完成任务成本却更低。若 A 不发生重跑，总成本也仍是 14；不过当移动成本和耗时改变，结论可能反转。这里的数字不是实际云报价，重跑是已设定场景，不是概率预测。

因此，资源标签和报价必须进入同一个需求合同：先筛不可违反的条件，再对可行项比较估算的完成成本、期限和质量。所谓完成成本的分母应是经过验收的作业或输出，不是已经购买的 GPU 小时。没有可行项时返回不可调度，比编造最低价更可靠。

## 调度不是一张排行榜

可用资源目录是监测平面：身份、规格、更新时间、健康状态、归属及报价。执行平面另需获取实际预留、明确有效期限，在目标资源启动作业，失败时进行有界重试。资源可能在查询和预留之间被其他任务占用；仅凭一条新鲜上报无法排除竞争。需要供应商确认预留、租约或等价的原子分配机制，而非假定查询结果就是承诺。结算平面再通过稳定的作业及尝试身份核对实际计费和交付结果，明确区分合法重跑的费用与重复账单。

这三个层次还需要独立审批：数据访问许可、支出上限、跨区域传输与电力调节属于不同权责。预测便宜并不能授权执行。2026-09-12 国务院常务会部署中同时强调算网融合、算电协同及供需匹配，说明优化对象并不限于 GPU 本身；本轮推论是，电价窗口与任务时限、搬迁费用应共同建模，不能把能源价格直接当成全成本。[9月12日部署](https://www.nda.gov.cn/sjj/swdt/xwfb/0912/20260912153754624614528_pc.html)。

最新核源：2026-12-25 全国数据工作会议正式报道继续将一体化算力网建设列为 2027 年工作任务；12-29 国家数据局转载的中国发展改革报解读进一步提到词元计量计费与质量评测标准建设。这说明目标仍在向数据和服务质量延伸，而不是证明已有逐任务跨平台结算或统一 Token 价值。两条材料均保留政策/报道证据等级。[会议正式报道](https://www.nda.gov.cn/sjj/swdt/xwfb/1225/20261225215628469257796_mobile.html)；[12月29日解读](https://www.nda.gov.cn/sjj/swdt/mtsy/1229/20261229211208326345812_pc.html)。

## 换一个场景试试这条判据

一家印刷厂需要赶制 500 份合格手册。目录上有三台印刷机，理论速度最高的一台却没有所需纸张，另一台位于无法在截止前送达的地点。先比较机器每分钟的页数就会重现相同错误：机器速度是供给能力，不是可交付的合格手册数。反过来，若纸张、运输、机器规格都相同，而且只需确定单一印刷成本，按速度和单价排序可能已经够用。可迁移之处是将硬约束、执行承诺、验收和结算分开，不是把所有市场都强行套进算力调度。

下一研究问题：当同一资源被多个平台同时登记时，如何证明其可用量不被重复承诺？需要验证供应商侧预留凭证、版本及到期、执行结果与实际账单的关系；目前未取得逐作业公开证据。

## 本轮新增验证档案

原假设（11-19 旧笔记）：监测规模与实际可调度、结算规模不同。新增质疑（本轮 AI）：可行候选内最低报价是否仍等于最低作业成本？合成反例显示不成立。历史论证材料不完整（anchor_missing）；旧公开档案可确认研究主题与日期，不能认作完整历史论证迁移。

实际执行本地 Python 标准库 Decimal 8/8 断言：最低报价选 C；40 GB 条件仅 B 可行；A/B 成本 22/8；16 GB 时 B 仍为可行项最低成本；单独验证过期、区域禁止、显存不足与预算不足（无可行项）。复现如下，未运行真实调度平台、供应商预留竞争、真实计费或原定 12-job 全套模拟。

```py
from decimal import Decimal as D
p=[dict(name='A',rate=D(2),hours=D(4),move=D(6),retry=D(8),vram=24,age=2,region='allowed'),
   dict(name='B',rate=D(4),hours=D(2),move=D(0),retry=D(0),vram=48,age=2,region='allowed'),
   dict(name='C',rate=D(1),hours=D(1),move=D(0),retry=D(0),vram=80,age=90,region='blocked')]
def cost(x): return x['rate']*x['hours']+x['move']+x['retry']
def eligible(x,ram=40): return x['vram']>=ram and x['age']<=30 and x['region']=='allowed'
assert min(p,key=lambda x:x['rate'])['name']=='C'
assert [x['name'] for x in p if eligible(x)]==['B']
assert cost(p[0])==22 and cost(p[1])==8
assert min([x for x in p if eligible(x,16)],key=cost)['name']=='B'
assert not eligible(dict(p[1],age=31))
assert not eligible(dict(p[1],region='blocked'))
assert not eligible(dict(p[1],vram=39))
assert not [x for x in p if eligible(x) and cost(x)<=7]
```


阅读门静态自检：具体需求、供给指标局限、执行及成本机制、反例、跨场景判据均可独立阅读。研究门：公开原始政策和报道可回查，实际合成实验可复现，历史论证仍不完整；未做真实跨模型或独立读者验收。原关联 ID、来源、证据边界保持不变。


### 公开同步复核（2026-12-31）

原工信部移动页直开未成功，改以[同一文号正式发布页](https://www.miit.gov.cn/zwgk/zcwj/wjfb/tz/art/2026/art_1e5f954ec70a44499acf63655c34b35e.html)复核，旧 URL 在历史来源保留。8/8 Python 断言于公开同步时独立复跑通过，仅验证合成模型。真实资源预留、跨平台交易和账单仍未验证。政策报道不是调度运行验收。

---

## 历史公开研究档案（保留原技术论证，删节非技术个人用途）

> 已整理成可公开的技术研究笔记。厂商主张、试验方案和已完成的合成实验分开标注。

## Portable contract

- Portable ID: `fieldnote:2026-11-national-compute-dispatch-observability`
- Related Concept IDs: `concept:ai-finops`
- Related Event ID: `event:2026-08-28-national-compute-dispatch-platform`
- Source dates: 2026-02-06 工信部节点通知公开；2026-08-28 国家数据局转载央视监测平台报道；2026-09-12 政策部署。复核：2026-11-19。

## Problem / 看得到算力，并不等于调得动、算得清

跨区域异构 GPU/CPU/超算资源的供需撮合，至少跨越资源发现、真实性校验、规格与性能归一、网络及电力约束、任务队列、执行调度、故障处理、计量结算。登记的理论 PFLOPS 只是最早一层供给数据；不应按总理论算力估算实际可租 GPU 小时或节省的成本。

2026-08-28 国家数据局转载央视报道 20+ 调度主体入驻试验验证平台，145 万 PFLOPS(FP16) 纳入监测；这些不包含可核验的成功调度订单量、可用性或实际成交金额。工信部 2026-02-06 节点通知要求国家 1 节点、M 区域、N 行业节点统一标识、标准和规则。

## Architecture / Portable pattern

```txt
Providers (regions / DCs / heterogeneous hardware)
  → resource identity & license / ownership
  → telemetry ingestion (capacity, occupancy, health, PUE, power)
  → normalization / capability labels / stale-data TTL
  → demand contract (model size, VRAM, latency, region, data boundary, budget)
  → broker (candidate list, estimated effective price + SLA)
  → execution scheduler (network, power, data-locality, affinity constraints)
  → job status / evidence / retries / outage
  → usage metering + invoice / settlement reconciliation
  → anomaly & cost-per-accepted-output feedback
```

把 Monitoring Plane、Dispatch Control Plane、Settlement Plane 分开：国家/企业监测看见指标不等于能实际写入跨供应商的执行策略；调度成功也不证明合同定价、账单、数据权限达标。

## Why / 与常规云调度不同

- 本地 Kubernetes 调度资源属于单一集群相对统一的控制域；跨机构算力市场牵涉不同供应商的认证、可用区网络、价格、结算、合规与异构 GPU 性能。
- 统一 FP16 峰值可用于容量粗分类，不适合作为跨架构模型推理/训练的可用吞吐量。需要在代表性 workload 中用 samples/s、tokens/s、job completion 和质量指标衡量。
- 电价低的区域未必总成本低：数据传输、网络延迟、模型迁移、故障重试、能源供给窗口和碳成本都可能改变最优调度策略。
- 监测平台与电力/网络调度应有不同授权：国家级宏观指导、区域市场运营和企业作业 scheduler 不能假设为同一个实时控制实体。

## Quality / cost / approval gates

1. **Resource gate：**验证 provider、区域、设备/驱动、GPU 显存、使用权、计价币种/税、更新时间戳；stale telemetry 拒绝参与自动选址。
2. **Data/legal gate：**确定训练/推理数据可否跨域，明确租户隔离与出境/行业义务；无法证明权限时留在批准区域。
3. **Performance gate：**对关键模型、输入长度和 batch 建立标准基准；记录 tail latency、success rate、effective throughput 和性能方差。
4. **Availability gate：**要求任务重试幂等、网络断连时的 checkpoint、存储/权重访问、区域灾备、错误任务对账。
5. **Economic gate：**比较有效作业成本 = GPU 账单 + 数据移动 + 失败/重跑 + 存储 + 工程运维 + 审批；按 accepted model output 归一，而不是单价/PFLOPS。
6. **Approval gate：**支出阈值与跨域数据迁移、人审与审计可单独设置。能源/供电调整属于独立运营领域，不能由语言模型越权控制。

## Failure modes / what evidence is missing

- PFLOPS 精度、计算类型、重复注册、实际可租比例口径不同；纳管规模和调度成功不是一回事。
- 数据上报延迟/虚报空闲资源导致无效匹配，价格突变造成超支；跨域快照不一致、调度过程双重扣费；网络与供电波动影响 SLA。
- 政策提出 2026 年工作、标准化和平台验证；并不代表全部跨区域节点、实时控制或自动结算已稳定商业运行。
- 未找到公开可核的逐作业 trace、连续可用率、跨平台实际账单复核和独立节费报告。将这些保留为后续实证问题。

## Tiny experiment（未执行）

用 3 个模拟算力提供方、12 个 synthetic job、不同 GPU 显存、价格、网络时延、电价窗口及任务截止时间，测试“最低报价”与“约束调度+预算 hard gate”对比。导出 `provider_manifest.json`、`job_trace.jsonl`、`usage_ledger.csv`、`billing_reconciliation.csv`、`policy_denials.json`，测试 stale telemetry、重复收费、故障重跑、地区限制的确定性 rule-based oracle；不接真实集群、不调用付费资源。


## Sources

- [国家数据局转载央视报道，2026-08-28](https://www.nda.gov.cn/sjj/swdt/mtsy/0828/20260828204453751416091_pc.html)
- [工信部节点建设通知，2026-02-06](https://wap.miit.gov.cn/jgsj/xgj/yjtxyhlht/art/2026/art_9005d2a4f273477497b42ac760cf9e54.html)
- [国务院常务会部署报道，2026-09-12](https://www.nda.gov.cn/sjj/swdt/xwfb/0912/20260912153754624614528_pc.html)
- [国家发改委/国家信息中心架构观点，2025-10-20](https://www.ndrc.gov.cn/wsdwhfz/202510/t20251020_1401085_ext.html)

关联事件：National integrated computing monitoring platform reports 20+ dispatch entities and 1.45m FPLOPS under monitoring。
