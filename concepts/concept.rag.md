---
id: "concept:rag"
title: "Retrieval-Augmented Generation (RAG)"
type: concept
category: "Context / Memory / RAG"
status: "Active"
last_reviewed: 2026-12-04
source_urls:
  - "https://developers.llamaindex.ai/python/examples/ingestion/document_management_pipeline/"
  - "https://learn.microsoft.com/en-us/graph/delta-query-overview"
related_ids:
  - "fieldnote:2026-11-public-social-media-ingestion-fallback"
evidence_status: "source-based research; claims not independently reproduced"
---

# Retrieval-Augmented Generation (RAG)

> 公开选编。来源主张不代表独立验证；尚未执行的实验仍是研究方案。

## L0｜一句话

RAG 是：**先查资料，再让模型基于查到的资料回答。**

## L1｜说人话

模型参数里知道的东西可能过时、缺失或不适合存公司内部知识。RAG 把知识放在外部系统里，需要时再查出来，而不是要求模型把所有信息都“背下来”。

## L2｜标准链路

```txt
Documents / Data
→ Chunk / Index
→ Query
→ Retrieval
→ Ranking / Filtering
→ Context Assembly
→ LLM Generation
→ Citation / Evidence
```

## L3｜真正困难的地方

很多 RAG 项目不是“向量库选错了”，而是：

- chunk 切分破坏业务语义；
- 同义词和部门术语不同；
- 检索结果缺少权威性排序；
- 文档版本冲突；
- ACL 没有随检索继承；
- 找到了资料但模型错误引用；
- evaluation 只看主观“好像回答不错”。

## L4｜RAG 与 Agent

RAG 给 Agent 提供知识；Agent 还会进一步调用工具、修改系统、维护状态。所以 RAG 是 Context / Tool 体系的一部分，不等于 Agent 本身。

## L5｜从 Demo 到生产

生产级 RAG 需要 metadata、权限、版本、source provenance、freshness、reranking、groundedness eval 和失败降级，而不是只接 embedding + vector DB。

## 适合继续关联的主题

Context Engineering、Agent Memory、Evaluation、Data Governance。

## 2026-12-04 工程补充：索引更新不只是重新 embedding

稳定 source ID 与内容 hash 分离，fingerprint 还需包括切分/解析/embedding 版本；增量 batch 缺席不等于删除。生产索引需可验证的 active generation、cursor、ACL 与 tombstone；旧 chunk 不可检索与物理清除是两件事。详见 Field Note — 公开视频采集与转写：TikHub Fallback、字幕/ASR 分层及 Provenance（Related Field Note ID: fieldnote:2026-11-public-social-media-ingestion-fallback）。本地 SQLite 7/7 合成断言，仅验证事务/可见性，不是向量召回率测试。来源：[LlamaIndex document management](https://developers.llamaindex.ai/python/examples/ingestion/document_management_pipeline/)、[Microsoft Graph delta query](https://learn.microsoft.com/en-us/graph/delta-query-overview)。
