---
id: "concept:ai-finops"
title: "AI FinOps"
type: concept
category: "Infrastructure"
status: "Active"
last_reviewed: 2026-11-29
source_urls:
  - "https://aliyun.github.io/ai-agent-handbook/en/"
  - "https://docs.litellm.ai/docs/proxy/docker_quick_start"
  - "https://docs.snowflake.com/en/developer-guide/cortex-ai-cookbook/ai-usage-cost-attribution"
  - "https://docs.litellm.ai/docs/proxy/users"
  - "https://docs.litellm.ai/docs/proxy/security_owasp_llm_top10"
related_ids:
  - "event:2026-09-22-alibaba-ai-agent-handbook"
  - "event:2026-07-27-kimi-k3-open-weights-infra"
  - "event:2026-08-28-national-compute-dispatch-platform"
  - "fieldnote:2026-11-kimi-k3-moe-infra-engineering"
  - "fieldnote:2026-11-ai-finops-budget-enforcement"
  - "fieldnote:2026-11-national-compute-dispatch-observability"
evidence_status: "curated source-based research; check individual claims"
---

# AI FinOps

> AI 工程知识库公开选编：研究资料与产品主张不代表独立复现。

## L0｜一句话

AI FinOps 就是回答：**AI 到底花了多少钱，钱花在哪一步，这笔成本有没有换来业务价值。**

## L1｜说人话

传统 SaaS 常按账号、席位或固定订阅计费。Agent 的成本却会随着模型、Token、工具调用、运行时长、GPU、搜索和外部 API 使用不断变化。

如果只看月度总账，很难知道哪一个 Agent、哪条 workflow 或哪类任务最贵。

## L2｜成本对象

常见成本维度：

- input / output token；
- model routing；
- embedding / retrieval；
- tool / connector API；
- sandbox compute；
- GPU / NPU；
- storage / trace；
- human review；
- failed / retried runs。

## L3｜更重要的指标

比“每百万 Token 多少钱”更有业务意义的是：

- cost per successful task；
- cost per approved outcome；
- cost per automated hour saved；
- marginal quality gain per extra reasoning cost；
- failed-task waste rate；
- human escalation cost。

## L4｜与 Observability 的关系

没有 Trace，就无法把成本归因到具体任务与步骤；没有 Eval，就无法知道高成本是否换来了更高质量。

所以 AI FinOps 往往依赖：

`Trace + Eval + Cost Metering + Business Outcome`

## L5｜企业价值

Agent 规模化以后，成本治理会从“模型 API 账单”升级成类似云 FinOps 的持续运营问题，尤其适合经营分析、数据平台和 AI 企划角色参与。

## 参考资料

[Alibaba Cloud AI Agent Handbook](https://aliyun.github.io/ai-agent-handbook/en/)

## 成本与性能口径校验（2026-11-12）

以 Kimi K3 open weights and training infrastructure released (MoonEP, FlashKDA, AgentEnv)和 Field Note — Kimi K3：MoE 通信负载、Kernel 与 AgentEnv 基础设施的工程取舍 为例：**通信延迟、attention prefill、训练迭代、API token 价格、task success cost** 是不同分母。评估供应商所谓“2×效率”前，先记录 hardware/workload/baseline、工程人时与质量变化。不要把某个 kernel 的峰值改善直接换算成业务 ROI。

Related Field Note ID: `fieldnote:2026-11-kimi-k3-moe-infra-engineering`.

## 实战追加（2026-11-13）

Field Note — AI FinOps：Token 计价、真实账单对账与 Budget Hard-stop 验证——从估算 Token 费用推进到 DB-backed budget enforcement、provider 账单 reconciliation、soft budget 与 hard quota 的边界。关键反例：LiteLLM 无 DB 的 Gateway 即使配置 max_budget 也不会阻断；Snowflake 的预算阈值动作不是即时拦截，且 SQL warehouse credits 不可与 Agent token credits 双计。

Related Field Note ID: `fieldnote:2026-11-ai-finops-budget-enforcement`.

Sources: [LiteLLM Gateway Quickstart](https://docs.litellm.ai/docs/proxy/docker_quick_start); [Snowflake cost attribution Cookbook](https://docs.snowflake.com/en/developer-guide/cortex-ai-cookbook/ai-usage-cost-attribution).

## 2026-11-19 跨区域算力调度的成本与监测口径

National integrated computing monitoring platform reports 20+ dispatch entities and 1.45m FPLOPS under monitoring与 Field Note — 全国一体化算力网：监测、调度、结算与算电协同的验证边界明确区分算力登记规模/监测覆盖、实际可用吞吐量、调度成功、计量结算、跨域数据权限和 fully loaded job cost。145 万 PFLOPS(FP16) 纳入监测不等于实际作业或节费实绩。提出小型合成环境对比 lowest-price 与 SLA/数据边界/预算门调度，尚未实测。

Related Event ID: `event:2026-08-28-national-compute-dispatch-platform`. Related Field Note ID: `fieldnote:2026-11-national-compute-dispatch-observability`.

## 2026-11-29 并发预算预留与未知费用

Field Note — AI FinOps：Token 计价、真实账单对账与 Budget Hard-stop 验证 新增并发准入反例：100 单位预算、两笔 70 的请求，分别读已结算余额会同时通过并产生 140；SQLite 原子预留只批准一笔。未知结果必须保留预留，实际结算后再释放差额。四项本地合成断言通过，不代表商业网关或供应商账单验证。硬预算需同时保证费用上界、原子预留、未知结果对账、旁路与故障拒绝；价格不可知、batch、特殊路由与权限豁免不能默认为已覆盖。[LiteLLM budget docs](https://docs.litellm.ai/docs/proxy/users) 与 [OWASP mapping](https://docs.litellm.ai/docs/proxy/security_owasp_llm_top10) 对部分路径的覆盖表述需按具体版本验证。Related Field Note ID: `fieldnote:2026-11-ai-finops-budget-enforcement`。
