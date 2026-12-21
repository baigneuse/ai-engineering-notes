---
id: "fieldnote:2026-11-private-to-public-kb-publishing-gates"
title: "Field Note — 私有知识库→公开 GitHub：精选发布、授权与 CI 安全门"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-21
source_urls:
  - "https://docs.github.com/en/actions/reference/security/secure-use"
  - "https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax"
  - "https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target"
  - "https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows"
  - "https://blog.github.com/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/"
  - "https://blog.github.com/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/"
  - "https://github.com/baigneuse/ai-engineering-notes"
  - "https://github.com/baigneuse/ai-engineering-notes/blob/main/manifest.json"
  - "https://github.com/baigneuse/ai-engineering-notes/blob/main/TOPIC_INDEX.md"
  - "https://github.com/baigneuse/ai-engineering-notes/blob/main/PUBLICATION_POLICY.md"
  - "https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files"
  - "https://docs.github.com/en/rest/git/trees"
related_ids:
  - "concept:agent-governance"
  - "concept:evidence-sufficiency"
  - "fieldnote:2026-11-simon-human-curated-ai-pr"
  - "event:2026-12-02-github-public-pr-target-default-block"
evidence_status: "public source review; local Git synthetic test recorded; browser/CI deployment not validated; partial argument reconstruction"
---

# Field Note — 私有知识库→公开 GitHub：精选发布、授权与 CI 安全门

## 阅读正文 · 2026-12-21：为什么目录与正文不能随意读取最新版本？

一个可独立阅读的知识产品通常有三层：canonical 母本、经批准的便携发布镜像，以及只读呈现层。阅读器先取得 manifest（目录），显示文章的复核日期，再在点击时获取正文。如果目录下载后恰好有新提交改变正文，继续向可变 main 请求就可能显示旧目录与新正文；只以 Portable ID 缓存又可能出现新目录与旧正文。链接可用、ID 一致，却读到了不属于该版本的证据。

Portable ID 解决跨修订的对象身份；Git commit 则确定一棵特定文件树。[GitHub 固定文件链接文档](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files) 和 [Git trees API](https://docs.github.com/en/rest/git/trees) 支持按提交引用具体版本与读取文件对象。先解析一次发布 commit，然后所有目录和正文从该 commit 读取，能避免分支更新造成的混合快照。它不能保证文件永远可访问、内容真实或获准发布。12-21 读取的旧公开快照为 commit 8c09cdfce83d2401dd9a630e6dba175ba22630ef；其目录有 114 个不同 ID 和路径，抽查一篇媒体证据笔记的元数据一致；对象未设置独立内容摘要字段。以下 SHA-256 门是研究设计，不是生产已部署能力。未全面审查当时的所有文件。

### 原子切换与按需加载的取舍

固定 commit 后，仍要决定切换时机。如果新版目录已下载而某篇正文失败，不能把旧正文静默放进标记为新版的视图。可以先完成所需文件校验再整体切换；也可以立即显示新目录、按需加载正文，对失败项标记不可用，并清楚区分旧快照。前者增加带宽、延迟和存储，后者适合大目录和慢网络，但需要明确的状态及失败处理。

只以 commit 作缓存键会使未修改正文也失效。可以用可信发布目录中的内容摘要或固定 Git tree 的对象标识验证字节一致后复用缓存。Hash 只证明一致性，不证明真实性、版权或批准；不能信任下载正文自报的摘要。审批仍需绑定批准的内容、目的地及策略版本；私有提取与公开构建分离，最小权限可参照 [GitHub Actions 安全指南](https://docs.github.com/en/actions/reference/security/secure-use)。

同样的问题会出现在文档 RAG：新版索引指向旧版 PDF 段落时，引用看似可打开却可能不再支持结论。这里是理论迁移，不是实测。将来源身份、文档修订和证据锚点分开，才能判断何时拒绝旧缓存。

### 实验档案：12-21 真实本地 Git + 合成文档

原研究使用 Python 标准库、临时目录和本地 Git CLI，创建两个真实 commit。两篇虚拟文档 a.md、b.md 只有 a 的正文发生变化，每个提交的合成 manifest 含 ID、路径、SHA-256。没有更改实际公开仓库，也没有网络或付费 API。本次同步未重跑；记录 7/7 预期断言通过。

| 检查 | 结果 |
| --- | --- |
| 旧目录读当前 main 的新 a | 摘要不符 |
| 旧目录读固定旧 commit 的 a | 匹配 |
| 新目录使用仅按 ID 缓存的旧 a | 拒绝 |
| 新目录复用未变化 b | 匹配，可复用 |
| 人为损坏正文 | 摘要不符 |
| 候选新版缺 b | 不切换，保留旧快照 |
| 候选新版完整 | 校验通过 |

复现核心：对文件字节计算 hashlib.sha256(...).hexdigest() 后写入合成 manifest；git add、git commit、git rev-parse HEAD 固定版本；git show REF:PATH 读取；stage 遇缺失或不匹配返回失败，否则返回完整候选映射。这验证本地 Git 读取与合成校验逻辑，不验证浏览器并发、CDN、离线缓存、实际阅读器修改或生产 CI。旧 12-page 测试方案、12-03 批准绑定实验以及 12-09 状态更正保留在后文；后文“尚未执行”指当时历史状态或未完成的真实部署验证。

### 后续研究

大型目录如何在不全量下载的情况下按需提供可验证一致性？版本撤销或访问权变化时如何区分本地已有旧副本和当前有权展示？先做两版本、缺页、错误回退的本地回归，再测请求数、字节数、加载延迟、缓存命中和审查成本；不要将私人阅读器或未批准的内容用于公开构建。

原始研究需求是建立可独立导航的阅读入口；新质疑、实验及缓存判据为 AI 辅助研究。私人材料、原文与身份不进入发布，完整历史反论和精确锚点仍缺失；静态阅读门不等于用户阅读反馈或跨模型验证。


---

## 历史公开研究档案（截至 2026-12-09；其中的状态以当时为准）
> 公开的技术研究记录。来源主张、可迁移方法、待执行实验及已执行实验的边界以正文为准。

## Scope / Provenance

这是基于 2026-11-20 已提出、但尚未最终批准目标公开仓库的 Notion→GitHub 精选公开需求，补录为可复用的工程设计。**以下为 2026-11-22 的历史设计与授权状态，不是当前部署状态；见 2026-12-09 更正。** 当时未部署或获准自动公开。

- Portable ID: `fieldnote:2026-11-private-to-public-kb-publishing-gates`
- Related Concept IDs: `concept:agent-governance; concept:evidence-sufficiency`
- Related Field Note ID: `fieldnote:2026-11-simon-human-curated-ai-pr` (PR 中的人工审查界面，可借用但不等于隐私发布控制)
- Source/working context: AI Knowledge Base — Portability & Backup Standard；官方 GitHub Actions 文档（下方链接）
- Evidence status: verified platform mechanisms + proposed architecture; implementation and security tests **not run**; reviewed 2026-11-22.

## 1. Problem solved / 核心问题

Notion 私人知识页可能包含内部项目、个人背景、未经核实的资料、第三方片段或仅为自己保留的判断。把整个 Notion 数据库直接同步到 Public GitHub，哪怕之后删除，内容也可能留在 Git 历史、fork、镜像或 Actions logs 中。**“同步成功”不代表“内容已获授权公开”。**

目标是在不修改私人 canonical 知识库、且不承诺 GitHub 是完整灾备的前提下，提供一个有门槛的 curated public mirror。与 Field Note — Human-curated AI PRs: concise review surface and trace appendix 的差异：后者控制审查表达，本笔记控制从私人源到公开 Git 历史的发布资格与可恢复性。

## 2. Workflow / Architecture (historical proposed design)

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
- **Historical recommendation (2026-11-22):** production sync, public repo creation and scheduled auto-publish require explicit destination and publishing rules; see 2026-12-09 status correction.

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

**Practical value:** Learn now — artifact approval / TOCTOU；Try now — synthetic manifest regression；Skip（2026-12-03 历史判断）— 当时未批准的仓库或自动发布不部署；见后续更正。

Evidence status: official policy announcement + local synthetic logic test; no production release or independent GitHub enforcement test. 原来源、Portable ID 和既有设计保留。

## 2026-12-09 状态更正：公开镜像与阅读层的分离

**更正依据（2026-12-08）:** 11-22 和 12-03 的“尚未批准目标仓库、尚未发布”是当时的历史状态，而非当前状态。已实际读取本 [公开仓库](https://github.com/baigneuse/ai-engineering-notes)、[manifest](https://github.com/baigneuse/ai-engineering-notes/blob/main/manifest.json)、[主题目录](https://github.com/baigneuse/ai-engineering-notes/blob/main/TOPIC_INDEX.md) 和 [发布政策](https://github.com/baigneuse/ai-engineering-notes/blob/main/PUBLICATION_POLICY.md)。当时清单记录 114 个公开对象（16 Concepts、45 Events、8 Debates、45 Field Notes），最近同步日期为 2026-12-08。已授权的精选镜像真实存在；它不是完整私人备份，不意味着新对象自动获准公开，也不证明此前提出的完整 CI 安全系统已经部署或通过验收。

**可迁移阅读架构：** canonical storage → approved portable mirror → read-only presentation。静态 HTML 可内嵌目录和少量离线摘要，按 Portable ID 导航；通过只读请求获取公开 Markdown、manifest 和主题目录，区分事件日期与复核日期，并将阅读进度留在浏览器本地而非写回知识库。保留未知主题的 fallback、超时、加载失败提示与离线目录；无需模型调用或 canonical 写权限。

**证据边界：** 研究记录中 2026-12-08 的本地原型于 12-09 经静态源码检查，确认浏览器本地状态的失败处理、12 秒网络超时、会话内刷新及全文索引等设计。实际私人原型及其内容不属于公开发布范围，此处仅保留通用架构。静态检查没有证明移动端预览兼容性、网络端到端可用性、未来任意 Markdown 的安全渲染或生产部署。

**版本一致性与发布门：** 当目录和正文来自可变 main 分支且会话缓存旧正文时，刷新清单不保证正文属于同一版本。建议将 manifest 与正文固定到同一 commit/release；内容版本变化时失效缓存；验证 ID、路径和 URL；安全渲染不可信 Markdown；测试丢失/截断、离线与隐私链接排除。公共站点只以已批准公开镜像为输入，不从混合私人内容的阅读器构建。记录失败率、传输字节、延迟和人工复核成本。上述版本一致性与部署测试尚未执行；无新增公开授权。

原有 Portable ID、来源和关系保留。
