# Retrieval-Augmented Generation (RAG)

> **Learning path:** RAG and Retrieval Systems  
> **Level:** Beginner → Intermediate

## 1. Define

RAG retrieves relevant external information at question time and supplies it to a generative model so the answer can use that evidence.

## 2. What is it? (simple explanation)

It is like an open-book exam: instead of expecting someone to remember every company policy, give them the relevant pages before asking the question.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Approved source documents"] --> B
    B["Parse, clean and chunk"] --> C
    C["Embeddings and search index"] --> D
    D["User query and retrieval"] --> E
    E["Relevant evidence in prompt"] --> F
    F["LLM answer with references"]
```

## 4. How it works

1. Ingest approved documents and extract text.
2. Split into chunks and preserve metadata.
3. Create embeddings and index the chunks.
4. Retrieve relevant passages when a question arrives.
5. Optionally rerank the candidates.
6. Send question and evidence to the model.
7. Generate an answer and show sources.

## 5. Why and where it is used

Private or changing knowledge bases, policies, manuals, product catalogues, support documentation and enterprise Q&A.

## 6. Real-world understanding example

An employee asks how many days they have to submit travel expenses. RAG retrieves the current policy section and the assistant answers with that page as its source.

## 7. Technical example

Keep document ID, title, page, version and permission metadata for each chunk. Separate offline ingestion from online retrieval and generation.

## 8. Common mistakes and important notes

RAG does not guarantee correctness. Poor parsing, chunking, retrieval or stale documents can still cause a wrong answer. Enforce access permissions before retrieval.

## 9. Interview quick check

**Q: Main RAG stages?** Ingestion, indexing, retrieval, context construction and generation. **Q: Why not fine-tune?** RAG is generally better for frequently changing factual knowledge and source citations.

## 10. Related concepts

[Vector Database](10-vector-database.md); [Document Ingestion and Chunking](31-document-chunking.md); [Embedding Models for Retrieval](32-embedding-models.md); [Similarity Search, ANN and HNSW](33-ann-hnsw.md)

## 11. Further reading

- [platform.openai.com](https://platform.openai.com/docs/guides/retrieval)
- [arxiv.org](https://arxiv.org/abs/2005.11401)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
