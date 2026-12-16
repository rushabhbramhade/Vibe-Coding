# Embedding Models for Retrieval

> **Learning path:** RAG and Retrieval Systems  
> **Level:** Beginner → Intermediate

## 1. Define

An embedding model maps text or other data into dense vectors designed for semantic similarity. In RAG, document chunks and user queries are embedded so they can be compared in a shared vector space.

## 2. What is it? (simple explanation)

The system needs to compare a question with passages that may use different words. An embedding model turns both into numerical fingerprints that can be compared.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Document chunks"] --> B
    B["Document embedding model"] --> C
    C["Stored vectors and metadata"] --> D
    D["Query embedding"] --> E
    E["Similarity search"] --> F
    F["Candidate passages"]
```

## 4. How it works

1. Choose a model that fits language, domain and use case.
2. Check whether it requires query/document prefixes or modes.
3. Embed each chunk and store it with metadata.
4. Embed the query with the compatible model.
5. Search using a suitable metric and index.
6. Evaluate relevance and recall on sample queries.

## 5. Why and where it is used

Semantic search, RAG, deduplication, recommendation, clustering and matching.

## 6. Real-world understanding example

A user asks “Can I get my money back?” and the indexed document says “refund eligibility”. Embeddings can connect the related concepts without exact word overlap.

## 7. Technical example

Keep model name/revision, vector dimensions, normalisation and distance metric as an index contract. Re-embedding may be required after changing models.

## 8. Common mistakes and important notes

A high-dimensional vector is not always better. General-purpose embeddings may underperform on specialist language. Do not mix unrelated model spaces.

## 9. Interview quick check

**Q: Why embed query and documents with compatible models?** They need a shared vector space. **Q: What to evaluate?** Recall, precision, language coverage, latency and domain fit.

## 10. Related concepts

[Retrieval-Augmented Generation (RAG)](09-retrieval-augmented-generation.md); [Vector Database](10-vector-database.md); [Document Ingestion and Chunking](31-document-chunking.md); [Similarity Search, ANN and HNSW](33-ann-hnsw.md)

## 11. Further reading

- [platform.openai.com](https://platform.openai.com/docs/guides/embeddings)
- [www.sbert.net](https://www.sbert.net/)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
