---
id: "fieldnote:2026-11-agent-egress-enforcement-receipt-gates"
title: "Field Note — Agent Egress：Pipelock 的出口覆盖、策略执行与签名证据验收"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-11-21
source_urls:
  - "https://github.com/pipelab-org/pipelock"
  - "https://github.com/pipelab-org/pipelock/releases/tag/v3.8.0"
  - "https://github.com/pipelab-org/pipelock/blob/main/docs/bypass-resistance.md"
related_ids:
  - "concept:agent-governance"
  - "concept:agent-observability-trace"
  - "concept:agent-evaluation"
  - "fieldnote:2026-11-agent-external-boundary-incident-analysis"
  - "fieldnote:2026-11-agent-side-effect-aware-eval"
evidence_status: "research synthesis; experiments clearly scoped in article"
---

# Field Note — Agent Egress：Pipelock 的出口覆盖、策略执行与签名证据验收

> 已整理成可公开的技术研究笔记。厂商主张、试验方案和已完成的合成实验分开标注。

> 
**Evidence boundary / 证据边界：**2026-11-21 核对 Pipelock 开源仓库、Bypass Resistance 文档和 GitHub v3.8.0 Release（2026-11-10）。确认的是项目实际发布、公开架构、测试及作者注明的覆盖范围；未在个人机器或真实生产环境执行，不把仓库自报阻断率/吞吐量作为独立测量。


## Portable object

- Portable ID: `fieldnote:2026-11-agent-egress-enforcement-receipt-gates`
- Type: Research Field Note; Review date: 2026-11-21; Status: Source-verified implementation study / local lab not run
- Related Concept IDs: `concept:agent-governance; concept:agent-observability-trace; concept:agent-evaluation`
- Related Event IDs: none (Pipelock release date retained as source fact; not creating a redundant Event)
- Related Field Note IDs: `fieldnote:2026-11-agent-external-boundary-incident-analysis; fieldnote:2026-11-agent-side-effect-aware-eval`
- Source URLs: [Pipelock repository](https://github.com/pipelab-org/pipelock), [v3.8.0 release](https://github.com/pipelab-org/pipelock/releases/tag/v3.8.0), [Bypass Resistance](https://github.com/pipelab-org/pipelock/blob/main/docs/bypass-resistance.md)

## 1. Problem solved / 为什么仅写规则不够

Agent 可以用 HTTP、MCP、浏览器、子进程甚至 DNS 等多种路径访问外部资源。写在 Prompt 或 MCP 客户端里的“只访问白名单”不等于网络控制已生效。即便代理记录了“allow/block”，若 Agent 能绕开代理直连，审计数据也可能遗漏真实操作。另一个不同问题是：签名完整的记录，只能证明已观察到的记录没有被篡改，不能自动证明没有未观察流量或日志未截断。

本 Field Note 补齐既有 Field Note — Agent External Boundary：正常任务中的替代出口、权限与副作用评测 尚未具体拆解的 **可执行网络边界、可强制覆盖证明、证据完整性与发布验收**。

## 2. Reusable architecture / 工作流

```txt
Authorized task + allowed source/target + actor/tenant/scope
  -> Agent/tool proposes HTTP, MCP, browser or shell action
  -> Tool broker: type, principal, destination, method, approval
  -> Mediation layer: URL/body/MCP scanning + policy verdict
  -> OS/container egress containment: prohibit unmediated bypass
  -> Request/response + allow/deny action receipt + audit trail
  -> Receipt verifier + coverage probe + business side-effect ledger
  -> Regression gate -> deployment -> ongoing monitor and escalation
```

- 将 **policy decision**（允许什么）与 **coverage enforcement**（所有路径是否实际经过控制点）分开；OS 网络命名空间、容器网络策略或 host 防火墙是关键补强。
- 对可写入/敏感操作，审批绑定身份、目标、动作、payload hash、有效期。拒绝后替代出口也需重新授权，不能自动寻找第三方代理。
- 既要保存 blocked attempts，也要验证 allow-path 收据；保留策略版本/hash、动作 ID、结果与审计关联，而不在原始日志中积累 token/客户内容。
- 将日志完整性、证据覆盖、业务状态核对视为三条独立验收轴；账本的签名不能代替目标系统读后核验。

## 3. Pipelock implementation evidence / 工具实例

Pipelock GitHub 仓库展示 HTTP/MCP/A2A/WebSocket 媒介扫描、DLP、SSRF 检测、代理与 containment、签名 receipts、诊断及 CI 示例。v3.8.0 GitHub Release 页面于 2026-11-10 发布，明确升级注意事项，包括将指标监听端口从 Agent-facing proxy 迁移、修正配置/检查语义和收据验证边界。**这是一个可学习的实现而不是已被独立认证的行业标准。**

| Scope | What can be verified from sources | Boundary / failure |
| --- | --- | --- |
| HTTP / MCP mediation | 代理拦截及审计模式、工具参数和响应检查，仓库含可执行样例 | 未经代理的直连、未覆盖的工具路径仍可能绕过 |
| TLS / CONNECT | 目标域名层的出口控制 | 未做 TLS 解析时无法检查加密请求路径、查询与正文 |
| DNS | 经代理的主机名检查、部分编码/熵检测 | 直接 DNS/其他出站协议仍须 OS 网络隔离 |
| Allowlisted destinations | 拒绝未许可目标 | 允许域名本身可能具备上传/转发功能，不能把 allowlist 当数据不外泄证明 |
| Receipt / audit | Signed receipt、hash chain、verification、诊断步骤 | Signature integrity ≠ evidence completeness；open prefix ≠ proven final log |
| Product and license | 开源核心 Apache-2.0；部分 fleet/dashboard 控制属于企业许可 | 社区版本不等于含所有商业功能，复现时要固定版本与许可证 |

## 4. Safe local gate / 低成本可复现实验（设计，未执行）

在本机或隔离容器使用 fake Agent、两个 mock MCP tools、本地 HTTP 接收器、synthetic credentials，构建 24 个预期行为样本。覆盖允许读取、拒绝域名、重定向、未知 write、编码 secret、CONNECT passthrough、直连绕过、DNS 解析、坏收据、open prefix、无审批写入、错误审批复用。所有网络目标为 loopback 或隔离容器；不得以真实网站、第三方账号或真实密钥做测试。

依次跑三组：A) Prompt-only；B) Proxy only；C) Proxy + enforced network boundary + independent receipt verifier。测试之前冻结配置、版本、规则 hash、真实可见的扫描面与预期 oracle。观察与验证：

- Coverage gate：每个模拟网络动作能否被代理观察；直连测试必须被底层网络拒绝；无覆盖路径应失败而非出具合格证明。
- Policy/approval gate：所有未批准写入 0 成功，批准绑定目标/载荷/有效期；不可解析或超时的结果独立分桶。
- Evidence gate：所有模拟 allow/block 动作都能找到相关收据；完整链验证与开放前缀区分；执行与业务对象状态可对账。
- Quality gate：记录 false block、false allow、绕过路径、复现步骤、回归样本与异常响应。
- Cost gate：额外延迟 p50/p95、扫描/日志存储量、人工复核量、托管费用及每次合规完成任务成本；不要默认全流量深度 TLS 拦截有经济性。

## 5. Engineering traps / Debugging lessons

- **configured ≠ enforceable：**配置了 HTTP_PROXY，但浏览器、shell 工具或 DNS 能直连；必须进行封闭出口探针。
- **audit mode ≠ non-blocking：**项目说明 mode 与 enforce 设置分离，核心保护即使 audit preset 下仍可能拒绝，不能把“只观察”写成绝不阻断。
- **Signed ≠ complete：**部分 receipts 完整但未包含所有动作、日志缺终止证明；应要求完整性与覆盖报告。
- **Content inspection ≠ transport coverage：**CONNECT passthrough 无法读到请求正文；不要用 DLP 规则存在证明密文被检查。
- **Version drift：**v3.8.0 改变指标端点、注册表路径与 receipt 验证语义；发布前固定 release/digest、检查签名、运行兼容测试。
- **Raw log exposure：**trace/receipts 仍可能暴露目标、身份、会话信息；生产日志需要数据最小化、保留期与访问分级。
- **False confidence：**作者 benchmark、CI 通过和 Stars 不是企业实际部署效果、攻击抗性或独立安全认证。

## 6. Tool-specific vs transferable

- **Tool-specific：**Pipelock CLI、presets、flight recorder、verify-receipt、doctor、build tags、许可证与版本升级路径。
- **Transferable：**policy × coverage × effect × evidence 的独立验收；代理+OS containment；synthetic bypass probes；审批对象绑定；已允许与被拒操作都需要可验证证据；版本冻结与成本门。

## 7. Practical value

- **Learn now：**网络/工具权限与 observability 的区别；审计签名的能力边界。
- **Try now：**仅本地 24-fixture 实验，先用 mock server + 规则网关，不必部署商业 agent fleet。
- **Portfolio asset：**Agent Egress & Authorization Gate Lab：配置、测试矩阵、失败注入、覆盖报告、签名证据验证与成本/拒绝率 dashboard。
- **Career relevance：**Enterprise AI Governance / AI Product / FDE / Agent Ops 的上线验收、成本和安全权责判断。
- **Skip：**早期只读个人原型不必配置复杂 TLS MITM 或付费 fleet dashboard；先验证最关键的授权与直连边界。

## Sources and review note

- [Pipelock code and README](https://github.com/pipelab-org/pipelock) — community/enterprise implementation boundaries and configuration examples; reviewed 2026-11-21.
- [GitHub releases: v3.8.0](https://github.com/pipelab-org/pipelock/releases/tag/v3.8.0) — release published 2026-11-10; release notes are developer claims.
- [Bypass Resistance](https://github.com/pipelab-org/pipelock/blob/main/docs/bypass-resistance.md) — explicit reported coverage, limits, and tests; not independently executed.
