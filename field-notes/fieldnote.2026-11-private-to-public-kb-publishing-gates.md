---
id: "fieldnote:2026-11-private-to-public-kb-publishing-gates"
title: "Field Note — 私有知识库→公开 GitHub：精选发布、授权与 CI 安全门"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-03
source_urls:
  - "https://docs.github.com/en/actions/reference/security/secure-use"
  - "https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax"
  - "https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target"
  - "https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows"
  - "https://blog.github.com/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/"
  - "https://blog.github.com/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/"
  - "https://example.org/source"
related_ids:
  - "concept:agent-governance"
  - "concept:evidence-sufficiency"
  - "fieldnote:2026-11-simon-human-curated-ai-pr"
  - "event:2026-12-02-github-public-pr-target-default-block"
  - "fieldnote:demo"
evidence_status: "research synthesis; local tests only where explicitly stated"
---

# Field Note — 私有知识库→公开 GitHub：精选发布、授权与 CI 安全门

> 公开的技术研究记录。来源主张、可迁移方法、待执行实验及已执行实验的边界以正文为准。

## Scope / Provenance

这是基于 2026-11-20 已提出、但尚未最终批准目标公开仓库的 Notion→GitHub 精选公开需求，补录为可复用的工程设计。**仅是设计/研究笔记；没有部署、创建公开仓库、上传任何私人资料，也没有获得自动公开的授权。**

- Portable ID: `fieldnote:2026-11-private-to-public-kb-publishing-gates`
- Related Concept IDs: `concept:agent-governance; concept:evidence-sufficiency`
- Related Field Note ID: `fieldnote:2026-11-simon-human-curated-ai-pr` (PR 中的人工审查界面，可借用但不等于隐私发布控制)
- Source/working context: AI Knowledge Base — Portability & Backup Standard；官方 GitHub Actions 文档（下方链接）
- Evidence status: verified platform mechanisms + proposed architecture; implementation and security tests **not run**; reviewed 2026-11-22.

## 1. Problem solved / 核心问题

Notion 私人知识页可能包含内部项目、个人背景、未经核实的资料、第三方片段或仅为自己保留的判断。把整个 Notion 数据库直接同步到 Public GitHub，哪怕之后删除，内容也可能留在 Git 历史、fork、镜像或 Actions logs 中。**“同步成功”不代表“内容已获授权公开”。**

目标是在不修改私人 canonical 知识库、且不承诺 GitHub 是完整灾备的前提下，提供一个有门槛的 curated public mirror。与 Field Note — Human-curated AI PRs: concise review surface and trace appendix 的差异：后者控制审查表达，本笔记控制从私人源到公开 Git 历史的发布资格与可恢复性。

## 2. Workflow / Architecture (proposed, not deployed)

```txt
Approved private Notion scope
  → explicit publication allowlist by Portable ID (default DENY)
  → fetch full page + properties + sources
  → normalize Notion Markdown, retain Portable ID/date/evidence/related IDs
  → static publication lint: credentials/PII, client names, internal URL,
    copyrighted excerpts, unfinished evidence, unapproved attachments
  → deterministic manifest + checksum + changed-ID diff
  → manual content approval for first release, sensitive edits, new attachments
  → proposal branch/PR (review text + changed object IDs + source list)
  → merge and verify public file + rendered Markdown
  → monitoring for drift, failures and accidental releases
```

- **Two states:** private canonical content and a separately curated public representation. The latter may omit sections and must not auto-overwrite Notion.
- **Identity:** immutable colon-based `Portable ID`, standard `source_urls`, `related_ids`, original event date, last-reviewed date, evidence grade, and `public_reviewed_at`. File path is derived from Portable ID; titles can change without changing identity.
- **Default deny:** new Notion pages never publish just because their category is AI Knowledge Base. Allowlist requires explicit publication approval for a particular object/version. Notion's private/shared visibility alone is not a publication selector.
- **Release content:** Markdown + YAML front matter + public-only `manifest.json`; source links and corrections retained. A public manifest is **not** a backup manifest for private objects.
- **Delta:** compare normalized content hash by Portable ID. No changes → no commit. A failed fetch, truncated body or missing attachment → quarantine/skip rather than silently publish partial content.
- **Review:** proposed PR includes high-level diff and approval checklist, but reviewers also inspect files and source provenance. Security/visibility changes must be prominent, not folded into long AI-generated PR prose.

## 3. Why this works / Transferability

The hard security boundary is **publication authorization as data**, not a natural-language instruction to a model. Deterministic allowlist/denylist, stable identity, content-hash comparison and human approval make publication auditable and idempotent. A model may help summarize and flag sensitive strings, but cannot be the sole release authority.

GitHub workflow logic must run with least privilege. If a public repo uses Actions, `permissions` should grant only needed capabilities; avoid privileged `pull_request_target` execution of untrusted PR code. Prefer separating private-source extraction from public-repo build/validation so public PR checks never receive Notion credentials. GitHub documentation also warns scheduled workflows may be delayed, skipped or disabled for long-inactive public repositories: do not promise exact daily completion.

## 4. Quality / cost / approval gates (simulation plan)

Proposed test fixture: 12 fake Notion pages including 4 approved notes, 2 private customer cases, 1 credential string, 1 unapproved attachment, 1 withdrawn article, 1 malformed Portable ID, 1 duplicate ID, and 1 source with changed title.

| Gate | Expected result |
| --- | --- |
| Authorization | 0 publication for non-allowlisted, withdrawn or changed-scope objects |
| Privacy | 0 secrets, private links, client identifiers or unreviewed attachments in public Git history or logs |
| Portability | 0 duplicate Portable IDs; stable source, evidence/date and related-ID fields in every published Markdown object |
| Content quality | All changed files render; diff is semantically checked; original publication date ≠ sync date |
| Recoverability | Dry run, PR rejection, failed fetch and partial API response never produce a public commit |
| Cost | Record API calls, token use (if LLM used), CI minutes, review time, and cost per published object |

A manual review gate on each **new object / public-scope change / sensitive amendment** is mandatory in this design. Subsequent low-risk edits could later be automated under a separately approved rule; **no public auto-publish is currently authorized**.

## 5. Failure modes / What is tool-specific

- **Leak before detection:** if a secret enters a public Git commit, later deletion or history rewrite cannot guarantee removal from clones/forks/caches. Keep sensitive source out of the public repo and public workflow logs from the start.
- **Notion-specific:** mention objects, data-source Relations, signed attachment URLs and Notion-flavored Markdown need normalization; relation mirrors from v1 are canonical portable links. Do not export Notion workspace IDs as the sole relations.
- **GitHub-specific:** GITHUB_TOKEN scope, Actions events, PR approval workflow, schedule caveats, Git history and fork behavior. A PR is a review gate only if reviewers can inspect and reject unsafe content.
- **Transferable:** consent-scoped data movement, immutable identities, provenance, static validation, quarantine-on-unknown, human approval, idempotent release and traceability.
- **Copyright/license:** link to original sources; do not copy vendor text or full articles beyond rights. Source-verified third-party claims retain attribution, not independent truth status.

## 6. Personal value / Practical verdict

- **Learn now:** yes — provenance-aware publishing, Git/CI trust boundaries and privacy-by-default.
- **Try now:** safe local dry run using synthetic notes; no private content sent to public GitHub.
- **Portfolio asset:** high if demonstrated with before/after manifest, a privacy test suite, PR review and failed-publish cases.
- **Career relevance:** AI Product Operations, enterprise Agent governance, AI-powered knowledge/data product deployment.
- **Skip for now:** production sync, public repo creation and scheduled auto-publish until destination and publishing rules are explicitly approved.

## Primary/official references

- [GitHub Actions workflow permissions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [GitHub Actions secure use](https://docs.github.com/en/actions/reference/security/secure-use)
- [Securely using pull_request_target](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target)
- [Events that trigger workflows — schedule](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)
- AI Knowledge Base — Portability & Backup Standard (internal approved standard)

## 2026-12-03 追加复核：Approval-bound artifact & CI trust boundary

新事件：GitHub Actions begins default pull_request_target enforcement for affected public repositories；Related Event ID: `event:2026-12-02-github-public-pr-target-default-block`。官方 [12-02 生效公告](https://blog.github.com/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/) 与 [11-02 公告](https://blog.github.com/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/) 核对一致；公开仓库默认阻断存在显式策略例外，private/internal 不受影响。 [Reference](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target) 仍有 evaluate-mode 旧描述，具体执行以仓库 Policy insights 验证。不能认为阻断一个触发器就封闭所有高权限工作流；其他触发器下载的产物也要视为不可信数据。

**Problem:** 人工已批准某个 Portable ID，但在批准与发布之间正文、来源、关系、附件或目的地变化，可能导致未经批准的新版本发布（TOCTOU）。既有设计中的内容 hash 需要与授权绑定，而不只是用于判断是否更新。

**Workflow:** 私有提取/脱敏 → 生成公开候选完整包（含附件实际字节哈希、公共 manifest、来源、关系）→ 确定性序列化及 SHA-256 → 独立人审绑定 Portable ID + digest + destination + policy version → 验证批准未撤销且包完整 → 只发布批准的不可变快照；公开 PR CI 无 Notion 凭据，独立只读校验；发布前再次验证最终包。哈希证明内容一致，不证明内容适合公开，授权须存于可信控制面。

**实际本地实验（Python 标准库，8/8 断言通过；无网络、无付费 API）：** 合成对象 `{"id":"fieldnote:demo","body":"public text","sources":["https://example.org/source"],"related":[],"attachments":[]}`。批准记录含 id、hash、destination=public-demo、active。hash = SHA-256(json.dumps(obj,sort_keys=True,separators=(",",":"),ensure_ascii=False).encode())；allow = complete and active and id matches and destination matches and digest matches。原样通过；正文修改、来源修改、关系新增、附件名称新增、目的地修改、撤销批准、提取不完整七项均拒绝。此次仅测试纯函数逻辑与附件名称，不涉及实际附件字节、签名、并发撤权、原子发布、真实 CI/GitHub/Notion 导出；这些必须后续独立验证。不能替代原 12-page 隐私测试矩阵。

**Gates:** 全包而非仅正文 hash；私有源链接和未公开 related IDs 不进入公共 manifest；失败/未知默认隔离；批准撤销、策略升级和目标 repo 变化触发重审；授权读取与最终写入之间的并发竞态需独立控制；实际发布使用固定 commit/artifact digest，不在批准后重抓私人源；记录人工 review 时间、CI minutes、差异构建开销，实验无需付费模型。模型不得决定公开资格。工具专属：GitHub Actions event policies/Policy insights；可迁移：按快照授权、信任域隔离、版本化审批、不可变产物、拒绝未知。

**Practical value:** Learn now — artifact approval / TOCTOU；Try now — synthetic manifest regression；Portfolio asset — curated publishing conformance lab；Career relevance — AI Product Ops / Agent Governance / data release gate；Skip — 未批准实际仓库或自动发布，暂不部署。

Evidence status: official policy announcement + local synthetic logic test; no production release or independent GitHub enforcement test. 原来源、Portable ID 和既有设计保留。
