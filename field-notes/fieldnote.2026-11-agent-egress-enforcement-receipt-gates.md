---
id: "fieldnote:2026-11-agent-egress-enforcement-receipt-gates"
title: "Field Note — Agent Egress：Pipelock 的出口覆盖、策略执行与签名证据验收"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-22
source_urls:
  - "https://github.com/pipelab-org/pipelock"
  - "https://github.com/pipelab-org/pipelock/releases/tag/v3.8.0"
  - "https://github.com/pipelab-org/pipelock/blob/main/docs/bypass-resistance.md"
  - "https://github.com/pipelab-org/pipelock/blob/main/docs/guides/receipt-verification.md"
  - "https://github.com/pipelab-org/pipelock/blob/main/docs/security/audit-packet-threat-model.md"
  - "https://pipelab.org/verify/"
related_ids:
  - "concept:agent-governance"
  - "concept:agent-observability-trace"
  - "concept:agent-evaluation"
  - "fieldnote:2026-11-agent-external-boundary-incident-analysis"
  - "fieldnote:2026-11-agent-side-effect-aware-eval"
evidence_status: "public implementation documentation reviewed; recorded local Ed25519/SHA-256 synthetic assertions 8/8 (2026-12-22), not rerun during publication; Pipelock integration and 24-fixture network matrix untested; historical argument anchors incomplete"
---

# 签名日志为什么仍可能漏掉整个 Agent 的工作？

2026-12-22 · 在 2026-11-21 的 Pipelock 出口治理研究基础上补强。本文讨论证据验收，不是产品安全认证。

设想两个独立的 Agent 执行一批获准的资料处理任务。需要知道它们是否只调用被授权的服务，以及任务结果是否真实完成。让 Agent 自己报告合规并不足够：工具声明与实际网络行为是两层不同的事实。把网络请求交给可执行策略的代理，并由代理独立生成记录，才能建立更可信的观测点。但要证明所有请求都经过该点，还需要隔离与覆盖测试；允许访问某服务，也不意味着服务中的每项业务动作都获准。

## 从单条记录的真实性到整个运行的完整性

哈希链为记录建立有序依赖：每条记录承诺前一条记录的摘要，修改链中间的内容会影响后续链接。Ed25519 签名则让验证者在拥有预先信任的公钥、签名者及验证环境未失陷等条件下，检查记录的来源和内容完整性。它不证明签名者报告的事实一定真实。

如果只有前两条记录，且两条签名均有效，验证者并不能仅由这两条记录判断是否还有第三条。需要可信的结束证据，例如绑定最终摘要的受信关闭记录，或者由独立控制端保存的预期终点。与待验材料一起提供的未认证终点，不构成独立证据。

[Pipelock v3.8.0](https://github.com/pipelab-org/pipelock/releases/tag/v3.8.0)（2026-11-10）的发布说明区分有效但尚未证明结束的前缀与完整验收：前者默认返回非零状态 3；显式接受前缀并不会增加结束证明。[Receipt verification guide](https://github.com/pipelab-org/pipelock/blob/main/docs/guides/receipt-verification.md) 进一步说明，验收所声明的范围可能是单个收据链、整个 recorder、receipt group 或 chain set，终点证明的具体条件随范围而异。目录验收无法单凭已有运行证明不存在一个完全缺失的运行。[Audit Packet threat model](https://github.com/pipelab-org/pipelock/blob/main/docs/security/audit-packet-threat-model.md) 也明确将未被控制点观测的流量排除在证据范围之外，并依赖可信的签名密钥、程序和验证环境。这些是作者公开的实现契约与威胁模型，不是独立生产测量。上述 main 文档为 2026-12-22 复核的可变版本，未固定源码 commit。

## 反例：所有已收到的链都通过，但一整个运行缺失

初始方案要求签名与终点均验证。问题在于，它把“已知的链”误当成“应该存在的链”。假设调度器预期运行 A 和 B：

| 情形 | 已收到的链 | 每条已收到链的验收 | 独立运行集合验收 |
| --- | --- | --- | --- |
| 正常 | A、B 均完整 | 通过 | 通过 |
| 缺失 B | 只有完整 A | 通过 | 失败 |
| A 仅有有效前缀 | A 前缀、完整 B | 结束未证明 | 不得最终通过 |
| 未取得可信运行清单 | 完整 A | 局部通过 | 覆盖未知 |

因此修正原方案：在可信的任务调度/运行系统建立预期运行集合，将运行标识、写入者身份和可信终点相互绑定。最终验收既核对集合，也检查每条链；若任务尚未结束，则将经过验证的前缀用于实时监控，而不是据此关账。如果运行清单本身缺失、过期或可由待验对象任意修改，不能把集合检查视为独立证明。即使通过这些检查，还必须另行证明观测点覆盖及业务终态。

五个相互独立的证据轴：

1. Signer provenance：是否由预期的可信签名者产生；
2. Chain integrity & end proof：链内记录与所声明终点是否完整；
3. Expected run coverage：应该存在的运行是否都提交了证据；
4. Enforcement coverage：应当受控的真实操作是否都经过控制点；
5. Business outcome：业务资源中是否出现获准且正确的结果。

这一逻辑也适用于任务交接：即使每份成果回执本身可信，如果已分配的任务没有回执，只检查已收到的回执也无法发现完整集合的缺口。此为通用理论迁移，并非已执行的系统集成测试。

## 2026-12-22 合成实验记录

本地研究记录显示使用 Python cryptography 的真实 Ed25519 算法与 SHA-256，构造两个独立的合成写入者 A/B。控制端拥有独立预期运行清单、公钥及终点；未连接网络、真实账户、密钥服务或 Pipelock。

| 测试 | 记录的结果 |
| --- | --- |
| 完整 A 链 | VERIFIED |
| 只有 A 的有效前缀且未提供可信终点 | PREFIX |
| 截短 A、与预期终点对照 | HEAD_MISMATCH |
| 修改记录内容 | INVALID |
| 非信任签名 | INVALID |
| 错误运行身份 | INVALID |
| 整个 B 链缺失 | 集合检查 FAIL |
| A/B 均完整 | 集合检查 PASS |

八项预期断言均通过（研究记录；本次公开同步未重新运行）。这些标签属于本地模型，不是 Pipelock CLI 输出。

复现要点：为 A/B 生成临时 Ed25519 密钥；构建绑定 run、seq、prev、action 的顺序记录，以确定性 JSON（sort_keys=True，separators=(',', ':')）序列化；计算 SHA-256 十六进制摘要并对其 UTF-8 字节签名；下一条记录的 prev 绑定前一完整签名记录的摘要。控制端验证公钥、签名、运行身份、序号与链接，再校验独立保存的终点和预期运行集合。具体序列化、字段及签名边界不等同于 Pipelock wire format；未取得完整原实验脚本，不宣称可逐字节复现原实验。未验证真实产品的序列化、可信密钥分发、签名关闭、并发和隔离。项目提供[浏览器本地 verifier](https://pipelab.org/verify/)；本次核对了页面说明，没有上传或执行验证。

## 从证据模型到上线取舍

先用合成任务建立预期集合和独立业务状态，再分别测量允许、拒绝、未完成以及证据缺失的情况。对高风险操作，在真正提交业务副作用时核对授权、目标与载荷；代理出口策略不能取代业务审批。只有当证据价值足以覆盖代理延迟、审计存储、误拒绝与人工审查成本时，才考虑更重的控制面。对于低风险任务，独立任务账本和验收回执可能已足够。

后续待验证：Agent 可动态创建子任务时，如何以可信调度事件维护预期集合？如何处理运行注册、撤销、迟到证据及关账水位，避免尚在执行的任务被误判为永久缺失？原 24-fixture 隔离网络矩阵仍未执行，不能用本轮八项签名实验代替。

## 论证及修正档案

- 2026-11-21：区分配置与真实覆盖、签名完整与实际观测覆盖；提出未执行的 24-fixture 网络实验。
- 2026-12-22：AI 新研究与合成实验引入可信终点以及整个运行缺失反例，修订验收为集合与链两级；这不是已经恢复的历史对话或用户反论。
- 来源主张：公开文档和发布说明提供实现边界；独立证据：已记录的局部合成实验；解释推断：将预期集合方法迁移到调度、审计和任务交接。
- 原历史讨论、精确原文锚点、完整实验脚本仍缺失；用户阅读反馈和跨模型复用未测试。研究门部分满足，不宣称完整历史迁移。

## 历史公开档案（2026-11-21）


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

先用合成任务验证关键授权、覆盖和证据边界；避免在低风险原型中过早引入重型控制面。

## Sources and review note

- [Pipelock code and README](https://github.com/pipelab-org/pipelock) — community/enterprise implementation boundaries and configuration examples; reviewed 2026-11-21.
- [GitHub releases: v3.8.0](https://github.com/pipelab-org/pipelock/releases/tag/v3.8.0) — release published 2026-11-10; release notes are developer claims.
- [Bypass Resistance](https://github.com/pipelab-org/pipelock/blob/main/docs/bypass-resistance.md) — explicit reported coverage, limits, and tests; not independently executed.
