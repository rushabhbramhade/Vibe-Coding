# Small Language Models (SLMs)

> **Learning path:** Model Training and Optimization  
> **Level:** Beginner → Intermediate

## 1. Define

An SLM is a comparatively compact language model designed to provide useful capabilities with lower compute, memory, latency or deployment cost. There is no universal parameter-count boundary for the term.

## 2. What is it? (simple explanation)

A large general model is like a central library. A small model is like a compact specialist handbook: it may not know everything, but it can be cheaper and faster for a narrow job.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Narrow task and data"] --> B
    B["Compact pretrained model"] --> C
    C["Optional fine-tuning or distillation"] --> D
    D["Local / edge / low-cost runtime"] --> E
    E["Task-specific evaluation"]
```

## 4. How it works

1. Define a narrow task and quality target.
2. Select a compact model.
3. Adapt it with curated data if necessary.
4. Optimise it for target hardware.
5. Evaluate whether quality is sufficient.
6. Route complex cases to a stronger model when appropriate.

## 5. Why and where it is used

On-device assistants, classification, extraction, offline use, low-cost internal tools and high-volume simple requests.

## 6. Real-world understanding example

A retailer uses a small model to label feedback as delivery, product or payment related; complex questions are routed to a stronger model or person.

## 7. Technical example

A production system can route simple queries to an SLM first and escalate uncertain or high-risk cases. Validate confidence thresholds and fallback behaviour.

## 8. Common mistakes and important notes

The 3M–300M parameter range in the source notes is not a formal definition. Many models described as small are larger. Small does not automatically mean accurate, secure or private.

## 9. Interview quick check

**Q: When choose an SLM?** When a narrow task meets quality targets with lower cost, latency or deployment needs.

## 10. Related concepts

[Fine-Tuning](07-fine-tuning.md); [Reinforcement Learning and Human Feedback](14-reinforcement-learning.md); [Knowledge Distillation](19-knowledge-distillation.md); [Quantization](20-quantization.md)

## 11. Further reading

- [huggingface.co](https://huggingface.co/blog/smollm)
- [arxiv.org](https://arxiv.org/abs/2402.00838)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
