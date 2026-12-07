---
id: "event:2026-11-09-meta-muse-ember"
title: "Meta Muse Ember: cheap model for repetitive agent subtasks"
type: event
category: ["Models & Reasoning","Agent / Harness / Runtime","Infrastructure"]
status: "Confirmed"
event_date: 2026-11-09
last_reviewed: 2026-11-16
source_urls:
  - "https://research.meta.ai/blog/muse-ember"
related_ids:
  - "concept:agent-runtime"
  - "concept:ai-finops"
  - "concept:agent-evaluation"
evidence_strength: "B — Strong but incomplete"
evidence_type: "Source claim"
source_type: "Official"
---

# Meta Muse Ember: cheap model for repetitive agent subtasks

> 事件日期：2026-11-09。保留原始来源与证据分级；未经独立复现的效果主张不得视为客观验证。

## Dated finding

2026-11-09 — Meta introduced Muse Ember for repetitive low-cost agent execution, including tool-call selection, routing, extraction, coding subtasks and document parsing. Announced Meta Model API pricing \$0.10 per million input tokens and \$0.50 per million output tokens; verify current price before deployment.

## Why this matters

The operating metric is **cost per verified successful task** — not token price, raw benchmark score or model brand. Strong planning models may be better used to set constraints and review, while cheap models process high-volume low-risk tasks.

## Evidence and uncertainty

The public announcement documents release and vendor-submitted benchmarks including Artificial Analysis-derived measurements; comparison tasks, effort settings and pricing assumptions matter. Uncontrolled benchmark comparison is not proof of lower total production cost once retries, test failures and human repair are counted.

## Reusable experiment

Create 30–50 real extraction/routing/tool-use tasks from a personal project, hold out labels and golden outputs. Compare Ember with existing model under same harness, context window and retries. Record correctness, cost of rejected/repeated work, latency, rate limits and failures. Use a high-stakes review model only on exceptions.

## Novelty / user decision

- New product at an aggressive price point, not a new concept of model routing.
- Try now only if the API can fit existing projects and data policy; otherwise Learn now, benchmark later.
- Career: model routing and measurable AI unit economics.
- Related Concept IDs: `concept:agent-runtime`, `concept:ai-finops`, `concept:agent-evaluation`.

Source: [Meta AI Research, 2026-11-09](https://research.meta.ai/blog/muse-ember). Last checked 2026-11-16.
