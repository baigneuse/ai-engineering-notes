---
id: "fieldnote:2026-11-fast-anything-hot-function-rust-verified-port"
title: "Field Note — fast-anything：热点函数 Rust 移植与可逆回放验证"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-11-23
source_urls:
  - "https://github.com/EL4CTEO/fast-anything"
related_ids:
  - "concept:agent-evaluation"
  - "concept:evidence-sufficiency"
  - "concept:ai-finops"
  - "fieldnote:2026-11-curl-rust-rewrites-maintenance-gap"
evidence_status: "research synthesis; local tests only where explicitly stated"
---

# Field Note — fast-anything：热点函数 Rust 移植与可逆回放验证

> 公开的技术研究记录。来源主张、可迁移方法、待执行实验及已执行实验的边界以正文为准。

## Source and current state

- Primary [GitHub EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything); Nov 23 snapshot: ~1.8k Stars, 107 Forks, 56 commits, 3 open issues, 2 PRs. Example code, CI, Rust code, installable npm/cargo and MCP/skill adapter are public; exact 7-day star delta unknown, downloads/real adoption not independently measured.
- Related Portable IDs: `concept:agent-evaluation`, `concept:evidence-sufficiency`, `concept:ai-finops`; connected note `fieldnote:2026-11-curl-rust-rewrites-maintenance-gap`.

## Transferable technique

不是一键将任何软件“翻译成 Rust”。将项目真实 workload/profile 排序、识别 **hot functions** → 记录原程序对同样输入的真实调用（作者最多500）→ AI 仅移植局部、建立 FFI → replay + edge cases 作 oracle → release build benchmark → 达标才 enable、否则 revert。核心高价值为 reversible optimization 与 differential testing 的组合，而非 Rust 本身。

## Reproducible review checklist

1. 用真实但匿名/合成工作负载采集 baseline，以 **端到端** 延迟 p50/p95、内存、吞吐及构建成本排名，排除 I/O 阻塞导致的伪热点。
2. 对可迁移的纯函数采集原实现输入/输出，记录非 ASCII、NaN、+/- infinity、negative zero、溢出及数据结构边缘行为；若原实现本身不正确，replay 只能保留旧 bug。
3. 检查数据格式、浮点 tolerance、错误类型、跨平台 ABI 与 FFI 包装的额外开销，不要仅测 Rust 函数内部速度。
4. 自动测原/新实现差异；任何差异都阻止开关切换。生产用 canary + kill switch + latency/correctness telemetry。
5. 多次交错原版/新版权衡编译、热身/缓存与 workload drift；只有全应用收益为正且维护成本合理才上线。
6. 审查 tool dependencies、可执行安装脚本与 CI 凭据；不能直接在携带真实云凭据的宿主运行不熟悉的自动重写链。

## Claim vs proof

README 声称一个 Python 模糊去重案例 4.91s→42ms（约116×）及 C++ 案例 2.7×，是作者硬件和具体 demo workload；未验证第三方复现。性能不能外推到所有 BI、Agent 或 web apps，尤其数值容错和 FFI 边界复杂时。仓库 1.8k Stars/107 Forks 显示关注，但并非用户长期采用证据。

## Novelty & counterpoint

Profile guided PGO 和差分测试都是老技术。真正值得研究的是将这些实践通过 Agent + CLI 封装成 `scan → port → verify → enable/disable → bench → report`，让局部优化有独立判定、回滚，而不是 AI 建议了就直接重构。与本周 Daniel Stenberg 对整个 curl Rust 重写的质疑构成非常好的对照：正确路线通常是**先定位收益和测试，而不是最大代码产量**。

## Verdict

**Learn now / Try on a suitable bottleneck / Build portfolio**：对 Python 数据清洗（非隐私示例）或 JS 计算热点复现一个函数优化，保留 baseline、replay cases、自动 diff、回滚测试和完整成本。
