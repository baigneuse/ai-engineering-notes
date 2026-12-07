---
id: "fieldnote:2026-11-national-compute-dispatch-observability"
title: "Field Note — 全国一体化算力网：监测、调度、结算与算电协同的验证边界"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-11-19
source_urls:
  - "https://www.nda.gov.cn/sjj/swdt/mtsy/0828/20260828204453751416091_pc.html"
  - "https://wap.miit.gov.cn/jgsj/xgj/yjtxyhlht/art/2026/art_9005d2a4f273477497b42ac760cf9e54.html"
  - "https://www.nda.gov.cn/sjj/swdt/xwfb/0912/20260912153754624614528_pc.html"
  - "https://www.ndrc.gov.cn/wsdwhfz/202510/t20251020_1401085_ext.html"
related_ids:
  - "concept:ai-finops"
  - "event:2026-08-28-national-compute-dispatch-platform"
evidence_status: "research synthesis; experiments clearly scoped in article"
---

# Field Note — 全国一体化算力网：监测、调度、结算与算电协同的验证边界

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

## Personal value

- **Learn now：**云 FinOps、资源目录与统一计量口径、data locality、SLA / reconciliation。
- **Try now：**模拟算力调度和成本/权限门；小型数据模型即可。
- **Portfolio asset：**Cloud / AI Resource Decision & Cost Control prototype，对 AI×BI×事业企画有迁移价值。
- **Career relevance：**Medium—战略/基础设施事业企画岗位有价值；不是眼下必须转做分布式 GPU 工程师。
- **Skip：**自建跨区域 K8s 集群、购买训练卡、宣传自己完成国家级平台工程。

## Sources

- [国家数据局转载央视报道，2026-08-28](https://www.nda.gov.cn/sjj/swdt/mtsy/0828/20260828204453751416091_pc.html)
- [工信部节点建设通知，2026-02-06](https://wap.miit.gov.cn/jgsj/xgj/yjtxyhlht/art/2026/art_9005d2a4f273477497b42ac760cf9e54.html)
- [国务院常务会部署报道，2026-09-12](https://www.nda.gov.cn/sjj/swdt/xwfb/0912/20260912153754624614528_pc.html)
- [国家发改委/国家信息中心架构观点，2025-10-20](https://www.ndrc.gov.cn/wsdwhfz/202510/t20251020_1401085_ext.html)

关联事件：National integrated computing monitoring platform reports 20+ dispatch entities and 1.45m FPLOPS under monitoring。
