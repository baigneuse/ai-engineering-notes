---
id: "event:2026-08-28-national-compute-dispatch-platform"
title: "National integrated computing monitoring platform reports 20+ dispatch entities and 1.45m FPLOPS under monitoring"
type: event
category: ["Infrastructure"]
status: "Confirmed"
event_date: 2026-08-28
last_reviewed: 2026-11-19
source_urls:
  - "https://www.nda.gov.cn/sjj/swdt/mtsy/0828/20260828204453751416091_pc.html"
  - "https://wap.miit.gov.cn/jgsj/xgj/yjtxyhlht/art/2026/art_9005d2a4f273477497b42ac760cf9e54.html"
  - "https://www.nda.gov.cn/sjj/swdt/xwfb/0912/20260912153754624614528_pc.html"
related_ids:
  - "concept:ai-finops"
  - "fieldnote:2026-11-national-compute-dispatch-observability"
evidence_strength: "B — Strong but incomplete"
evidence_type: "Verified fact"
source_type: "Media"
---

# National integrated computing monitoring platform reports 20+ dispatch entities and 1.45m FPLOPS under monitoring

> 事件日期：2026-08-28。保留原始来源与证据分级；未经独立复现的效果主张不得视为客观验证。

## Portable evidence record

- Portable ID: `event:2026-08-28-national-compute-dispatch-platform`
- Event date: 2026-08-28（央视报道，国家数据局官网转载）；revalidated 2026-11-19。
- Related Concept IDs: `concept:ai-finops`。
- Related Field Note ID: `fieldnote:2026-11-national-compute-dispatch-observability`。

## What the dated report establishes

2026-08-28 国家数据局转载央视新闻：20 余家算力调度主体已正式入驻全国一体化算力网监测调度试验验证平台；报道时约 145 万 PFLOPS (FP16) 智能算力进入监测范围。另有 8 个国家枢纽和 3 个算电协同区域作为继续推进的布局基础。

**口径边界：**“纳入监测”的 FPLOPS 是被报告的潜在/登记能力，不等于运行作业量、有效 GPU 小时、跨域实际调度量、利用率、服务可用性或成功商业结算；“入驻主体”不等于生产并发或客户采购。

## Regulatory / architectural context

工信部 2026-01-27 成文、2026-02-06 发布的互联互通节点建设通知提出国家节点与 M 个区域、N 个行业节点的标识、资源汇聚、选择、监测及安全能力；2026-09-12 政策部署强调算电协同、算网融合、供需匹配。注意三个发布时间不同，不能把制度规划归因于 8-28 当日发布。

## Why it matters

从原始算力资产登记到资源选择和账单结算，必须打通资源身份、异构算力标准化口径、性能 SLA、调度审计、权限、成本与业务成功率。有关细节见 Field Note。

## Sources

- [国家数据局转载央视报道（2026-08-28）](https://www.nda.gov.cn/sjj/swdt/mtsy/0828/20260828204453751416091_pc.html)
- [工信部国家算力互联互通节点通知（发布 2026-02-06）](https://wap.miit.gov.cn/jgsj/xgj/yjtxyhlht/art/2026/art_9005d2a4f273477497b42ac760cf9e54.html)
- [国务院常务会部署报道（2026-09-12）](https://www.nda.gov.cn/sjj/swdt/xwfb/0912/20260912153754624614528_pc.html)
