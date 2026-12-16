# Positional Encoding

> **Learning path:** AI Foundations and Model Architecture  
> **Level:** Beginner → Intermediate

## 1. Define

Positional encoding or position information tells a sequence model where tokens occur and can represent relative distance. Transformers need it because attention alone does not inherently encode token order.

## 2. What is it? (simple explanation)

“Dog bites man” and “man bites dog” contain the same words but differ in meaning. Position information gives the model clues about word order.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Token embeddings"] --> B
    B["Position representation or position-dependent transform"] --> C
    C["Combined token-position information"] --> D
    D["Transformer attention"] --> E
    E["Contextual outputs"]
```

## 4. How it works

1. Assign or calculate position information.
2. Combine it with token representations or apply it in attention.
3. Let attention use content and position relationships.
4. Use a method that fits the model’s sequence-length requirements.

## 5. Why and where it is used

Language, audio, time-series and vision transformers; especially important for order and long-context behaviour.

## 6. Real-world understanding example

A recipe saying “add salt before boiling” differs from “boil before adding salt”. The order changes the procedure.

## 7. Technical example

The original Transformer used sinusoidal positions. Other models use learned positions or relative methods such as rotary position embeddings (RoPE).

## 8. Common mistakes and important notes

Not every model uses the original sinusoidal method. Extending context length can require more than changing a configuration value.

## 9. Interview quick check

**Q: Why does a Transformer need position information?** Self-attention alone does not encode sequence order. **Q: Name methods.** Sinusoidal, learned absolute, relative and rotary positions.

## 10. Related concepts

[Large Language Models (LLMs)](01-large-language-models.md); [Tokenization](02-tokenization.md); [Vectorization](03-vectorization.md); [Attention Mechanism](04-attention.md)

## 11. Further reading

- [arxiv.org](https://arxiv.org/abs/1706.03762)
- [arxiv.org](https://arxiv.org/abs/2104.09864)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
