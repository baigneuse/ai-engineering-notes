---
id: "event:2026-11-17-agent-framework-pypi-supply-chain-compromise"
title: "Microsoft agent-framework PyPI 投毒：.pth 在导入前执行与密钥暴露"
type: event
category: ["Safety / Governance","Infrastructure","Agent / Harness / Runtime"]
status: "Confirmed"
event_date: 2026-11-17
last_reviewed: 2026-11-23
source_urls:
  - "https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi"
related_ids:
  - "concept:sandbox"
  - "concept:agent-governance"
  - "concept:agent-runtime"
evidence_strength: "A — Primary / formal"
evidence_type: "Verified fact"
source_type: "Independent research"
---

# Microsoft agent-framework PyPI 投毒：.pth 在导入前执行与密钥暴露

> 事件日期：2026-11-17。此页保存相关证据与研究判断；来源声称的效果并非独立复现。

## 直接观察到的事件

Wiz Research 2026-11-17 记录 Microsoft PyPI `agent-framework` 的 1.26.1 和 1.26.2 恶意包发布：20:35 UTC 第一版，约21:08 第二版，约21:30 均被移除/隔离。Wiz 在次日更新初步根因与样本分析。其记录的最后安全旧版为1.26.0（此信息是事件时点口径，后续不要视作永久最新版）。

## 攻击机制与边界

恶意 wheel 利用 Python site-packages 中 `.pth` 的启动执行机制，在 Python 解释器启动时就执行窃取逻辑，即使未显式 import 该包。目标涉及 env/secrets、Azure、CI OIDC、GitHub 等。Wiz 推断 Microsoft ESRP 发布证书/私钥疑似被控制，但凭据如何泄露仍未查明；受影响下载安装数量不等于已确认受害人数。

## Why this matters

即使写的是“无风险 AI Agent”代码，依赖安装可绕过模型 prompt、安全分层与工具权限，直接在宿主/CI 权限域窃取密钥。**有 sandbox 不代表依赖供应链安全**；临时构建环境与凭据注入机制同样重要。

## Action gates

**Learn now / Try if applicable**：仅针对实际安装过这两个版本的环境进入 incident response：隔离/重建环境、撤销与轮换可接触凭据、核查 CI OIDC 和云端日志；不只是卸载恶意包。普通开发流程：锁定 hash 的依赖版本、CI 最小权限、安装审查、限制安装脚本联网与泄密能力、构建隔离。对未知最新版本不擅自推断安全状态。

## Evidence

Wiz 属直接观察者原始安全报告（高置信事件），并非微软官方完整溯源；root-cause 仍为初步推断。

- [Wiz direct forensic report, dated Nov 17, updated Nov 18](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi)
