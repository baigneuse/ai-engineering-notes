---
id: "event:2026-10-16-epoch-cyber-eci-open-closed-gap"
title: "Epoch AI publishes Cyber ECI estimate for open-weight vs closed cyber capability"
type: event
category: ["Safety / Governance","Eval / Observability"]
status: "Confirmed"
event_date: 2026-10-16
last_reviewed: 2026-11-20
source_urls:
  - "https://epoch.ai/data-insights/open-closed-cyber-eci-gap"
  - "https://epoch.ai/data/eci-documentation/methodology"
  - "https://epoch.ai/publications/eci-bayesian-methodology"
related_ids:
  - "concept:agent-evaluation"
  - "concept:agent-governance"
evidence_strength: "B — Strong but incomplete"
evidence_type: "Source claim"
source_type: "Independent research"
---

# Epoch AI publishes Cyber ECI estimate for open-weight vs closed cyber capability

> 事件日期：2026-10-16。保留原始来源与证据分级；未经独立复现的效果主张不得视为客观验证。

> 
This is a published research analysis, not a direct measure of real-world attack outcomes. Time lag is benchmark-relative and uncertain.


## Publication and dataset

Epoch AI published this Data Insight on 2026-10-16 (Jaeho Lee and Alexander Barry), using Cyber ECI, an index assembled from multiple cybersecurity capability benchmarks. The displayed data cutoff is 2026-10-08. Its central-estimate conclusion was that the best tested open-weight model (GLM-5.3) was at a cyber-benchmark level reached by closed-weight frontier models about six to seven months earlier. The 2026-10-08 data and model list, not the date of today's reading, define the comparison.

## Methodology & limits

- Cyber ECI combines heterogeneous public/private-source benchmark results. The reported 6–7 month lag is derived from **release-date bracketing** of the highest open-weight model against closed models with similar estimated scores, not a forecast of future availability.
- GLM-5.3's estimate was based on three CAISI benchmark results. The study includes models with few benchmark observations, wide or overlapping 90% intervals, and inferred identities for some anonymously assessed models.
- The index was re-fitted, making past and current releases not directly comparable without the same methodology. It also includes restricted-license open weights and unreleased closed models.
- A benchmark score does not establish real-world intrusion success, safety behavior, access-control bypass rates or direct business risk.

## Reusable evaluation workflow

1. Freeze **model version, release date, accessibility/weight license, benchmark data cutoff, evaluation harness, and compute/tool budget**.
2. Group tasks by threat category and provenance, separating offensive knowledge, environment access, exploit completion, safety refusal and defenders' response.
3. Report per-task completion plus uncertainty, not only one composite score. Include sample counts and independent replication wherever available.
4. Compare open vs closed with both capability and access/licensing constraints. Keep separate a model's competence in safe sandbox tasks from its effectiveness against real systems.
5. Refresh after methodological refits; if a dataset changes, never compute a trend by subtracting incompatible headline scores.

## Gate / failure analysis

- Quality gates: known task split, reproducible sandbox, leak checks, environment failures split from model failures, allowed-task consent and non-production targets.
- Approval gates: authorized cyber lab only; no unauthorized live probing or real-system exploitation.
- Cost gates: matched timeout, tokens, tool access and retries; log successful runs, timeouts and infrastructure failures.
- Failure modes: small-N overconfidence, imputed model identity, unequal harness, model contamination, selection bias, broad extrapolation to incident rates.

## Portable relation IDs

Related Concept IDs: `concept:agent-evaluation; concept:agent-governance`

## Primary sources

- [Epoch AI published Data Insight](https://epoch.ai/data-insights/open-closed-cyber-eci-gap)
- [Epoch AI ECI methodology](https://epoch.ai/data/eci-documentation/methodology)
- **Methodology freshness:** Epoch AI published an [updated Bayesian ECI methodology on 2026-11-04](https://epoch.ai/publications/eci-bayesian-methodology). Treat the 2026-10-16 Cyber ECI analysis as a dated snapshot rather than recomputing a current gap by subtracting values under a later refit.
- Reviewed 2026-11-20. Practical value: **Learn now** for evaluating composite capability scores; **Career relevance** for responsible AI eval and governance; **Skip** headline month-lag as a procurement or safety gate.
