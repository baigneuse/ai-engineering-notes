# Publication Policy / 公开边界

## Scope

2026-12-07：资料库所有当时存在、经过安全检查的 **16 Concepts、45 Events、8 Debates、45 Field Notes** 已根据所有者明确提出的全量迁移要求公开。公开的是筛选后的研究文本，而不是整个 Notion 工作区。

## Default-private safeguards

- 私人 Notion canonical 数据、用户记忆、个人职业资料、原始聊天、私有 GitHub 源码、内部客户或雇主记录、凭证及个人身份资料不公开。
- 私人原始 Notion 页面链接与附件不进入公开 Markdown。发现非可移植附件或私人段落先移除或另作安全改写，不能盲目复制。
- 公开研究保留稳定 colon-based Portable IDs、标准 Source URLs、相关对象 ID、事件日期、复核日期、证据状态和重要修正。
- 公共网页、代码仓库可阅读，不等于获得复制与再分发许可。保留来源指向并用原创摘要，不复制整篇第三方作品。
- 区分官方发布、厂商/作者自述、推断、Open Question、未执行实验和已执行合成微实验，不将局部测试标记为产品全面通过。

## Updates and review gates

- **Already published objects:** 只有确有实质变更、通过内容/隐私/来源审核时才增量同步；提交后回读验证，无改动不产生空 commit。
- **Future new objects:** 默认先作为候选，检查用途与公开边界；未经明确授权不自动从私人主库披露新对象。
- 不在公开 GitHub Actions 中保存私人 Notion 凭据，不允许未经审批的自动发布或数据写回私有主库。
- 出现不确定的个人信息、外部权限、版权或材料来源时，暂停对应对象并报告，不能以“全量”作为无条件披露授权。

## Argument-preserving publication standard (2026-12-12)

For research and engineering notes with substantive reasoning, preserve the information that makes the work reusable, not merely its final conclusions. Concise concept summaries remain useful as navigation, but are not substitutes for deeper argument or evidence records.

- Capture the original problem and constraints; initial hypotheses; evidence and inference steps; meaningful objections, alternatives and trade-offs; evidence-driven revisions and rejected paths; conclusions, uncertainty, transfer conditions and failure boundaries.
- Distinguish source claims, verified facts, interpretations, user-originated insights where safe and authorized, model contributions where relevant, and experiments actually performed versus proposed. Do not fabricate missing reasoning or attribution. If source material is unavailable, mark the gap instead of recreating it from generic knowledge.
- Preserve stable Portable IDs, public source URLs, review dates, evidence status and safe related IDs. Record revision/supersession history and public evidence anchors where available. Preserve branch and cross-topic relationships without exposing private conversation identifiers, URLs, quotations, personal details or nonpublic artifacts.
- For already approved objects, prioritize substantive improvements to shallow summaries when the canonical source and publication review support them. Do not copy private reasoning or source anchors indiscriminately; omit or safely abstract private context. All previous approval, copyright and privacy gates remain in effect; new objects still require explicit approval.
- Acceptance: a reader or another agent should be able to explain why the conclusion follows, what evidence or objections changed it, where it fails, and how to continue testing it. A generic summary alone is not a completed deep research note. Report incomplete or unavailable source material accurately; never imply full historical backfill or cross-model validation has occurred without evidence.

**Canonical:** Private knowledge base remains the source of truth. This repository is a portable, curated public mirror, not a full private backup or a two-way sync.
