---
id: "concept:formal-verification-lean"
title: "Formal Verification / Lean"
type: concept
category: "AI for Science"
status: "Active"
last_reviewed: 2026-11-09
source_urls:
  - "https://openai.com/index/building-scientific-understanding-with-academic-communities/"
  - "https://www.anthropic.com/research/formalizing-fermats-last-theorem"
related_ids:
  - "event:2026-10-26-openai-eth-refutation"
  - "event:2026-11-02-eth-long-live-sh"
  - "debate:formal-verification-vs-scientific-acceptance"
evidence_status: "source-based research; claims not independently reproduced"
---

# Formal Verification / Lean

> 公开选编。来源主张不代表独立验证；尚未执行的实验仍是研究方案。

## L0｜一句话

形式化验证不是让 AI “觉得证明对”，而是让证明进入一个**每一步都能被 proof assistant 检查**的体系。

## L1｜说人话

数学家写证明时，会省略很多“大家都知道”的步骤。Lean 这类 proof assistant 不接受这种模糊：定义、假设、推理和结论都必须明确编码，机器才能检查逻辑链是否成立。

## L2｜它验证什么

形式化证明可以强力验证：

> 在给定公理、定义和形式化命题的前提下，结论是否逻辑成立。

但它**不能自动保证**：

- 形式化的命题就是原始自然语言问题；
- 形式化定义没有偷换概念；
- 研究结果具有实际意义；
- 证明解释足够让人类理解。

## L3｜为什么 AI 时代更重要

当 AI 生成证明速度超过人类审核速度，形式化工具可以承担大量局部正确性检查，缓解验证瓶颈。

但这会把问题从“proof checking”推向更高层：formalization correctness、problem correspondence、credit、independent replication。

## L4｜2026 的信号

OpenAI 公布多项 AI 生成数学结果并提供 Lean 形式化；Anthropic 也公布了由 Claude 参与完成的 Fermat's Last Theorem 形式化工作。形式化验证开始成为 AI for Mathematics 的基础设施，而不只是数学社区的小众工具。

## L5｜核心争议

**机器可检查 ≠ 科学共同体已经接受。**

形式化证明大幅提高逻辑可靠性，但仍需要专家核验“形式系统中的命题”与“人们真正关心的问题”之间是否一致。

## 参考资料

- [OpenAI — Working with academic communities](https://openai.com/index/building-scientific-understanding-with-academic-communities/)
- [Anthropic — Formalizing Fermat's Last Theorem](https://www.anthropic.com/research/formalizing-fermats-last-theorem)
