---
id: "fieldnote:2026-11-public-social-media-ingestion-fallback"
title: "Field Note — 公开视频采集与转写：TikHub Fallback、字幕/ASR 分层及 Provenance"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-04
source_urls:
  - "https://github.com/risingjerry/social-media-toolkit"
  - "https://github.com/TikHub/TikHub-API-Python-SDK"
  - "https://learn.microsoft.com/en-us/graph/delta-query-overview"
  - "https://developers.llamaindex.ai/python/examples/ingestion/document_management_pipeline/"
  - "https://github.com/run-llama/llama_index/blob/main/llama-index-core/llama_index/core/ingestion/pipeline.py"
related_ids:
  - "concept:agent-runtime"
  - "concept:context-engineering"
  - "concept:agent-evaluation"
  - "fieldnote:2026-11-eian-video-workflow"
  - "concept:rag"
evidence_status: "research synthesis; experiments clearly scoped in article"
---

# Field Note — 公开视频采集与转写：TikHub Fallback、字幕/ASR 分层及 Provenance

> 已整理成可公开的技术研究笔记。厂商主张、试验方案和已完成的合成实验分开标注。

> 
Practical field-note backfill · 2026-11-17. 对照此前公开视频下载、登录凭证、原生字幕缺失和 ASR 衔接的工程难题，研究一个独立开源实现及 TikHub 官方 SDK。该 GitHub 项目自称 alpha，不能当成已通过本地验收的产品；也不将其混同为个人 douyinmind Fork 的已实现功能。


## Problem / 真正的困难是 Source Acquisition，不只是转写模型

许多视频处理工作流首先被分享 URL 解析、登录态、反爬、媒体 CDN 临时地址和没有字幕卡住。媒体拉下来之后，还需要转码/响度、识别、分段时间戳、证据回链；用一个 Agent Prompt 无法替代这些工程前提。

## Architecture / 独立项目展示的可审计路径

```txt
Public share URL
 -> normalize ID / metadata (inspect; no persistent download)
 -> prefer available native text / subtitle with source timecodes
 -> public platform parser (free)
 -> optional TikHub fallback ONLY if Douyin parser fails and key authorized
    -> temporary CDN media URL (not transcription)
 -> when still no text: ASR route (Volcengine in this implementation)
 -> canonical PostBundle + provenance(routes, warnings, schema_version)
 -> optional explicit downloads / MD, SRT, JSON output
 -> downstream summary / search / topic mining (separate consumer)
```

项目提供 Python SDK、CLI 和 MCP Server，共用同一 orchestration/result contract。TikHub 官方 SDK 提供公共平台结构化数据 API 与 Python 同步/异步客户端；它解决部分元数据/获取问题，**不是 Whisper 或 ASR**。项目明确没有本地 Whisper fallback、浏览器/cookie 采集、OCR 或 LLM 文本改写。

## Why it works / 关键解耦

- **Provider-neutral contract：**以原始平台 URL、标准化 ID、media manifest、content、timed segments、provider provenance 保存同一个对象；换数据获取供应商不会逼下游全部重写。
- **Fallback 只在必要时调用：**先试廉价的公开解析 / 自带字幕，再走付费 TikHub 或 ASR；避免将昂贵服务变成默认路径。
- **时间轴是证据：**可直接检索的文字与有起止时间戳的 transcript 不同；没有时码的结果不能标成已精确锚定视频片段。
- **明确副作用：**inspect 不下载、不写入；text 可能产生付费调用；download 需要明确输出目录；能避免自动化随意保存大量媒体文件。
- **Secrets 与短链：**密钥用环境/secret store，临时 CDN URL 不应长期持久化当可靠源地址。

## Quality, cost & approval gates

- **Fetch：**合法公开 URL、平台服务条款/版权、状态码、有效期、媒体时长与 MIME 检查；私密内容和需要绕过访问控制的来源不纳入。
- **Transcription：**先做 native subtitle coverage 检查；对低音量、重叠发言、噪声样本记录未识别区间和 confidence/人工复核。不把语义总结当逐字稿。
- **Sampling：**按有字幕/无字幕、短/长片、中文/日文、失败路径分层抽样，做 segment-level WER/CER 与 timestamps alignment。
- **Cost gate：**每个 URL 设最大付费解析调用数、ASR 总音频分钟与重试预算；超上限确定性停止并显式输出 partial result。
- **Storage：**持久化仅保存用户明确选择的产物；版权媒体、原始 transcript 与结构化摘要设置不同生命周期。
- **Approval：**外部付费服务、批量下载及公开发布提炼结果均由用户明确启用。

## Failure modes and design choices

- URL 解析正常而下载失败（CDN 过期、403、地区差异）；需重新取得媒体链接，不能永久缓存短链。
- 音轨很小或静音段被 VAD 跳过；可在测试路径做响度归一化、动态范围处理，但不能假设降噪必然提高 ASR 准确率。
- ASR 虚构词、时间码错位、字幕语言不匹配；必须保留原始媒体定位与人工校验接口。
- 多平台 schema 漂移、依赖 API 收费和限制变化；使用 adapter contract tests 与错误码分类。
- 该开源项目目前是 alpha，描述中超过 2 小时到 5 小时需另走云对象存储的长音频路径，超过 5 小时直接拒绝；这些都是版本限制，不是技术普遍上限。
- 依赖第三方云 ASR 有隐私/跨境传输合规问题；本地 Whisper 可作为另一个可选 adapter 方案，但**不是该仓库既有实现**。

## Reproducible pilot (not yet run)

准备 12 个有公开授权的测试视频（四平台 × native caption / absent / low-volume），分别跑只读 metadata、媒体获取和逐段 ASR。保存每次 provider route、原始错误、audio preprocessing 与结果对齐。与现有 douyinmind Fork 的本地视频导入 / ASR 路径并排测：能否无需登录凭证拿到素材、错词率、未转出区间、总费用、每视频人工介入时间。只记录非敏感结构化结果，不自动获取私密或受限账户内容。

## Transferable and personal value

- **Transferable：**adapter + route provenance + explicit fallback + schema version + quality/cost gate + partial-success reporting.
- **Tool-specific：**TikHub API 路径、GetNote、Volcengine ASR/TOS、CLI 参数、MCP v1 依赖版本。
- **Learn now：**source acquisition / transcription / evidence anchoring 的三层接口。
- **Try now：**用几条合法公开视频验证 TikHub 只负责获取、字幕优先、ASR 最后兜底。
- **Portfolio asset：**Video-to-Evidence Pipeline：可回链逐段引用的 ingest + transcript + provenance。
- **Career relevance：**Agent connector / API integration、数据质量与可审计的多供应商 AI 工作流。
- **Skip：**暂不做全平台爬虫、批量评论采集、复杂登录态接管与超大媒体存储。

## Sources & portability

- [social-media-toolkit GitHub README · checked 2026-11-17](https://github.com/risingjerry/social-media-toolkit) — alpha, README/architecture claims; not independently tested.
- [TikHub official Python SDK](https://github.com/TikHub/TikHub-API-Python-SDK) — vendor implementation and API scope, not ASR evidence.

Related Concept IDs: `concept:agent-runtime; concept:context-engineering; concept:agent-evaluation`

Related Field Note IDs: `fieldnote:2026-11-eian-video-workflow` (related media pipeline, distinct objective)

Portable ID: `fieldnote:2026-11-public-social-media-ingestion-fallback`

## 2026-12-04 复核与增量索引：Source Identity × Version × Cursor

原始 [Social Media Toolkit README](https://github.com/risingjerry/social-media-toolkit) 仍明确 alpha 与版本化 PostBundle。重要成本边界补正：inspect 不启动媒体下载/GetNote/ASR，但免费 Douyin 解析失败且已配置 TikHub key 时，会自动走付费 fallback；“只读”不能等同于“免费”。应在 adapter 外层独立检查付费准入，不能仅依赖工具名。未安装、未请求真实视频。

### Problem / Workflow

历史视频采集方法只解决首次取得证据。要把它扩展成长期可更新的证据库（也适用于已获授权的个人 RAG），必须避免每次全量重做、部分采集失败被误认为删除、旧切片污染召回。

[Microsoft Graph delta query](https://learn.microsoft.com/en-us/graph/delta-query-overview)（文档更新 2025-04-30）明确重复变化、延迟与 410 重同步风险；[LlamaIndex document management](https://developers.llamaindex.ai/python/examples/ingestion/document_management_pipeline/) 说明稳定文档 ID 与 hash 去重。[LlamaIndex pipeline.py main](https://github.com/run-llama/llama_index/blob/main/llama-index-core/llama_index/core/ingestion/pipeline.py) 的 _handle_upserts 可先删除旧引用；UPSERTS_AND_DELETE 意图删除本次输入缺失的文档。该模式不能直接用于部分增量批；也不能从源码推断跨 docstore/vector store 的原子保证。main 为可变引用，未固定 commit 或运行框架。

```txt
Approved source adapter -> scoped change feed + cursor
 -> stable source ID + raw evidence / provenance
 -> fingerprint(content + parser/chunker/model/config version)
 -> stage new segments + validate citation spans, ACL and coverage
 -> commit active generation pointer + cursor (atomic where possible)
 -> retrieval filters active generation + current ACL
 -> tombstone / reconciliation / authorized physical purge
```

- 为什么有效：身份与内容 hash 分离，原文相同但切分规则变更仍可重建；临时 URL 不作为身份。对增量 batch，缺席不等于删除；只有明确 tombstone 或完整且有权威范围的快照才能触发删除判定。跨存储时先 stage，再发布 manifest，失败可保留旧版本；必须做孤儿清理和对账，不能假设向量库与 SQL 一起提交。
- 质量门：检查时间戳、来源回链、chunk coverage、版本唯一性、重复回放、旧版不可召回；source 权限变化即使正文未变也需更新授权元数据。成本门：同 fingerprint 跳过重算；仅重新处理受影响来源；新 ASR/embedding 费用先预估再准入。审批门：只处理已授权来源；删除原文、使用付费 API 或外部发布分别授权；访问撤销后立即停止检索，物理清理另行验收。
- 失败模式：分页中断、cursor 过期、源暂时不可见、晚到/乱序更新、向量成功但 manifest 失败、旧版本被引用、权限元数据变化、逻辑删除仍留存原始字节。重同步必须在独立 staging 范围验证完整性，禁止以不完整扫描结果批量删除。

### 本地实际微实验（Python + SQLite，2026-12-04）

合成 A=alpha\|beta、B=gamma，使用 docs(id,fingerprint,version,active)、chunks(id,version,text)、cursor(n)，fingerprint=SHA256(pipeline_version + NUL + body)，以 SQL JOIN active generation 检索；单事务更新 chunks、docs 与 cursor。无真实媒体、网络、embedding 或付费 API。

| Fixture | 实际结果 |
| --- | --- |
| 初始快照 A、B | 3 个有效 chunk |
| 同一批重复回放 | 版本及结果不变 |
| 仅 A 改为 alpha\|corrected | B 保留、旧 A beta 不可见 |
| 仅 pipeline v1→v2 | A 产生第 3 代 |
| 模拟异常发生于 cursor 更新前 | rollback；旧 generation 与 cursor=3 保留 |
| B 显式 tombstone | B 不可召回 |
| 检查 B 历史 chunk | 仍有 1 条；逻辑删除不等于物理清除 |

7/7 断言通过。对照风险：将只含 A 的增量集当完整快照会错误删 B（逻辑反例，未在 LlamaIndex 实测）。本实验只证明单 SQLite 事务与可见性筛选；未覆盖真实 vector store、跨库事务、ACL 竞争、乱序事件、物理 purge、语义切分质量及召回率。源版本顺序必须另行保证；测试 cursor 为模拟整数而非 Graph opaque token。

### Transfer / Value

- Tool-specific：Graph deltaLink/410、LlamaIndex docstore strategy、Social Media Toolkit PostBundle 与 TikHub fallback。
- Transferable：source ID、version-aware fingerprint、delta vs snapshot、stage→publish pointer、checkpoint、tombstone 与物理清理区分。
- Learn now：增量同步与版本生命周期；Try now：先实现 SQLite manifest + fixture regression，再接真实授权来源；Portfolio asset：Incremental Evidence Index Acceptance Lab；Career relevance：RAG 数据管道、数据产品、连接器治理；Skip：无需先购买向量库/ASR 或批量导入历史聊天。
- 关联 Retrieval-Augmented Generation (RAG)；Related Concept ID: concept:rag（既有 concept IDs 保留）；Field Note Portable ID: fieldnote:2026-11-public-social-media-ingestion-fallback。此增量是独立工程综合，不是原工具新增功能或个人项目现状。
