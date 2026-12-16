# Embeddings

> **Learning path:** AI Foundations and Model Architecture  
> **Level:** Beginner → Intermediate

## 1. Define

An embedding is a dense numerical representation in which useful relationships between items are reflected in vector geometry. Text embeddings can represent words, sentences, passages or documents.

## 2. What is it? (simple explanation)

Imagine every sentence has a location on a huge map. Sentences about similar topics often appear near each other, helping software find related content even when the words are different.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Text or other item"] --> B
    B["Embedding model"] --> C
    C["Dense vector"] --> D
    D["Vector index or similarity calculation"] --> E
    E["Nearest related items"]
```

## 4. How it works

1. Prepare text or another input.
2. Pass it through a compatible embedding model.
3. Receive a dense vector.
4. Store it with the source and metadata.
5. Embed a query using the compatible model.
6. Compare vectors using a suitable distance or similarity measure.

## 5. Why and where it is used

Semantic search, RAG, recommendations, clustering, duplicate detection and matching support tickets.

## 6. Real-world understanding example

A user searches “my parcel has not arrived”. A document titled “delayed shipment policy” may still be retrieved because the meanings are related.

## 7. Technical example

Cosine similarity is `dot(a,b) / (norm(a) * norm(b))`. The score describes geometric similarity, not a probability that two texts mean the same thing.

## 8. Common mistakes and important notes

Embeddings are not human understanding. Antonyms can be close because they occur in similar contexts. Vectors from incompatible embedding models should not be compared as if they shared one space.

## 9. Interview quick check

**Q: Why use embeddings instead of keyword matching?** They can match related meanings despite wording differences. **Q: What must be consistent?** Embedding model/version and distance-metric assumptions.

## 10. Related concepts

[Large Language Models (LLMs)](01-large-language-models.md); [Tokenization](02-tokenization.md); [Vectorization](03-vectorization.md); [Attention Mechanism](04-attention.md)

## 11. Further reading

- [platform.openai.com](https://platform.openai.com/docs/guides/embeddings)
- [www.sbert.net](https://www.sbert.net/)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
