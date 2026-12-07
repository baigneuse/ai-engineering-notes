---
id: "fieldnote:2026-12-datasette-agent-apps"
title: "Field Note — Simon Willison：从临时数据问答到可复用的受控分析应用"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-07
source_urls:
  - "https://github.com/datasette/datasette-apps"
  - "https://simonwillison.net/2026/Dec/"
  - "https://agent.datasette.io/"
related_ids:
  - "concept:agent-governance"
  - "concept:agent-evaluation"
evidence_status: "research synthesis; distinguish reported local tests from unexecuted proposals"
---

# Field Note — Simon Willison：从临时数据问答到可复用的受控分析应用

> 工程实践公开版：来源行为、作者主张、可复现实验设计和已执行的本地验证应分别对待。本文不代表生产级部署与独立基准复现。

## Evidence B — author demos and inspectable source

12/1–6 Datasette Advent：导入 CSV、自动图表、关系编辑、浏览器 WASM、12/5 SQLite Agent 分析与图表注释、12/6 基于 pelican sightings 数据制作 custom dashboard。[https://simonwillison.net/2026/Dec/](https://simonwillison.net/2026/Dec/) ; [https://agent.datasette.io/](https://agent.datasette.io/) 。Agent 初次发布5/21，非本周新产品。插件快照39 stars、2 forks、133 commits、1 issue、2 PR，关注度不高而实现有方法价值。未独立运行。

## Architecture

HTML/JS app 源码 + app_revisions 持久化；iframe sandbox + CSP 默认限制外网；postMessage bridge 到 app-scoped SQL/stored-query endpoint，继承当前 actor 权限与 allow-list；URL fragment 保存视图状态，JSON manifest 声明可链接页面，agent 按权限读源与编辑。Python plugin 外部 app 不受同样 HTML sandbox 约束。错误/CSP/查询日志回传。不是简单 NL2SQL，而是将一次性的分析成果变成可修订、可链接、可复用的轻量业务界面。

## Reproduce / QC

公开CSV导入→检查类型/行数/唯一键→设计真实问题与标准SQL→agent 查询并作图→将验证过的查询固化→生成 HTML/JS app→检查聚合口径、空数据、行权限、跨域访问、错误日志、版本回滚；同一问题改用不同用户身份测试。成本：开发快但需管理数据模型、查询权限、模型调用与 app 生命周期，作者未提供完整耗时/费用对照。失败：错聚合、抽样偏差、SQL超时、外链泄露、过度授权、误把外部Python app视为同样隔离。Try now using public data / Build reusable asset。Related Concept IDs: concept:agent-governance; concept:agent-evaluation.
