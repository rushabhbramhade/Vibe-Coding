# Reranking

> **Learning path:** RAG and Retrieval Systems  
> **Level:** Beginner → Intermediate

## 1. Define

Reranking is a second retrieval stage that reorders an initial candidate set using a more detailed relevance score. Cross-encoders often score a query and passage together.

## 2. What is it? (simple explanation)

A search engine quickly returns 20 possible pages. A careful reviewer reads each beside the question and moves the most useful page to the top.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Query and corpus"] --> B
    B["Fast first-stage retrieval"] --> C
    C["Top candidate passages"] --> D
    D["Reranker scores query-passage pairs"] --> E
    E["Sorted final passages"]
```

## 4. How it works

1. Retrieve candidates using keyword, vector or hybrid search.
2. Pair the query with each candidate passage.
3. Run the reranking model.
4. Sort by relevance.
5. Keep only the best passages within the token budget.

## 5. Why and where it is used

High-quality RAG, enterprise search and support assistants where initial retrieval is noisy.

## 6. Real-world understanding example

A query about changing a billing address may retrieve pages about payments, invoices and profile settings. Reranking can place the exact address-change instructions first.

## 7. Technical example

Bi-encoders embed query and document separately for fast retrieval. Cross-encoders jointly process a query-passage pair and are more expensive, so they score a smaller candidate set.

## 8. Common mistakes and important notes

Reranking cannot recover a relevant document missing from the initial candidates. Scores are not automatically calibrated probabilities.

## 9. Interview quick check

**Q: Why not rerank the entire corpus?** Joint scoring is expensive. **Q: What is a cross-encoder?** A model that jointly processes the query and candidate text.

## 10. Related concepts

[Retrieval-Augmented Generation (RAG)](09-retrieval-augmented-generation.md); [Vector Database](10-vector-database.md); [Document Ingestion and Chunking](31-document-chunking.md); [Embedding Models for Retrieval](32-embedding-models.md)

## 11. Further reading

- [www.sbert.net](https://www.sbert.net/examples/applications/retrieve_rerank/README.html)
- [www.sbert.net](https://www.sbert.net/docs/cross_encoder/usage/overview.html)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
