# Attention Mechanism

> **Learning path:** AI Foundations and Model Architecture  
> **Level:** Beginner → Intermediate

## 1. Define

Attention calculates how much information one token representation should take from other token representations. In self-attention, queries, keys and values are created from the same sequence.

## 2. What is it? (simple explanation)

When reading “I deposited money at the bank”, nearby words help you understand which meaning of bank is intended. Attention is a mathematical mechanism that allows a model to weight information from different tokens.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Token representations"] --> B
    B["Query / Key / Value projections"] --> C
    C["Query-key relevance scores"] --> D
    D["Softmax attention weights"] --> E
    E["Weighted values and output projection"]
```

## 4. How it works

1. Create Q, K and V vectors.
2. Compare queries with keys to calculate scores.
3. Scale and optionally mask the scores.
4. Apply softmax to get weights.
5. Combine value vectors using those weights.
6. Pass the result to the next layer.

## 5. Why and where it is used

Language understanding, reference resolution, sequence modelling, machine translation, vision and multimodal systems.

## 6. Real-world understanding example

In `tasty apple` and `Apple revenue`, the surrounding words help represent the fruit or company sense. Attention contributes to this context-sensitive processing.

## 7. Technical example

Scaled dot-product attention is commonly expressed as `softmax(QKᵀ / √d_k)V`. Multi-head attention runs several attention operations in parallel.

## 8. Common mistakes and important notes

Attention weights are not a complete explanation of a model’s reasoning. Attention is not literally human focus. Full attention can be expensive for long sequences.

## 9. Interview quick check

**Q: What are Q, K and V?** Query, Key and Value. **Q: Why scale by √d_k?** To control score magnitude and help keep softmax gradients stable.

## 10. Related concepts

[Large Language Models (LLMs)](01-large-language-models.md); [Tokenization](02-tokenization.md); [Vectorization](03-vectorization.md); [Self-Supervised Learning](05-self-supervised-learning.md)

## 11. Further reading

- [arxiv.org](https://arxiv.org/abs/1706.03762)
- [jalammar.github.io](https://jalammar.github.io/illustrated-transformer/)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
