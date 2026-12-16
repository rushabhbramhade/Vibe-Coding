# Similarity Search, ANN and HNSW

> **Learning path:** RAG and Retrieval Systems  
> **Level:** Beginner → Intermediate

## 1. Define

Similarity search finds vectors close under a chosen distance. Approximate Nearest Neighbour methods trade exactness for speed. HNSW is a graph-based ANN indexing method.

## 2. What is it? (simple explanation)

Finding the nearest song by comparing your taste vector with every track is slow at huge scale. ANN uses an index to quickly find likely matches, sometimes trading perfect recall for speed.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Stored vectors"] --> B
    B["ANN index such as HNSW graph"] --> C
    C["Query vector"] --> D
    D["Search breadth parameters"] --> E
    E["Nearest candidates"] --> F
    F["Optional rerank"]
```

## 4. How it works

1. Choose a distance function such as cosine or Euclidean distance.
2. Build an index over stored vectors.
3. Search the index with a query vector.
4. Tune build and query parameters.
5. Measure recall against exact search and benchmark latency.

## 5. Why and where it is used

Large-scale semantic retrieval, recommendations, and image or audio similarity search.

## 6. Real-world understanding example

A music service uses an ANN index over millions of track embeddings to find similar tracks without scanning every vector for each query.

## 7. Technical example

HNSW uses layered proximity graphs to navigate toward nearby vectors. Quality and speed depend on graph and search parameters; benchmark on real workloads.

## 8. Common mistakes and important notes

ANN is approximate. More search effort can improve recall but increase latency. The metric must match the embedding and normalisation assumptions.

## 9. Interview quick check

**Q: Why use ANN?** Faster search at scale. **Q: Trade-off?** Speed and memory versus recall. **Q: What is HNSW?** A graph-based ANN index.

## 10. Related concepts

[Retrieval-Augmented Generation (RAG)](09-retrieval-augmented-generation.md); [Vector Database](10-vector-database.md); [Document Ingestion and Chunking](31-document-chunking.md); [Embedding Models for Retrieval](32-embedding-models.md)

## 11. Further reading

- [arxiv.org](https://arxiv.org/abs/1603.09320)
- [github.com](https://github.com/nmslib/hnswlib)
- [github.com](https://github.com/pgvector/pgvector)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
