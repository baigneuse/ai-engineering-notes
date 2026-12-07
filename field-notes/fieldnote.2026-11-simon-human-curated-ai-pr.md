---
id: "fieldnote:2026-11-simon-human-curated-ai-pr"
title: "Field Note — Human-curated AI PRs: concise review surface and trace appendix"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-11-16
source_urls:
  - "https://simonwillison.net/2026/Nov/9/details-summary/"
related_ids:
  - "concept:agent-evaluation"
  - "concept:agent-observability-trace"
evidence_status: "source-based research; tests have individually stated boundaries"
---

# Field Note — Human-curated AI PRs: concise review surface and trace appendix

> 公开工程研究笔记。不能将单一来源的实验/案例归因推广为独立生产结论。

## Source

Independent practitioner Simon Willison, [2026-11-09 post](https://simonwillison.net/2026/Nov/9/details-summary/), with linked real GitHub PRs. Reusable engineering communication technique, not a breakthrough model capability.

## The specific workflow

Use the GitHub pull request as the unit of AI-assisted work. Place the human-approved summary at the top: (1) what user-visible behavior changed and why, (2) screenshot or example output if relevant, (3) test results, limitations and review request. Place the full agent-written implementation narrative in a collapsed HTML `<details><summary>Model / effort</summary>...` section, which GitHub supports in PR Markdown. Keep original detailed trace accessible rather than deleting it.

## Gates

- Human author checks that the short summary accurately reflects the code diff and test output; automatic model prose is never evidence of tests passing.
- For changes to security, permissions, data migration and destructive actions, do **not** bury risks and review requirements inside the collapsed section.
- Explicitly link CI checks, reproducible command and before/after observable behavior.
- Track decision and ownership separately from agent-generated narration. Ask reviewer to inspect the diff, not merely the paragraph.

## Cost / failure modes / novelty

Cost: near-zero additional tooling, but a few minutes of human editorial review per PR. Advantage: reduces reviewers' cognitive load and keeps detail on demand. Failure: the concise summary may become PR-washing, hiding consequential changes. This is a pragmatic interface pattern, not novel model or agent design.

## Portfolio value

Try now in any multi-agent coding project, particularly when maintaining a visible public GitHub portfolio. Include clear demos, acceptance tests, evidence links and a bounded appendix. Saves more time than another generic “coding prompt” collection.

Related Concept IDs: `concept:agent-evaluation`, `concept:agent-observability-trace`. Evidence: independent practitioner report with examples; impact on reviewer throughput not systematically tested.
