# Decoding, Temperature and Top-p

> **Learning path:** Evaluation and Production AI  
> **Level:** Beginner → Intermediate

## 1. Define

Decoding selects output tokens from a model probability distribution. Temperature changes distribution sharpness; top-p restricts sampling to a set of likely tokens whose cumulative probability reaches a threshold.

## 2. What is it? (simple explanation)

Imagine choosing the next word from suggestions. Low temperature favours the most likely options. Higher temperature spreads probability more. Top-p keeps a likely group containing most of the probability mass.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Next-token logits"] --> B
    B["Temperature scaling"] --> C
    C["Top-k or top-p filtering"] --> D
    D["Greedy choice or sampling"] --> E
    E["Append token and repeat"]
```

## 4. How it works

1. Calculate next-token logits.
2. Apply temperature before softmax.
3. Optionally filter candidates with top-p or top-k.
4. Select a token by greedy decoding or sampling.
5. Repeat until generation stops.

## 5. Why and where it is used

Balancing consistency and variation in chat, creative writing, extraction and code generation.

## 6. Real-world understanding example

Invoice-number extraction normally needs repeatable output; brainstorming slogans may benefit from more variety. Settings should be evaluated for the task.

## 7. Technical example

Temperature near zero usually reduces sampling randomness; top-p is nucleus sampling. API implementations may differ in supported parameters.

## 8. Common mistakes and important notes

Higher temperature does not make a model smarter or more accurate. Low temperature does not guarantee truth. Some APIs ignore or restrict settings.

## 9. Interview quick check

**Q: What does temperature affect?** Probability distribution sharpness for sampling. **Q: When use less randomness?** Repeatable extraction/classification tasks, if supported by the API.

## 10. Related concepts

[Chain of Thought (CoT)](15-chain-of-thought.md); [Reasoning Models](16-reasoning-models.md); [Hallucinations and Grounding](43-hallucination-grounding.md); [LLM Evaluation](44-llm-evaluation.md)

## 11. Further reading

- [huggingface.co](https://huggingface.co/docs/transformers/main/generation_strategies)
- [platform.openai.com](https://platform.openai.com/docs/api-reference/responses)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
