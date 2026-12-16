# Exact and Semantic Caching

> **Learning path:** Evaluation and Production AI  
> **Level:** Beginner → Intermediate

## 1. Define

Caching stores reusable results so repeated requests avoid repeating the full computation. Semantic caching can reuse results for meaningfully similar queries, not only exact text matches.

## 2. What is it? (simple explanation)

A café keeps validated answers to common questions. Semantic caching can treat “What time do you close?” and “When are you open until?” as similar, provided the context and permissions match.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Incoming query"] --> B
    B["Exact cache lookup"] --> C
    C["Optional semantic similarity lookup"] --> D
    D["Freshness and permission checks"] --> E
    E["Return hit or call model"] --> F
    F["Store validated result with expiry/version"]
```

## 4. How it works

1. Choose what is safe to reuse.
2. Build cache keys using query and relevant context.
3. Check exact cache first.
4. Optionally compare query embeddings to cached prompts.
5. Check tenant, permission, freshness and source version.
6. Return a valid hit or call the model and save the result.

## 5. Why and where it is used

FAQs, repeated retrieval queries, embeddings, expensive model calls and stable workflow results.

## 6. Real-world understanding example

Many employees ask how to reset a password. A validated answer can be reused for the same policy version, but private account data must never cross users.

## 7. Technical example

Use TTLs and versioning. Scope keys by tenant/user/permissions where needed. Test semantic thresholds because similar wording can hide different intents.

## 8. Common mistakes and important notes

Cache hits can be stale or inappropriate. Similarity alone is unsafe for sensitive or consequential responses. Prevent cross-user data leakage.

## 9. Interview quick check

**Q: Exact vs semantic cache?** Exact matches a key; semantic matches by meaning. **Q: Risks?** Staleness, false similarity and privacy leakage.

## 10. Related concepts

[Chain of Thought (CoT)](15-chain-of-thought.md); [Reasoning Models](16-reasoning-models.md); [Hallucinations and Grounding](43-hallucination-grounding.md); [LLM Evaluation](44-llm-evaluation.md)

## 11. Further reading

- [redis.io](https://redis.io/docs/latest/develop/use/patterns/)
- [platform.openai.com](https://platform.openai.com/docs/guides/latency-optimization)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
