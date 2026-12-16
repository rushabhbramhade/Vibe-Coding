# Hallucinations and Grounding

> **Learning path:** Evaluation and Production AI  
> **Level:** Beginner → Intermediate

## 1. Define

A hallucination is an output presented as factual but false, unsupported or fabricated. Grounding connects an answer to trusted evidence such as retrieved documents or verified tool results.

## 2. What is it? (simple explanation)

A student can confidently answer despite not knowing a fact. A model can also produce plausible text. Grounding gives it evidence and checks that the answer is supported.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Question"] --> B
    B["Trusted retrieval or tool result"] --> C
    C["Evidence in context"] --> D
    D["Model drafts answer"] --> E
    E["Citation/support checks"] --> F
    F["Answer, uncertainty or abstention"]
```

## 4. How it works

1. Identify claims needing evidence.
2. Retrieve or query trusted sources.
3. Pass relevant evidence with metadata.
4. Ask the model to stay within the evidence.
5. Validate important claims and citations.
6. State when evidence is missing or conflicting.

## 5. Why and where it is used

Enterprise assistants, policy Q&A, research and sensitive domains where unsupported claims can cause harm.

## 6. Real-world understanding example

A company policy assistant retrieves the current leave policy and cites it. If the policy does not address the situation, it says so rather than inventing a rule.

## 7. Technical example

Use stable document IDs and page/section references. Evaluate whether each citation supports the claim, not simply whether a URL is present.

## 8. Common mistakes and important notes

A citation can be irrelevant. RAG does not eliminate hallucinations; source quality, retrieval and validation all matter.

## 9. Interview quick check

**Q: Why hallucinations?** A model generates likely outputs and can lack reliable evidence or make mistakes. **Q: Reduce risk?** Retrieval, tools, verification, constrained output and abstention.

## 10. Related concepts

[Chain of Thought (CoT)](15-chain-of-thought.md); [Reasoning Models](16-reasoning-models.md); [LLM Evaluation](44-llm-evaluation.md); [RAG Evaluation](45-rag-evaluation.md)

## 11. Further reading

- [platform.openai.com](https://platform.openai.com/docs/guides/retrieval)
- [arxiv.org](https://arxiv.org/abs/2309.15217)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
