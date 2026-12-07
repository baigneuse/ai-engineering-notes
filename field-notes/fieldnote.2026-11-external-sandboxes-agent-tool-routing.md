---
id: "fieldnote:2026-11-external-sandboxes-agent-tool-routing"
title: "Field Note — External Sandbox：工具路由、网络白名单与宿主边界"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-11-23
source_urls:
  - "https://blog.primeradiant.com/external-sandboxes-for-coding-agents/"
  - "http://localhost"
  - "https://github.com/prime-radiant-inc/external-sandbox-v86"
  - "https://github.com/prime-radiant-inc/external-sandbox-container"
  - "https://github.com/prime-radiant-inc/external-sandbox-quicksand"
related_ids:
  - "concept:sandbox"
  - "concept:agent-runtime"
  - "concept:agent-governance"
  - "event:2026-11-17-agent-framework-pypi-supply-chain-compromise"
evidence_status: "research synthesis; local tests only where explicitly stated"
---

# Field Note — External Sandbox：工具路由、网络白名单与宿主边界

> 公开的技术研究记录。来源主张、可迁移方法、待执行实验及已执行实验的边界以正文为准。

## 研究对象 / Evidence

- 2026-11-17，Prime Radiant 的外部 sandbox 试验，作者公开比较 v86 WASM Linux、Apple Containers 与 Quicksand/QEMU；以统一 [localhost](http://localhost) API 让宿主侧 Agent 向隔离环境发送文件/命令相关请求，而非将整个 coding agent 运行在容器中。
- 原始实战记录：[External sandboxes for coding agents](https://blog.primeradiant.com/external-sandboxes-for-coding-agents/)
- 参考实现：[v86 backend](https://github.com/prime-radiant-inc/external-sandbox-v86)、[Apple Containers backend](https://github.com/prime-radiant-inc/external-sandbox-container)、[Quicksand backend](https://github.com/prime-radiant-inc/external-sandbox-quicksand)
- Related Portable IDs: `concept:sandbox`, `concept:agent-runtime`, `concept:agent-governance`, `event:2026-11-17-agent-framework-pypi-supply-chain-compromise`.

## 值得研究的架构 / Why it matters

关键分界为：Agent orchestration/tool selection 在宿主；非可信执行发生在独立 sandbox；通过 API 定义明确的 command/filesystem/network boundary。相比“提示词要求不要操作宿主”的软约束，独立运行域具备机制上的访问限制。将同一接口替换不同 backend 也使延迟、隔离、兼容性对比成为可实测问题。

## Reusable workflow

1. 选用含虚拟敏感文件与假的云密钥的测试仓库，不载入真实凭据。
2. 设置后端默认禁止出站网络，仅按 host + HTTP method 授权特定请求，记录允许/拒绝事件。
3. 将 Bash/terminal 工具操作通过本机 API 路由至 sandbox；再逐项枚举 Agent 所有文件读取、编辑、patch、subagent 与工具旁路路径。
4. 使用同一 suite 测四种 gates：允许读取工作区、拒绝访问宿主私有目录、拒绝不在白名单的外部网络、允许审批后固定目的地的合法请求。
5. 在 v86/Apple Containers/QEMU 上对比启动时间、端到端测试成功率、文件同步、日志与资源消耗。性能与安全必须独立评分。
6. 将失败用例录制为 regression cases；任何工具未被重定向时不能宣称 Agent 已隔离。

## Critical counterexample

文章明确揭示对 Claude Code 的 Bash redirect 不会自动覆盖原生 Read/Edit 工具：这些可能仍读写宿主。若只运行一个阻止 `rm` 的终端测试就宣布隔离成功，结论错误。与此相对，其他框架的全工具路由仍需逐调用核验。Agent 并不等于其 Bash 工具。

## Cost/quality and limits

v86 的浏览器 WASM 路线适合可移植演示，但系统调用、二进制兼容与存储会受约束；Apple Containers 依赖平台；QEMU VM 强隔离带来启动、镜像和资源开销。尚无跨硬件稳定的成本/延迟公开验证。公开仓库有实际代码/测试但 stars 很少，不能称为本周明星增长项目。

## Verdict

**Try now / Build into portfolio**：只做 1 个 agent、1 个虚拟仓库、2 个明确拒绝路径的可复现 sandbox acceptance test。优先证明 host Read/Edit 不能绕行，而不是再开发复杂可视化。证据等级：B（作者一手可检查工程记录，未独立执行/复测）。
