# LLM Evaluation

> **Learning path:** Evaluation and Production AI  
> **Level:** Beginner → Intermediate

## 1. Define

LLM evaluation measures whether a model or AI application performs its intended tasks reliably, safely and efficiently using test cases, metrics and human review where needed.

## 2. What is it? (simple explanation)

You would not hire someone after seeing one good answer. You give them different tasks and check accuracy, consistency and judgement. AI needs repeatable tests too.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Use case and success criteria"] --> B
    B["Representative evaluation dataset"] --> C
    C["Run model or app versions"] --> D
    D["Automated metrics and human review"] --> E
    E["Error analysis and regression tests"] --> F
    F["Release decision"]
```

## 4. How it works

1. Define the user task and success criteria.
2. Build a representative dataset with edge cases.
3. Choose task-appropriate metrics.
4. Run tests against candidate versions.
5. Review errors by language, class and risk.
6. Save important failures as regression tests.
7. Monitor after deployment.

## 5. Why and where it is used

Model selection, prompt changes, fine-tuning, RAG, agents, extraction and production monitoring.

## 6. Real-world understanding example

For a ticket classifier, measure precision, recall and F1 per category. For a customer assistant, also check factuality, citations, helpfulness, refusal quality and latency.

## 7. Technical example

Version the dataset and record model, prompt and retrieval settings. For subjective tasks, use a rubric and multiple reviewers; model-based graders need human calibration.

## 8. Common mistakes and important notes

An aggregate score can hide rare high-risk failures. Benchmark scores do not guarantee production performance. Avoid tuning on the held-out test set.

## 9. Interview quick check

**Q: Why not accuracy only?** Quality includes relevance, safety, cost, latency and robustness. **Q: What is a regression test?** A saved case that catches a previously fixed behaviour breaking.

## 10. Related concepts

[Chain of Thought (CoT)](15-chain-of-thought.md); [Reasoning Models](16-reasoning-models.md); [Hallucinations and Grounding](43-hallucination-grounding.md); [RAG Evaluation](45-rag-evaluation.md)

## 11. Further reading

- [platform.openai.com](https://platform.openai.com/docs/guides/evals)
- [github.com](https://github.com/EleutherAI/lm-evaluation-harness)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
