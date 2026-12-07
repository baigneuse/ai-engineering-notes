---
id: "fieldnote:2026-11-simon-beep-locator-agent-loop"
title: "Field Note — Simon Willison Beep Locator: sensing agent with real-world validation"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-11-16
source_urls:
  - "https://simonwillison.net/2026/Nov/9/mysterious-beeps/"
  - "https://github.com/simonw/beep-locator"
related_ids:
  - "concept:agent-harness"
  - "concept:agent-evaluation"
  - "concept:agent-observability-trace"
evidence_status: "source-based research; tests have individually stated boundaries"
---

# Field Note — Simon Willison Beep Locator: sensing agent with real-world validation

> 公开工程研究笔记。不能将单一来源的实验/案例归因推广为独立生产结论。

## Provenance

Independent builder Simon Willison's 2026-11-09 [firsthand project report](https://simonwillison.net/2026/Nov/9/mysterious-beeps/) and [GitHub source](https://github.com/simonw/beep-locator). The author says he located an intermittent chirp to within roughly 40 cm and found an old carbon-monoxide detector; that is an independent first-person demonstration, **not** a controlled localization benchmark.

## Problem and method (reproducible beyond audio)

He had sporadic environmental beeps and did not want to search many boxes. With Claude Code, designed a Python/WebSocket coordinator and multiple laptops/phones/tablets as browser microphone/speaker sensors. System calibrates rough device positions with chirps/claps, observes sound events, keeps timed audio, compares arrival times and loudness, identifies recurring target frequency, and estimates source. The key agent workflow was not one prompt: a written `problem.md` → relevant published acoustic-localization method (BeepBeep paper) → minimal working prototype → simulation and controlled claps → real device feedback → revise detection and positioning → audio replay + human labels → move sensors to tighten estimate → physical check.

## Strong engineering pattern

```txt
Problem specification
  → scientific / technical reference
  → isolated sensor interface
  → simulated signal & regression test
  → real-world observation
  → uncertainty estimate
  → human event-label gate
  → action in physical world
  → verified outcome and retained artifacts
```

The novelty is **agent-produced software closing a real sensor feedback loop** and retaining falsifiable evidence, not the fundamental TDOA/acoustic triangulation algorithm from older literature.

## Repo traction and code-value judgment

As of 2026-11-16: 50 GitHub stars, 1 fork, 11 commits; includes `problem.md`, `tests/`, project package and logs. Star velocity, broad adoption, and multi-maintainer stability unproven. Study the code for compact end-to-end sensing, WebAudio-device bridge, event validation, simulation and iterative instrumentation, not social popularity.

## Quality gates, costs and failure modes

- Simulate before deployment. Test with known sound source and independent claps; don't accept a coordinate without uncertainty and physically plausible time differences.
- Devices differ in browser microphone latency, scheduling drift, room echo, gain and audio permissions. Calibration can be inaccurate; fallback manually positioned sensors.
- Most important: replay short detections for **human confirmation** of the target chirp before automatic tracking; preserve sensor logs and clips where privacy permits.
- The repo can install/replace executable modules over its WebSocket channel in an experimental hot-update mode: run **only with trusted devices on a private LAN**, audit the update surface, and avoid exposure over public internet.
- Multi-device setup costs time and imposes mic/privacy considerations even when APIs are free. Don't mistake a successful personal experiment for production-grade safety sensor equipment.

## Transfer to portfolio / career

Build into a portfolio a general “agent observing external state” mini-lab: define external signals → collect controlled observations → simulate → detect → human label → update hypothesis → evidence-rich dashboard and final verification. The idea transfers to browser agents, operational observability, hardware experiments, AI evaluations and automated testing. This is more convincing than a visual demo that has no measurable ground truth.

Related Concept IDs: `concept:agent-harness`, `concept:agent-evaluation`, `concept:agent-observability-trace`. Evidence: primary independent builder account with public code; generalized robustness not established.
