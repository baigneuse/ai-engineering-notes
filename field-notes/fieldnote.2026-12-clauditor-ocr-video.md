---
id: "fieldnote:2026-12-clauditor-ocr-video"
title: "Field Note — Clauditor：OCR 锚定的录屏剪辑流水线"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-07
source_urls:
  - "https://github.com/TusharSoni014/clauditor"
  - "https://fervorcreativeai.com/briefings/2026-12-06-0509/"
related_ids:
  - "debate:programmatic-vs-generative-visual-reasoning"
evidence_status: "research synthesis; distinguish reported local tests from unexecuted proposals"
---

# Field Note — Clauditor：OCR 锚定的录屏剪辑流水线

> 工程实践公开版：来源行为、作者主张、可复现实验设计和已执行的本地验证应分别对待。本文不代表生产级部署与独立基准复现。

## 2026-12-06 discovery; evidence C (inspectable code, very early)

12/6 creative AI briefing surfaced this repo; repository snapshot 3 stars, 0 forks, no adoption evidence. Not a trending project; retain as method field note only. MIT. Source [https://fervorcreativeai.com/briefings/2026-12-06-0509/](https://fervorcreativeai.com/briefings/2026-12-06-0509/) . Python/FFmpeg/Whisper/Node. Agent edits structured plan.json/captions.json, contact sheets, timestamped OCR anchoring, visual review before render, audit sheets. Studio and CLI/MCP share project state; style profile persists separately. Setup may change agent configs; inspect scripts and approve explicitly. CPU Whisper author reports ~5x slower, no end-to-end cost test.

## Reusable workflow

Narrated 30–60 sec screen recording → transcript + contact sheets → choose shot/zoom/highlight and caption plan → anchor boxes to actual OCR text across frames → preview/correct → render with deterministic FFmpeg → audit captions, timing, crop, audio and target device. Human approval before render; compare OCR mismatch, moving UI, multilingual line wraps, privacy, music rights, compute and edit minutes. Try only public/dummy footage, no install performed. Study `skills/clauditor/SKILL.md` and templates/style.json for state separation rather than blindly executing installer. Related Debate IDs: debate:programmatic-vs-generative-visual-reasoning.
