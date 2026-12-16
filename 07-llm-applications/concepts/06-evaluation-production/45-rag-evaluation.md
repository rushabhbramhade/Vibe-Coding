# RAG Evaluation

> **Learning path:** Evaluation and Production AI  
> **Level:** Beginner → Intermediate

## 1. Define

RAG evaluation measures both retrieval and generated-answer quality: whether the system finds the right evidence and whether the answer is relevant and supported by it.

## 2. What is it? (simple explanation)

An open-book exam can fail because a student gets the wrong pages or reads the right pages but answers incorrectly. RAG evaluation checks both stages.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Question and expected evidence"] --> B
    B["Retriever candidate set"] --> C
    C["Retrieval metrics"] --> D
    D["Generator with retrieved context"] --> E
    E["Answer support and quality metrics"] --> F
    F["Human review"]
```

## 4. How it works

1. Create questions with known relevant passages.
2. Measure whether retrieval finds those passages.
3. Measure ranking at useful cut-offs.
4. Generate answers from the retrieved context.
5. Evaluate correctness, relevance and support.
6. Use failure analysis to tune parsing, chunking, embeddings and prompts.

## 5. Why and where it is used

Knowledge-base assistants, enterprise search, policy bots and document Q&A.

## 6. Real-world understanding example

For 100 policy questions, mark the correct section. Check whether it appears in the top five results, then check whether the generated answer accurately reflects it.

## 7. Technical example

Retrieval metrics include Recall@k, Precision@k, MRR and nDCG. Answer metrics include correctness, relevance, faithfulness and citation support; calibrate automated measures with humans.

## 8. Common mistakes and important notes

A fluent answer can hide poor retrieval. A correct answer from model memory does not prove RAG works. Metrics need labelled evidence and domain context.

## 9. Interview quick check

**Q: Recall@k?** Fraction of relevant items found in top k. **Q: Faithfulness?** Whether the answer is supported by the supplied context.

## 10. Related concepts

[Chain of Thought (CoT)](15-chain-of-thought.md); [Reasoning Models](16-reasoning-models.md); [Hallucinations and Grounding](43-hallucination-grounding.md); [LLM Evaluation](44-llm-evaluation.md)

## 11. Further reading

- [arxiv.org](https://arxiv.org/abs/2309.15217)
- [docs.ragas.io](https://docs.ragas.io/)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
