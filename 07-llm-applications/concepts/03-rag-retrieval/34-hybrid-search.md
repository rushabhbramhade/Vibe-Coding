# Hybrid Search

> **Learning path:** RAG and Retrieval Systems  
> **Level:** Beginner → Intermediate

## 1. Define

Hybrid search combines lexical keyword search with semantic vector search to find relevant documents.

## 2. What is it? (simple explanation)

Searching for an error code needs exact-term matching. Searching for “internet keeps disconnecting” needs semantic meaning. Hybrid search combines both strengths.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["User query"] --> B
    B["Keyword search such as BM25"] --> C
    C["Vector similarity search"] --> D
    D["Candidate rank fusion"] --> E
    E["Optional reranker"] --> F
    F["Final passages"]
```

## 4. How it works

1. Run lexical search over indexed text.
2. Run vector search over embeddings.
3. Combine candidate lists using a fusion method or calibrated scores.
4. Optionally rerank candidates.
5. Return top passages with metadata.

## 5. Why and where it is used

Enterprise RAG, technical documentation, e-commerce, code search and support systems.

## 6. Real-world understanding example

A search for “iPhone 15 battery swelling” needs exact product terms but could also benefit from a related document titled “battery expansion safety guidance”.

## 7. Technical example

Reciprocal Rank Fusion (RRF) combines rankings without requiring raw score scales to match. Weighted score fusion is another option but may need calibration.

## 8. Common mistakes and important notes

Combining search methods does not automatically improve relevance. Poor fusion, duplicates or bad metadata filters can reduce quality.

## 9. Interview quick check

**Q: Why combine BM25 and vectors?** Exact-term search and semantic search solve different matching problems. **Q: How fuse rankings?** RRF or calibrated scores.

## 10. Related concepts

[Retrieval-Augmented Generation (RAG)](09-retrieval-augmented-generation.md); [Vector Database](10-vector-database.md); [Document Ingestion and Chunking](31-document-chunking.md); [Embedding Models for Retrieval](32-embedding-models.md)

## 11. Further reading

- [www.elastic.co](https://www.elastic.co/what-is/hybrid-search)
- [arxiv.org](https://arxiv.org/abs/2009.02252)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
