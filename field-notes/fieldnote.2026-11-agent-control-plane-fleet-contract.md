---
id: "fieldnote:2026-11-agent-control-plane-fleet-contract"
title: "Field Note — Agent Control Plane：声明式 Agent Fleet、身份边界与真实治理门"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-10
source_urls:
  - "https://github.com/agentctl-dev/source-code"
  - "https://agentctl.dev/"
  - "https://kubernetes.io/docs/concepts/architecture/controller/"
  - "https://a2a-protocol.org/latest/specification/"
  - "https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization"
  - "https://www.cncf.io/blog/2026/06/17/why-cloud-native-belongs-at-the-heart-of-agentic-ai-lessons-from-building-a-multi-agent-security-platform-on-kubernetes/"
  - "https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/"
  - "https://www.rfc-editor.org/rfc/rfc8693.html"
  - "https://modelcontextprotocol.io/docs/2025-11-25/tutorials/security/security_best_practices"
  - "https://github.com/spiffe/spire/blob/main/doc/spire_agent.md"
  - "https://pkg.go.dev/k8s.io/client-go@v0.37.3/tools/leaderelection"
  - "https://etcd.io/docs/v3.6/learning/api_guarantees/"
  - "https://www.openpolicyagent.org/docs/management-bundles"
  - "https://www.openpolicyagent.org/docs/management-status"
  - "https://www.openpolicyagent.org/docs/management-decision-logs"
related_ids:
  - "concept:agent-control-plane"
  - "concept:agent-governance"
  - "concept:agent-runtime"
  - "debate:agent-control-plane-standard"
  - "fieldnote:2026-11-orange-agent-soc-gitops-policy"
evidence_status: "source-based research; scoped synthetic experiments recorded, not rerun during sync"
---

# Field Note — Agent Control Plane：声明式 Agent Fleet、身份边界与真实治理门

> 公开工程研究笔记。不能将单一来源的实验/案例归因推广为独立生产结论。

> 
**历史复核 · ****2026-11-15**｜从 Kubernetes controller 官方文档、MCP Authorization、A2A Protocol 规范，与 agentctl 的公开 GitHub/网站抽取可迁移模式。**agentctl 是一个具体小型项目的公开设计案例，不是行业标准、规模化采用证据，也未独立安装/红队测试。**


## 1. Problem / 从一个 Agent 到多租户 fleet

单 Agent 的 runtime 负责 session、推理、工具调用；企业部署多个异构 Agent 时，身份、密钥、生命周期、工具授权、任务状态、成本、审批、审计和租户隔离成为跨 Agent 的公共问题。靠“把所有工具放一个万能入口”会扩大 blast radius；靠每个 Agent 自己管权限又难以统一追踪。

重点是区分 **declarative desired state / observed state**、交互协议与 policy enforcement：支持 MCP / A2A ≠ 默认拥有完整权限/费用/副作用治理。

## 2. Architecture / Contract-first + reconciliation

```txt
Desired specification (Agent CR / policy / model / tool declarations)
    -> controller reconciliation (desired vs observed)
    -> workload identities + namespaces + restricted workloads
    -> independent runtime implementing Agent Control Contract
       |-> direct LLM / MCP calls (authenticated per workload)
       |-> A2A tasks / events
    -> trace + audit + usage metering + lifecycle state
    -> human / deterministic approval + regression release gate
```

agentctl README 展示 `Agent` / `AgentFleet` 自定义资源、`contract/` 独立兼容契约、`agentd` 参考实现、基于身份的 mTLS 管理、MCP tool declarations、A2A gateway、KEDA 扩缩容。Kubernetes 的 controller 机制提供 desired/observed state 收敛思想；MCP Authorization 是 HTTP transport 层授权，不定义完整业务 policy；A2A 规范定义代理发现与 Task/状态/协作传输，不等于跨企业合规控制。

**最重要的设计分割：**Runtime-independent contract 可能减少框架锁定；但抽象只保证接口形状，不自动保证 session replay、撤销授权、费用硬上限、租户数据隔离、业务审批和真实副作用管理。

## 3. 权责与成本门 / Contract check

- **Identity：**Agent、用户、租户分别拥有稳定身份；跨 Agent delegation 不应悄悄扩大原授权。测试 cross-tenant denial、token audience / token rotation。
- **Tool authorization：**对 MCP 连接先做 scope / target / action 校验，再做写前审批与写后状态读回。默认没有证据就不能把“工具可调用”当“业务可操作”。
- **Lifecycle：**pause / resume / cancel / drain 应对正在进行的 task 有可验证语义，状态存储与 in-flight side effects 不能靠 UI 文案推断。
- **Trace and metering：**cost by (tenant, agent_id, task_id, model, tool) 与第三方供应商账单对账；明确 retries、cached tokens、denied actions 是否计费。
- **Budget：**agentctl 网站说明 token budget 在 harness 跟踪，**非 in-path broker hard-stop**；因此限额能力要实测超额时请求是否被真正阻断，不能把 config budget 等同费用安全阀。
- **Security：**mTLS + namespace / restricted pod 是基础约束；仍要测试外联、日志泄漏、错配 scope、共享存储和 backup/restore。

## 4. 低成本可复现实验（尚未执行）

不用先建 Kubernetes 集群。设计 `agent_manifest.json` + `policy.json` + 本地 mock router，覆盖三个异构 worker 与两个租户。保持同一接口契约，替换不同 worker 实现；用 12–20 个 fixture 测以下不变量：

1. 权限不足或跨租户工具调用被拒，拒绝发生在副作用之前；
2. 替换 runtime 后管理 API、日志字段与授权语义稳定；
3. cancel 后重试与重复提交不产生两次业务写入；长任务暂停后能正确恢复/显式失败；
4. 设额度后实测超额停止方式，区分 soft report 与 hard gate；
5. 每个成功任务有可追溯的 actor、target、approval、tool output 与费用；
6. 报告 task completion、authorized completion、false deny、policy bypass、latency、cost、recovery rate。

测试范围从 deterministic fixtures 起，不接企业凭证或真实 CRM/支付接口；审查后才考虑私有沙盒中部署 K8s。

## 5. Failure modes / 为什么产品图不等于成熟度

- 多种框架“能够接入”但语义不同：`pause` 不同于杀掉进程；A2A status 不等于业务事务状态。
- 身份代理链断裂：服务账号代替用户执行却没有可审计的 delegation claim。
- MCP 的 OAuth scope 过粗，无法表达具体对象/字段授权；须业务层 decision point。
- 计费仪表板无硬限制、漏记缓存与 retry；不能据此推断真实费用风险受控。
- 把 gateway 简单集中化可能产生单点故障、敏感信息聚集与额外锁定。
- **agentctl 项目公开存在 ≠ 企业已经规模化采用统一 Agent Control Plane，更不证明会出现唯一行业标准。** 其 README/网站特性是项目方声明；需要独立部署、兼容性和生产案例。

## 6. Transferable vs tool-specific

- **Transferable：**desired/observed reconciliation；独立 Agent capability contract；零信任身份边界；明确授权门；异构 trace 与任务生命周期；hard-budget 验证。
- **Tool-specific：**agentctl CRD 名、Rust operator、KEDA scaling、AAuth、Agent Control Contract 具体 schema、Helm charts；不能强制所有 Agent 产品套同一技术栈。

## 7. Practical value

- **Learn now：**区分 Runtime / Control Plane / MCP / A2A 与 policy enforcement，不把协议普及当治理落地。
- **Try now：**本地 3-agent/2-tenant mock fleet + policy/approval/replay 测试。
- **Portfolio asset：**一页 Agent Fleet Governance Architecture + 20 场景可重复跑的 policy suite，强调结果和风险指标。
- **Career relevance：**Enterprise AI Product、治理、AI 业务企划岗位的部署边界与供应商评估问题。
- **Skip：**没有真实需求前不搭生产 K8s Control Plane，不推演市场采用率或单一标准已经成立。

## Sources

- [agentctl official source / contract / claims](https://github.com/agentctl-dev/source-code)
- [agentctl project homepage](https://agentctl.dev/)
- [Kubernetes Controllers — reconciliation](https://kubernetes.io/docs/concepts/architecture/controller/)
- [A2A Protocol official specification](https://a2a-protocol.org/latest/specification/)
- [MCP Authorization specification](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)

Related Concept IDs: `concept:agent-control-plane; concept:agent-governance; concept:agent-runtime`. Related Debate IDs: `debate:agent-control-plane-standard`. Portable ID: `fieldnote:2026-11-agent-control-plane-fleet-contract`.

关联：Agent Control Plane；Will an Agent Control Plane become a standard enterprise layer?。

## 2026-11-17 独立实施者复核：Orange Innovation SOC

新添 Field Note — Orange Innovation：Agent SOC 的 Policy-as-Code、GitOps 与 Human-in-the-Loop。2026-06-17 CNCF 的工程师署名报告介绍仍在 rollout 的内部多 Agent 安全系统：独立 K8s Deployments、A2A + MCP、mTLS + Cilium NetworkPolicy、OPA/Kyverno 确定性审批、trace_id、Isolation Forest 预过滤、Mattermost HITL、Argo CD GitOps。

它提供不同于 agentctl 的真实组织实践线索，**但仍是实施者自述、未完成 rollout**，不能升格为跨厂商标准已普及或效果已经独立验证。可迁移的是 policy-as-code、identity、deterministic approval、trace、staged release；Falco、Cilium、K8s 是场景选型。若要主张标准成熟，仍需不同平台对 agent + actor + action + policy version + trace + budget + approval 的一致性互操作测试。

Related Field Note IDs: `fieldnote:2026-11-agent-control-plane-fleet-contract; fieldnote:2026-11-orange-agent-soc-gitops-policy`. Source: [Orange/CNCF, 2026-06-17](https://www.cncf.io/blog/2026/06/17/why-cloud-native-belongs-at-the-heart-of-agentic-ai-lessons-from-building-a-multi-agent-security-platform-on-kubernetes/).

## 2026-11-26 身份与业务委托的独立契约：Workload Identity × Token Exchange

**问题：** Agent A 代表某用户调用 Agent B，再通过 MCP 写入业务系统；如果只认证 A/B 的服务身份或转发同一用户 token，就可能失去真正的业务授权范围、操作者归因与撤权边界。mTLS 成功并不等于允许写某条客户记录。

**证据（2026-11-26 复核）：** SPIFFE 官方 [Concepts](https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/) 定义 workload ID、短寿命 SVID 和 trust bundle；IETF [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693.html)（2020-01，Standards Track，§1.1、§2、§4.1、§4.4、§5）提供 subject/actor token exchange、resource/audience/scope 与 delegation/impersonation 表达。两者是不同层的契约。MCP [Security Best Practices（2025-11-25 版本）](https://modelcontextprotocol.io/docs/2025-11-25/tutorials/security/security_best_practices) 要求拒绝 token passthrough、注意 confused deputy 与 scope 最小化。SPIRE [Agent documentation](https://github.com/spiffe/spire/blob/main/doc/spire_agent.md) 明确提醒 Delegated Identity API 的受信 delegate 可取得其 SPIRE Agent 范围内的其他 workload 身份，因此不能当作普通业务委托接口；其 Broker API 在所读 main 分支仍标 experimental，不主张正式发布版本或实际采用规模。

**可迁移架构（设计，非已部署）：**

```txt
User grant + tenant + intended action
  -> A workload authentication / attestation
  -> trusted token service: validate subject + current actor + requested target
  -> issue limited audience/scope/TTL credential when policy allows
  -> B independently authenticates workload and validates delegated grant
  -> tool gateway enforces record/operation/tenant + approval snapshot
  -> effect ledger + trace + reconciliation
```

为什么有效：身份、授权、业务审批与副作用证据分别由可确定验证的组件承担。可将下游权限设计为用户许可、调用方许可、资源策略的交集，拒绝模型自行生成的 scope/actor/tenant。RFC 8693 提供协议与 claims，不自动保证交集策略、撤销传播或审批绑定；token exchange 也不自动撤销已发出的 token。采用短 TTL + 关键写入前重新校验授权及撤销状态。SPIFFE 与 OAuth token exchange 的集成需由具体授权服务器/信任配置实现，不能假定开箱互通。

**质量、审批与成本门：** 用完全本地的 mock STS、A/B 两个服务、虚构订单表和两租户，设计 12 个测试 fixture：合法读取、合法批准写入、缺审批、审批后目标变更、跨租户、错误 audience、超 scope、过期 grant、撤权后重放、未知 actor、签发服务不可达、重复提交。预期未授权副作用为零；合法操作有可核 trace + effect receipt；撤权策略与延迟明确；重试不产生重复写。记录授权服务调用数、p95 增量延迟、签发频率、失败重试与人工复核成本，不为每个 read indiscriminately 增加昂贵审批。日志不存原始 token 或私钥。未执行实验、无性能实测。

**Failure modes / 工具边界：** 认证成功却业务授权缺失；服务账号替用户执行而抹去 actor；将身份 federation 当成租户数据互通授权；已签发 token 在撤权后仍有效；共享 delegate 过权；授权缓存污染；重复写入。SPIFFE/SPIRE 的 SVID、Workload API 和 attestation 是具体身份实现；OAuth token exchange 是标准协议；可信签发、最小权限、资源端验证、授权撤销、审批绑定与独立业务审计为跨框架原则。统一身份并不证明不同 Agent 平台共享业务治理语义。

**Practical value：** Learn now — 身份认证、业务 delegation 和 impersonation 的区别；Try now — 两租户 mock STS + 12 fixtures；Portfolio asset — Delegated Agent Authorization Conformance Lab（合成数据、测试报告）；Career relevance — 企业 AI 产品、FDE、数据权限治理；Skip — 小型单用户只读原型暂不部署 SPIRE/K8s 全套基础设施。

Portable ID 保持 `fieldnote:2026-11-agent-control-plane-fleet-contract`；Related Concept IDs: `concept:agent-control-plane; concept:agent-governance; concept:agent-runtime`；Related Debate ID: `debate:agent-control-plane-standard`。本次追加来源为既有研究对象的补充证据，不改变原始 Source URL，不新增重复事件。

## 2026-11-28 Fleet failover：Lease ≠ Fencing，防止旧执行者恢复后继续写入

**问题与证据。** Agent worker A 的租约到期后 B 接管；A 可能因进程暂停或网络延迟而恢复，继续发出已经准备好的业务写入。只检测 lease 或仅做 operation ID 去重，仍可能让旧 worker 首先占用尚未提交的 ID。Kubernetes client-go [v0.37.3 leader election](https://pkg.go.dev/k8s.io/client-go@v0.37.3/tools/leaderelection)（2026-11-25 发布，2026-11-28 复核）明确不保证 fencing；[etcd v3.6 API guarantees](https://etcd.io/docs/v3.6/learning/api_guarantees/) 说明 revision 单调递增、事务以及客户端在超时后可能无法判断提交结果。Kubernetes 选主与 etcd revision 是不同机制，不直接提供任意外部业务系统的原子 fencing。

**可迁移流程。** 每次接管时由可信协调者分配递增 epoch，资源端将当前有效 epoch 持久化；写入时在同一事务中校验 epoch、tenant、actor、approval/payload version 和 operation identity，再提交 effect 与 receipt。重复的同一操作返回已有结果；相同 ID 不同 payload 拒绝；不确定的远程结果进入 reconciliation。仅在 gateway 预查 epoch、随后异步发请求仍有 TOCTOU；外部系统无法参加原子校验时，要使用资源端条件写入、受控事务/outbox 或承认不能提供强 fencing。单纯记录最大已见 epoch 只能在资源观察到新 epoch 后拒绝旧者；本地实验采用资源端已原子更新的当前 epoch，而非这一较弱保证。

**已执行的 SQLite 合成实验（2026-11-28，不使用真实业务数据或付费 API）。** 内存数据库 lease(epoch) 初始 1；effects(op PRIMARY KEY, epoch, value)。顺序模拟 A 正常提交 a、接管后 epoch=2、旧 A 尝试 b、新 B 提交 b、重试 b、同 ID 改 payload、未签发 epoch=3 尝试 c。对比仅唯一 ID 去重与同事务 epoch 校验 + 去重（单连接顺序模拟，并非并发压力测试）。

| Fixture | 仅 ID 去重 | epoch + ID |
| --- | --- | --- |
| A 写 a | accepted | accepted |
| 接管后旧 A 写 b | accepted | stale |
| B 写 b | conflict | accepted |
| B 重试 b | conflict | duplicate |
| B 改 b payload | conflict | conflict |
| 未签发 epoch=3 写 c | accepted | stale |

实际最终状态：baseline = (a,1,approved A), (b,1,stale B), (c,3,unissued)；fenced = (a,1,approved A), (b,2,approved B)。6 项预期断言通过。复现伪代码：事务内读取当前 epoch；若不等于请求 epoch 则拒绝；按 op 查询已存在值，相同返回 duplicate、不同返回 conflict；否则 INSERT；接管由授权协调者更新 epoch。实验仅验证顺序状态机反例，未证明 SQLite 多连接并发安全或网络分区下真实系统的正确性；生产必须用适当的锁/隔离或原子条件更新，并防止 epoch 伪造、回滚及跨租户复用。

**验收与成本。** 每个资源的旧 epoch/未签发 epoch 写入为零；唯一 operation ID 且 payload hash 一致；接管后新 worker 可继续执行；已审批的具体 payload 不可在重试时更换；未知结果必须对账。扩展真实实验时记录接管时延、CAS 冲突率、队列积压、每次事务成本、超时重试、人工复核及不可逆副作用。失效模式：时钟漂移、进程暂停、租约提前释放、协调器恢复后 epoch 倒退、检查与写分离、只按 job 去重、外部 API 不支持条件写入。Kubernetes Lease/client-go 和 etcd revision 是具体实现；单调执行世代、资源端原子校验、幂等与对账是可迁移原则。

**Practical value：** Learn now — 分布式协调与业务正确性；Try now — 扩展上述 6 fixture 为双连接/进程、网络延迟及恢复演练；Portfolio asset — Fleet failover conformance suite；Career relevance — 企业 Agent runtime、控制层、AI 平台供应商验收；Skip — 无多实例业务写入需求前不必部署完整 etcd/Kubernetes。关联保持原有 Portable IDs: `fieldnote:2026-11-agent-control-plane-fleet-contract`、`debate:agent-control-plane-standard`、`concept:agent-control-plane`。来源如上；本地结果仅适用该合成实验。

## 2026-12-10 Policy freshness：签名有效不等于权限仍然有效

**问题与证据（官方文档复核，2026-12-10）。** 多 Agent fleet 分批更新授权策略，旧节点可能继续依据已被替换、但签名仍然有效的规则执行写入。OPA 的 [Bundles](https://www.openpolicyagent.org/docs/management-bundles) 采用最终一致的分发方式；新 bundle 验签失败时，原策略仍可继续生效。仅配置顶层 keys 不会强制拒绝无签名 bundle，远端 bundle 需要相应 signing 配置。[Status](https://www.openpolicyagent.org/docs/management-status) 分别报告实际激活版本、请求、下载、激活时间与错误；active_revision 是不透明标识而非单调序号。[Decision Logs](https://www.openpolicyagent.org/docs/management-decision-logs) 可记录决策 ID 和用于评估的 bundle revision。以上是官方文档中的机制，不是实时撤权或端到端业务写入一致性的保证；不据此断言特定版本发布日期。

**可迁移架构（研究设计，未部署）。** 发布方验证并签署不可变策略版本；可信控制层为每个 tenant/action 维护所需的单调 policy generation 与 digest 映射；worker 激活并报告实际版本；PDP 决策绑定 tenant、actor、action、payload digest、策略版本和有效期；资源侧在业务提交边界核对当前有效世代、审批及撤权状态，并产生独立 effect receipt。回滚旧内容也应分配新世代。签名验证内容来源与完整性，freshness 验证当前授权，资源端原子 precondition 防止决策和写入之间的竞态。三者不可替代。高风险新写入遇到权威状态缺失或过期证据时暂停；低风险读取的离线容忍应另行定义。仅靠状态推送、TTL 或网关检查不能保证即时撤权；不具备资源端原子条件时，应明确较弱的保证。

**已执行的 Python 标准库合成实验（canonical 记录，2026-12-10；本次同步未重跑）。** 虚构策略世代 1 允许写、2 撤销写、3 重新允许写，每个 fixture 使用独立 effects 列表。对照组只查本地策略及审批是否存在；严格组核对 freshness、权威世代、local/required/approval 一致性和撤权状态，并在模拟提交前重查世代。

| Fixture | 记录的结果 / effects |
| --- | --- |
| 当前策略与审批一致 | commit / 1 |
| 已撤权后仍使用旧策略 | block / 0 |
| 仅本地旧策略允许（对照） | commit / 1 |
| 新策略明确拒绝 | deny / 0 |
| 权威世代不可用 | block / 0 |
| freshness evidence 过期 | block / 0 |
| 新策略重新允许但审批属于旧世代 | block / 0 |
| 决策后、提交前世代变化 | block / 0 |
| 当前世代审批已撤销 | block / 0 |
| 新策略与新审批一致 | commit / 1 |

记录为 **10/10 预期断言通过**，其中对照故意产生一个违规 effect。核心复现逻辑：本地世代属于 {1,3} 且存在审批才允许继续；严格组额外要求 freshness 有效、required 存在、local = required = approval、未撤销；模拟世代变更后再次检查版本，满足才追加 effect。整数世代仅用于模拟，不是 OPA revision。该实验只验证顺序状态机反例，没有测试真实签名、OPA/Rego、网络分区、并发或强一致事务；提交时撤权状态原子检查、主体签名及资源端条件仍待验证。

**验收与迁移。** 以独立业务副作用而非 allow 日志为验收对象，关联 decision ID、observed revision、审批版本与 effect receipt。后续测试乱序状态、验签失败、策略回滚、控制层不可达、跨租户错配、并发撤权和提交原子性；记录 freshness SLO、传播延迟、false deny、授权服务可用性、p95 延迟与每次成功授权操作成本。日志应屏蔽敏感 payload。OPA bundle signing、Status、Rego 和日志格式属于工具特有实现；版本化发布、时效证据、风险分级 fail-closed、资源端条件写入和独立回执才是可迁移原则。下一步可在本地 fleet mock 扩展 Policy Rollout & Revocation Conformance Lab，不必预先部署完整集群。行业 Control Plane 标准化仍待跨平台互操作及生产证据。

Portable ID: `fieldnote:2026-11-agent-control-plane-fleet-contract`；Related Concept IDs: `concept:agent-control-plane; concept:agent-governance; concept:agent-runtime`；Related Debate ID: `debate:agent-control-plane-standard`。原始 Source URL 不变；新增三项官方文档来源如上。
