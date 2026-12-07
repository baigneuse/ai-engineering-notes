---
id: "event:2026-12-02-github-public-pr-target-default-block"
title: "GitHub Actions begins default pull\\_request\\_target enforcement for affected public repositories"
type: event
category: ["Safety / Governance","Infrastructure"]
status: "Confirmed"
event_date: 2026-12-02
last_reviewed: 2026-12-03
source_urls:
  - "https://blog.github.com/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/"
  - "https://blog.github.com/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/"
  - "https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target"
related_ids:
  - "concept:agent-governance"
  - "fieldnote:2026-11-private-to-public-kb-publishing-gates"
evidence_strength: "A — Primary / formal"
evidence_type: "Verified fact"
source_type: "Official"
---

# GitHub Actions begins default pull\_request\_target enforcement for affected public repositories

> 事件日期：2026-12-02。请分别看待正式发布、原始来源主张及尚未独立验证的效果数字。

## Event / evidence boundary

GitHub 于 2026-11-02 公告将默认阻断的生效时间推迟到 2026-12-02；12-02 官方再次确认该日期。适用 GitHub Free、Team、Enterprise Cloud 中受影响的公开仓库；已有适用事件策略仍有效，private/internal 不在本次默认规则范围。此条 Confirmed 指官方政策及生效公告，不是所有仓库均已独立测试。官方 reference 在本次读取时仍有 evaluate-mode 旧措辞，具体仓库应检查 Policy insights，不推断其实际配置。

## Engineering significance

公开 PR 内容及其构建产物属于不可信输入，不能进入持有私有源凭据或高权限写 token 的执行环境。即便触发器被限制，其他高权限工作流也可能错误执行未审查输入；不要将默认策略视为完整发布安全证明。

## Related IDs / sources

Related Concept IDs: `concept:agent-governance`。Related Field Note ID: `fieldnote:2026-11-private-to-public-kb-publishing-gates` — Field Note — 私有知识库→公开 GitHub：精选发布、授权与 CI 安全门。

- [2026-12-02 official enforcement announcement](https://blog.github.com/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/)
- [2026-11-02 announcement](https://blog.github.com/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/)
- [GitHub security reference](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target)

No repository configuration changed. No public release authorized.
