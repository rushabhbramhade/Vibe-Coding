# Chain of Thought (CoT)

> **Learning path:** Evaluation and Production AI  
> **Level:** Beginner → Intermediate

## 1. Define

Chain-of-thought is a prompting or training approach that encourages intermediate steps for multi-step tasks. A written reasoning trace is not guaranteed to be correct or a faithful explanation of a model’s internal computation.

## 2. What is it? (simple explanation)

For a long calculation, writing intermediate steps can help people catch mistakes. A model can also break a task into smaller stages, then present a concise explanation and checked result.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Problem"] --> B
    B["Break into subproblems"] --> C
    C["Intermediate results or tool outputs"] --> D
    D["Final answer"] --> E
    E["Independent verification"]
```

## 4. How it works

1. Identify whether the task has dependent steps.
2. Break the task into smaller subproblems.
3. Solve with model steps or reliable tools.
4. Check calculations and assumptions.
5. Present the answer with a concise rationale and evidence.

## 5. Why and where it is used

Arithmetic, planning, coding, data analysis and multi-stage problem solving.

## 6. Real-world understanding example

To calculate 3 items at ₹120 each plus 5% tax, compute subtotal, tax and total. A calculator can verify the final ₹378.

## 7. Technical example

Prompt for a brief plan or structured intermediate fields where useful. Use calculators or code for exact arithmetic. Evaluate final correctness, not verbosity.

## 8. Common mistakes and important notes

More visible steps do not guarantee better reasoning. A plausible trace can still be wrong. Prefer concise user-facing rationales and independently verifiable evidence.

## 9. Interview quick check

**Q: Why use CoT?** It can help decompose multi-step tasks. **Q: Does a detailed trace prove correctness?** No; verify important results.

## 10. Related concepts

[Reasoning Models](16-reasoning-models.md); [Hallucinations and Grounding](43-hallucination-grounding.md); [LLM Evaluation](44-llm-evaluation.md); [RAG Evaluation](45-rag-evaluation.md)

## 11. Further reading

- [arxiv.org](https://arxiv.org/abs/2201.11903)
- [arxiv.org](https://arxiv.org/abs/2205.11916)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
