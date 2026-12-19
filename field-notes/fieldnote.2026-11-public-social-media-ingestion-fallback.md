---
id: "fieldnote:2026-11-public-social-media-ingestion-fallback"
title: "Field Note — 公开视频采集与转写：TikHub Fallback、字幕/ASR 分层及 Provenance"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-19
source_urls:
  - "https://github.com/risingjerry/social-media-toolkit"
  - "https://github.com/TikHub/TikHub-API-Python-SDK"
  - "https://learn.microsoft.com/en-us/graph/delta-query-overview"
  - "https://developers.llamaindex.ai/python/examples/ingestion/document_management_pipeline/"
  - "https://github.com/run-llama/llama_index/blob/main/llama-index-core/llama_index/core/ingestion/pipeline.py"
  - "https://github.com/risingjerry/social-media-toolkit/blob/main/docs/architecture.md"
  - "https://www.w3.org/TR/media-frags/#naming-time"
related_ids:
  - "concept:agent-runtime"
  - "concept:context-engineering"
  - "concept:agent-evaluation"
  - "fieldnote:2026-11-eian-video-workflow"
  - "concept:rag"
evidence_status: "2026-12-19 public documentation reviewed; recorded Python synthetic assertions 7/7 and 2026-12-04 SQLite assertions 7/7; not rerun for publication; real media and platform integration untested"
---

# 从视频到可引用的知识：为什么有逐字稿还不够？

> 2026-12-19 阅读版修订。原研究 2026-11-17，增量索引研究 2026-12-04。这里保留独立技术分析、反例和已记录实验；历史资料缺口另行标示。

## 从素材获取到证据生产

想象一个长期研究库需要保存公开技术视频中的论证。只处理一条视频，手工复制字幕再总结可能已足够；几百条记录却会暴露来源不统一、分享 URL 不等于媒体文件、字幕缺失、引用难以复查的问题。最小需求不是让模型写出一段更漂亮的摘要，而是让后来的人能知道某个判断来自哪个片段。

获取、转写、引用定位是不同职责。一个能够取得媒体地址的工具，并不因此具备语音识别能力；一份可搜索的逐字稿，也不因此拥有可靠的时间锚点。

[Social Media Toolkit](https://github.com/risingjerry/social-media-toolkit) 提供一个公开、仍处 alpha 阶段的对照案例。复核其[架构说明](https://github.com/risingjerry/social-media-toolkit/blob/main/docs/architecture.md)和 README 后，需要修正旧档案中把字幕优先描述成统一路径的说法。项目作者当前描述两种模式：

- 普通可读文本：优先 GetNote，缺少可用文本再解析平台；抖音公开解析失败且配置授权凭证时可使用付费 TikHub 获取元数据与临时媒体地址；随后按平台取得正文或字幕，最后才尝试云端 ASR（自动语音识别）。
- YouTube 精确时间轴：独立的证据模式，按人工字幕、自动字幕、带时码 ASR 的顺序处理，不使用无法保证时码的 GetNote 文本。

SDK、CLI 和 MCP 共用核心编排及返回契约，并不是三个各有额外数据能力的实现。TikHub 只解决部分获取环节，不做转写。本地 Whisper 是可以另行研究的替换 adapter，不是项目现成功能。上述均为作者公开设计说明，非本研究实测；main 文档是可变引用，未固定 commit。

可读文本与证据是两种不同的产品。例如原音说的是“No increase”，若摘要误写为“有所提高”，回到源片段可能纠正结论。然而 ASR 也可能漏掉否定词，即使时间位置正确，文字仍可能不忠实。定位、文字忠实与覆盖率必须各自验收。

这类只读工具也可能产生费用或外部留存。作者文档指出 inspect 在配置 TikHub 时可能付费；普通文本路径使用 GetNote 时可能在外部账户保存 URL。授权应以实际供应商、费用、外部存储和数据传输为依据，而不是以命令名称判断。路线记录有助于事后审计，但不替代调用前的审批。

## 时间戳为什么会漂移？

一个自然假设是，只要保存 URL 与时间范围，就能永久定位原文。[W3C Media Fragments URI 1.0 §4.2.1](https://www.w3.org/TR/media-frags/#naming-time)（2012-09-25 Recommendation）定义媒体时间范围为包含起点、不包含终点的区间。这说明如何定位所指媒体，却不保证远程资源永远保持同一版本，也不保证任一平台播放器都实现该语法。

构造一个合成反例：

| 片段 | 媒体 A | 媒体 B（插入 5 秒） |
| --- | --- | --- |
| 新增开头 | 无 | 0–5 s |
| Intro | 0–10 s | 5–15 s |
| No increase | 10–20 s | 15–25 s |
| Conclusion | 20–30 s | 25–35 s |

旧引用 10–20 秒在 A 中指向 No increase；在 B 中则跨越 Intro 和 No increase。链接仍能访问并不证明引用仍准确。这是抽象的版本变化情境，不是对某个平台原地修改功能的实测。

因此不能把 source ID、media revision 和 transcript revision 混为一谈。第一个回答“这是哪个来源”，第二个回答“基于哪一版媒体”，第三个回答“使用哪一版转写”。媒体不变、字幕修正也可能改变论证；在有权获得媒体时可用字节摘要辅助版本判断，但重新编码会改变摘要，不能仅由 hash 不同认定语义被篡改。

引用契约应同时保存稳定来源身份、媒体版本证据、转写版本、时间范围、文本、处理路线及验证状态。无法取得充分版本证据时，应降级为待核查，而不是让模型猜测偏移量。

## 让证据库能够增量更新

2026-12-04 的研究已经分离 source ID 与处理 fingerprint。[LlamaIndex 文档管理示例](https://developers.llamaindex.ai/python/examples/ingestion/document_management_pipeline/)说明 ID 和内容摘要可用于避免重复处理；[Microsoft Graph delta query](https://learn.microsoft.com/en-us/graph/delta-query-overview)展示了游标追踪变化的机制。它们是跨场景参照，不是 Social Media Toolkit 已实现的完整功能。

对于有授权的来源，先确定版本，再暂存带时间的转写、验证覆盖与引用，最后更新当前可检索代次和游标。旧引用不能因为新版本发布而静默指向不同片段。发现版本变化时标记 stale，待获得旧版或独立确认重新定位后再更新。分页中断或暂时不可见不等于删除；权限撤销时必须停止检索和引用，即使内容 hash 不变，物理留存则依授权另行处理。

这一设计也适用于 PDF 页码、网页段落或代码行号。例如新版 PDF 在前面插入一页，原页码可能已经指向另一段话。稳定文档 ID、版本与局部锚点配套才有意义；此处是理论迁移，未测试实际 PDF。

下一步可尝试用文本匹配和时间对齐提出候选新锚点，再由独立验证确认。需要测试重复句子、片段删除、转写修正、旧媒体不可得和访问权限变化；相似度高不代表引用恢复成功。也没有必要为这一目标长期存储全部原始媒体或自动批量下载。

## 2026-12-19 实验与论证档案

记录中的实际实验使用 Python 标准库、合成时间片段数组和 SHA-256（对序列化数组取摘要），另设独立的 transcript revision。按区间重叠取整段文本，不是逐词或逐帧定位。以下为既有实验记录，公开同步未重跑。

| Fixture | 记录结果 |
| --- | --- |
| 原媒体 10–20 s | No increase |
| 新媒体仍使用旧区间（对照） | Intro No increase |
| 媒体版本不一致 | stale |
| 媒体相同但转写版本改变 | stale |
| 权限撤销 | blocked |
| 时间超出模拟时长 | invalid |
| 已知新范围 15–25 s 重建引用 | located |

7/7 项预期断言通过，包括识别故意构造的失败。校验顺序：访问资格 → 媒体与转写版本 → 合法时间范围 → 取得片段核对；无法通过时返回 blocked、stale、invalid 或 review。located 仅表示合成模型中定位符合预期，不证明识别准确或真实媒体权限检查成功。自动重定位、实际解码、平台接入、原 12 视频实验、跨模型知识复用均未执行。与 12-04 SQLite 实验分别计数。

论证演化：初始需求是将公开素材整理为可检索、有证据链的知识；旧研究重点是获取与转写解耦，12-04 扩展到增量索引；本轮以新构造的时间漂移反例修正“URL + 时间就足够”的模拟假设，而非声称这是历史用户反论。两种文本路线来自项目作者文档；版本锚点设计与合成反例属于新增研究分析。原始需求贡献与后续 AI 工程综合应区分，完整历史论证及精确锚点未取得；私人原文、身份及关联项目背景不进入公开档案。

公共来源：上述项目 README、架构说明与 W3C 标准于 2026-12-19 复核；历史 Graph 与 LlamaIndex 来源及原实验见下方档案。阅读门静态检查覆盖机制、反例、证据意义与后续问题；研究门部分满足，缺失历史原文及真实媒体验证。

---

# 历史研究档案（2026-11-17 / 2026-12-04，公开安全修订）

> 旧文的统一字幕优先路线及“inspect 不写入”措辞由上面的 2026-12-19 复核更正；旧判断仍保留为历史记录，不作为当前产品契约。私人项目和个人应用信息已删节。

> 已整理成可公开的技术研究笔记。厂商主张、试验方案和已完成的合成实验分开标注。

> 
Practical field-note backfill · 2026-11-17. 对照此前公开视频下载、登录凭证、原生字幕缺失和 ASR 衔接的工程难题，研究一个独立开源实现及 TikHub 官方 SDK。该 GitHub 项目自称 alpha，不能当成已通过本地验收的产品。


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

准备 12 个有公开授权的测试视频（四平台 × native caption / absent / low-volume），分别跑只读 metadata、媒体获取和逐段 ASR。保存每次 provider route、原始错误、audio preprocessing 与结果对齐。与独立的本地视频导入 / ASR 基线并排测：能否无需登录凭证拿到素材、错词率、未转出区间、总费用、每视频人工介入时间。只记录非敏感结构化结果，不自动获取私密或受限账户内容。

## Transferable value

- **Transferable：**adapter + route provenance + explicit fallback + schema version + quality/cost gate + partial-success reporting.
- **Tool-specific：**TikHub API 路径、GetNote、Volcengine ASR/TOS、CLI 参数、MCP v1 依赖版本。
- **Learn now：**source acquisition / transcription / evidence anchoring 的三层接口。
- **Try now：**用几条合法公开视频验证 TikHub 只负责获取、字幕优先、ASR 最后兜底。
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
- Learn now：增量同步与版本生命周期；Try now：先实现 SQLite manifest + fixture regression，再接真实授权来源；Skip：无需先购买向量库/ASR 或批量导入历史聊天。
- 关联 Retrieval-Augmented Generation (RAG)；Related Concept ID: concept:rag（既有 concept IDs 保留）；Field Note Portable ID: fieldnote:2026-11-public-social-media-ingestion-fallback。此增量是独立工程综合，不是原工具新增功能。

