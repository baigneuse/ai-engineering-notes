---
id: "fieldnote:2026-11-curl-rust-rewrites-maintenance-gap"
title: "Field Note — curl Rust 重写：AI 迁移演示与长期维护能力的差距"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-11-23
source_urls:
  - "https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/"
related_ids:
  - "concept:agent-evaluation"
  - "concept:evidence-sufficiency"
  - "concept:ai-finops"
evidence_status: "research synthesis; local tests only where explicitly stated"
---

# Field Note — curl Rust 重写：AI 迁移演示与长期维护能力的差距

> 公开的技术研究记录。来源主张、可迁移方法、待执行实验及已执行实验的边界以正文为准。

## Author / source / date

- 2026-11-17，curl 核心维护者 Daniel Stenberg 对数个声称由 coding agent 快速重写 curl C→Rust 的案例作方法论审查：[Actual curl rewrites in Rust](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/).
- 文章提及约185k lines C to 340k Rust、某团队宣称约 \$8,600 Agent 费用及若干发布/转译指标。但作者并**未逐个独立测试这些新重写库**，不能把其批评当作实际测得的 bug rate。
- Related Portable IDs: `concept:agent-evaluation`, `concept:evidence-sufficiency`, `concept:ai-finops`.

## Reusable assessment method

核心区分：**快速生成大量可编译代码** 与 **构建可持续维护、与原项目功能兼容的长期替代品**。原始 curl 活跃项目仍不断修复缺陷和新增行为。Rust 可能消除部分内存安全问题，但不会自动解决协议兼容、解析错误、逻辑安全、平台移植、性能退化。

任何“AI 一周重写 X”演示应通过如下质量门：

1. **Coverage:** 功能/API/ABI、平台、协议选项、错误代码和 edge case 比照原版 checklist。
2. **Correctness:** golden fixtures、差异测试（differential tests）、真实用户流量或其隐私安全回放。
3. **Safety:** 历史 CVE 复现、fuzzing、依赖许可证/供应链扫描。
4. **Performance:** 同 workload/硬件/网络环境的延迟、吞吐、峰值内存/能耗，而不是单次 demo。
5. **Maintainer test:** 追踪原上游 2–4 周新 commit、bug fixes 和 release；重写版能否按可接受成本跟进。
6. **Total cost:** API token + 人工审阅 + 测试 + 后续维护 + 实际 adoption; 单纯 prompt token 花费不等于重写项目全成本。

## Novelty and limits

旧洞见“维护比写代码难”并不新；新刺激在于 2026 年 coding agents 引发夸张代码迁移宣传，原项目维护者给出可观察的长期维护对照。文章数字是作者与展示者的说法，未当作独立实验结果。

## Verdict

**Learn now / Career relevance**：判断 coding agent 的交付，不看生成代码行数，而看长期 patch compatibility 和 verification completeness。特别适合用户做作品集时避免“看上去有 UI，实际未经过业务验收”的风险。证据 B（权威维护者一手审视；非第三方测试报告）。
