# Vector Database

> **Learning path:** RAG and Retrieval Systems  
> **Level:** Beginner → Intermediate

## 1. Define

A vector database stores vector representations and supports similarity search, often alongside metadata filtering and source identifiers.

## 2. What is it? (simple explanation)

Imagine a library catalogue that organises books not only by title but also by a numerical representation of topic. A question can find related books even if it uses different words.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Items and metadata"] --> B
    B["Embedding model"] --> C
    C["Vector store and index"] --> D
    D["Query vector and filters"] --> E
    E["Nearest candidates"] --> F
    F["Fetch original source"]
```

## 4. How it works

1. Create embeddings for items.
2. Store each vector with an ID and metadata.
3. Build or update the similarity index.
4. Embed the incoming query.
5. Search nearest vectors with any required filters.
6. Fetch source content and return it to the application.

## 5. Why and where it is used

RAG, semantic search, recommendations, image similarity, deduplication and retrieval over large collections.

## 6. Real-world understanding example

A support organisation embeds its help articles. A customer asks about delayed delivery and the system finds articles with related meaning.

## 7. Technical example

Options include dedicated vector databases or PostgreSQL with pgvector. Save tenant, language, document version and access-scope metadata alongside vectors.

## 8. Common mistakes and important notes

A vector database does not create good embeddings automatically. Similarity can return related but irrelevant content. Metadata filtering and access control matter.

## 9. Interview quick check

**Q: What does a vector database store?** Vectors, IDs and often metadata. **Q: Why store metadata?** To trace results, filter, fetch the source and enforce permissions.

## 10. Related concepts

[Retrieval-Augmented Generation (RAG)](09-retrieval-augmented-generation.md); [Document Ingestion and Chunking](31-document-chunking.md); [Embedding Models for Retrieval](32-embedding-models.md); [Similarity Search, ANN and HNSW](33-ann-hnsw.md)

## 11. Further reading

- [github.com](https://github.com/pgvector/pgvector)
- [qdrant.tech](https://qdrant.tech/documentation/)
- [docs.pinecone.io](https://docs.pinecone.io/)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
