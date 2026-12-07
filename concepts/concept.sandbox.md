---
id: "concept:sandbox"
title: "Sandbox"
type: concept
category: "Safety / Governance"
status: "Active"
last_reviewed: 2026-11-09
source_urls:
  - "https://openai.com/index/how-we-detect-frontier-model-misalignment/"
related_ids:
  - "event:2026-09-14-ai-safety-governance-framework-3"
  - "event:2026-10-29-openai-agent-monitoring"
  - "event:2026-11-04-openai-linux-vuln-pipeline"
evidence_status: "source-based research; claims not independently reproduced"
---

# Sandbox

> 公开选编。来源主张不代表独立验证；尚未执行的实验仍是研究方案。

## L0｜一句话

Sandbox 是给 Agent 的“安全实验室”：可以让它动手，但尽量别让错误直接伤到真实系统。

## L1｜说人话

如果 Agent 可以执行 shell、Python、浏览器、文件修改甚至访问内网，那么一次错误判断就不再只是“说错话”，而可能真的删文件、泄漏密钥或访问不该访问的服务。Sandbox 的作用就是把这些行为包在一个隔离环境里。

## L2｜专业定义

Sandbox 通常通过容器、虚拟机、微虚拟机或受限进程提供：

- filesystem 隔离；
- network policy；
- process / syscall 限制；
- resource quota；
- credential boundary；
- ephemeral environment；
- snapshot / rollback；
- execution audit。

## L3｜不是“有容器就安全”

真正的风险还包括：

- Sandbox escape；
- DNS / network covert channel；
- 从错误信息中泄漏敏感数据；
- 共享仓库或共享缓存形成跨任务通信；
- 工具本身权限过大。

## L4｜生产级做法

高风险工具通常需要：最小权限、网络白名单、临时凭证、分级审批、异常检测和自动暂停。

## L5｜关键判断

Sandbox 属于 Runtime 安全边界，不应被当成替代业务权限治理的万能层。就算代码运行环境完全隔离，如果 Agent 拥有合法但过大的业务系统权限，仍然可能造成损失。

## 参考资料

[OpenAI — How we detect frontier model misalignment](https://openai.com/index/how-we-detect-frontier-model-misalignment/)
