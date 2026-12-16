# Key-Value (KV) Cache

> **Learning path:** Evaluation and Production AI  
> **Level:** Beginner → Intermediate

## 1. Define

A KV cache stores attention keys and values from already processed tokens so an autoregressive model can reuse them rather than recomputing them at each generation step.

## 2. What is it? (simple explanation)

When adding a sentence to a long document, you do not re-read and re-copy every earlier page. The cache keeps useful intermediate attention data for previously processed tokens.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Prompt tokens processed by layers"] --> B
    B["Keys and values computed"] --> C
    C["KV cache stores past K/V tensors"] --> D
    D["New token arrives"] --> E
    E["Reuse cached values and compute new token K/V"]
```

## 4. How it works

1. Process the prompt through the model.
2. Compute keys and values at each attention layer.
3. Store them in a cache.
4. For the next token, compute new K/V values.
5. Attend using cached previous values plus new values.
6. Update cache and continue.

## 5. Why and where it is used

Fast autoregressive inference, chat applications, long responses and high-throughput serving.

## 6. Real-world understanding example

A chatbot generates 100 tokens. With KV caching it reuses prior attention projections as it generates each new token.

## 7. Technical example

Cache memory grows with layers, batch size, sequence length, heads and head dimension. Multi-query or grouped-query attention can reduce cache use.

## 8. Common mistakes and important notes

KV cache speeds decoding but consumes memory. Long contexts and large batches create pressure. Cache reuse across requests requires strict isolation.

## 9. Interview quick check

**Q: What does the KV cache store?** Attention keys and values for past tokens. **Q: Why useful?** Avoids recomputing past-token projections during autoregressive generation.

## 10. Related concepts

[Chain of Thought (CoT)](15-chain-of-thought.md); [Reasoning Models](16-reasoning-models.md); [Hallucinations and Grounding](43-hallucination-grounding.md); [LLM Evaluation](44-llm-evaluation.md)

## 11. Further reading

- [huggingface.co](https://huggingface.co/docs/transformers/main/kv_cache)
- [arxiv.org](https://arxiv.org/abs/1911.02150)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
