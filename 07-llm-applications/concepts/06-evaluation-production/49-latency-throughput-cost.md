# Latency, Throughput and Cost Optimisation

> **Learning path:** Evaluation and Production AI  
> **Level:** Beginner → Intermediate

## 1. Define

Latency is the time a request takes. Throughput is work completed per unit time. Cost optimisation reduces compute, token and operational expense while preserving the required quality and reliability.

## 2. What is it? (simple explanation)

A restaurant wants to serve meals quickly without wasting ingredients. AI systems balance response speed, number of users served and cost without making results too poor.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Incoming request"] --> B
    B["Queue, prefill and generation timing"] --> C
    C["Token and usage tracking"] --> D
    D["Prompt/model/cache/batch optimisation"] --> E
    E["Quality-speed-cost benchmark"]
```

## 4. How it works

1. Measure baseline latency, throughput and cost.
2. Remove unnecessary prompt and retrieved context.
3. Use smaller models where quality is sufficient.
4. Cache reusable results safely.
5. Batch compatible requests and use efficient runtimes.
6. Stream output when it improves user experience.
7. Recheck quality after optimisation.

## 5. Why and where it is used

Customer-facing assistants, high-volume APIs, voice systems, real-time agents and cost-sensitive products.

## 6. Real-world understanding example

A support assistant sends simple FAQs to a small model, uses RAG when necessary and routes complex requests to a stronger model. It tracks resolution quality to validate the saving.

## 7. Technical example

Measure time-to-first-token, inter-token latency, total response time, tokens/sec, requests/sec and cost per successful task.

## 8. Common mistakes and important notes

The cheapest token price may not produce the cheapest successful task if retries or human corrections increase. Aggressive caching can leak or serve stale data.

## 9. Interview quick check

**Q: Latency vs throughput?** Time per request vs completed work per time. **Q: What guides optimisation?** Quality-adjusted cost and user experience.

## 10. Related concepts

[Chain of Thought (CoT)](15-chain-of-thought.md); [Reasoning Models](16-reasoning-models.md); [Hallucinations and Grounding](43-hallucination-grounding.md); [LLM Evaluation](44-llm-evaluation.md)

## 11. Further reading

- [docs.vllm.ai](https://docs.vllm.ai/)
- [platform.openai.com](https://platform.openai.com/docs/guides/latency-optimization)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
