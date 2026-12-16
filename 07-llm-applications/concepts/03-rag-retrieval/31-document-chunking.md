# Document Ingestion and Chunking

> **Learning path:** RAG and Retrieval Systems  
> **Level:** Beginner → Intermediate

## 1. Define

Document ingestion brings source files into a searchable system. Chunking divides extracted content into smaller passages that can be embedded, retrieved and supplied to a model.

## 2. What is it? (simple explanation)

A textbook is hard to search as one giant block. Convert it into readable text, preserve chapter and page details, then split it into sensible sections so a question can find the relevant part.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["PDF / DOCX / HTML / database"] --> B
    B["Parser and optional OCR"] --> C
    C["Clean text and metadata"] --> D
    D["Structure-aware chunker"] --> E
    E["Passages with IDs and permissions"] --> F
    F["Search indexes"]
```

## 4. How it works

1. Load files from trusted sources.
2. Extract text, headings, tables and page numbers.
3. Clean repeated noise without removing meaning.
4. Split by document structure and target token size.
5. Use overlap only where it preserves context.
6. Attach source, version and permission metadata.
7. Quality-check before indexing.

## 5. Why and where it is used

RAG over manuals, reports, code repositories, legal documents and enterprise knowledge bases.

## 6. Real-world understanding example

A handbook warning followed by a dosage table should not be split blindly in the middle. A structure-aware chunker keeps the heading and relevant table together.

## 7. Technical example

Store document ID, chunk ID, page/section, version and access metadata. Measure chunk size with the target model tokenizer.

## 8. Common mistakes and important notes

There is no universal chunk size or overlap. Tiny chunks lose context; huge chunks reduce retrieval focus and use more tokens. Scanned PDFs and tables need special parsing.

## 9. Interview quick check

**Q: Why chunk for RAG?** To retrieve focused passages within search and context limits. **Q: How choose size?** Evaluate retrieval and answer quality on real questions.

## 10. Related concepts

[Retrieval-Augmented Generation (RAG)](09-retrieval-augmented-generation.md); [Vector Database](10-vector-database.md); [Embedding Models for Retrieval](32-embedding-models.md); [Similarity Search, ANN and HNSW](33-ann-hnsw.md)

## 11. Further reading

- [platform.openai.com](https://platform.openai.com/docs/guides/retrieval)
- [python.langchain.com](https://python.langchain.com/docs/concepts/text_splitters/)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
