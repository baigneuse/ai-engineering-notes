---
id: "event:2026-11-10-flashstates-hybrid-prefix-cache"
title: "FlashStates proposes arbitrary checkpoints for hybrid agentic LLM serving"
type: event
category: ["Infrastructure","Agent / Harness / Runtime"]
status: "Confirmed"
event_date: 2026-11-10
last_reviewed: 2026-11-16
source_urls:
  - "https://www.alphaxiv.org/abs/2611.flashstate"
  - "https://github.com/FutureMLS-Lab/FlashStates"
related_ids:
  - "concept:agent-runtime"
  - "concept:ai-finops"
  - "concept:agent-evaluation"
evidence_strength: "B — Strong but incomplete"
evidence_type: "Source claim"
source_type: "Paper"
---

# FlashStates proposes arbitrary checkpoints for hybrid agentic LLM serving

> 事件日期：2026-11-10。保留原始来源与证据分级；未经独立复现的效果主张不得视为客观验证。

## Dated research finding

2026-11-10 — FlashStates, from Together AI / UIUC / UT Austin researchers, published a hybrid-model serving design with code and benchmark artifacts.

## Technical novelty

Conventional KV attention caching does not fully capture recurrent/linear-attention state. Resuming a hybrid model at a turn boundary requires (a) matching attention KV and (b) recurrent checkpoint at the resume position. Fixed cache-block checkpoints cause redundant prefix recomputation. FlashStates proposes Arbitrary State Checkpointing (ASC): decouple checkpoint positions from KV block boundaries, then admit/evict checkpoints by saved prefill cost per unit memory.

## Evidence and boundaries

Authors report throughput versus vLLM on B200 at 3.14× (GLM-5.3 Flash), 2.27× (Nemotron 3 Super), and 1.54× (Qwen3.8 Flash Next) for tested agent workloads; p90 time to first token reportedly lower. Code, Docker/configs, replay workloads, and scripts are publicly available. These are **paper-author measurements**, not independently replicated universal gains. Benefit varies heavily with prefix similarity, cache budgets, model architecture and workload.

## Practical assessment

- Learn now: checkpoint placement as a cost-aware optimization rather than generic “cache more”.
- Try now: inspect cache admission/eviction code and benchmark trace inputs; no need to procure expensive GPUs simply for a portfolio toy.
- Portfolio: evaluate redundant prefill tokens, checkpoint hit rate, p50/p90 TTFT, GPU memory and cost per successful task on a smaller reproducible workload.
- Career: inference and AI FinOps engineering knowledge; concept transferable to retrieval/caching strategies in agent systems.

## Sources

- [Paper and abstract](https://www.alphaxiv.org/abs/2611.flashstate)
- [Public code and benchmark artifacts](https://github.com/FutureMLS-Lab/FlashStates)
- Related Concept IDs: `concept:agent-runtime`, `concept:ai-finops`, `concept:agent-evaluation`.
- Last checked 2026-11-16; results remain source claims pending independent replication.
