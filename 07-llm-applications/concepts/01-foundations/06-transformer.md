# Transformer Architecture

> **Learning path:** AI Foundations and Model Architecture  
> **Level:** Beginner → Intermediate

## 1. Define

A Transformer is a neural-network architecture built around attention and feed-forward layers. It processes token representations through stacked blocks and underpins many modern LLMs.

## 2. What is it? (simple explanation)

Imagine every word in a sentence can collect useful information from other words, then pass the improved representation through several processing stages. Stacking these stages helps the model learn complex relationships.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Token IDs and embeddings"] --> B
    B["Position information"] --> C
    C["Repeated attention + feed-forward blocks"] --> D
    D["Residual connections and normalisation"] --> E
    E["Output head"]
```

## 4. How it works

1. Tokenize input and map tokens to vectors.
2. Add or apply position information.
3. Use attention to mix information across positions.
4. Apply feed-forward transformations.
5. Use residual paths and normalisation.
6. Repeat blocks and produce predictions.

## 5. Why and where it is used

Text generation, translation, summarisation, image models, speech, multimodal processing and code assistants.

## 6. Real-world understanding example

In “The dog chased the ball because it was moving”, attention layers can connect `it` to relevant earlier context.

## 7. Technical example

A decoder-only Transformer block commonly includes causal self-attention, an MLP/feed-forward network, residual connections and normalisation. Exact variants differ.

## 8. Common mistakes and important notes

A Transformer is an architecture, not a training objective or a product. Not every Transformer is an LLM. Attention is only one component.

## 9. Interview quick check

**Q: What are common Transformer block components?** Attention, feed-forward network, residual connections and normalisation. **Q: Why causal masking?** To stop a position from using future tokens during next-token training.

## 10. Related concepts

[Large Language Models (LLMs)](01-large-language-models.md); [Tokenization](02-tokenization.md); [Vectorization](03-vectorization.md); [Attention Mechanism](04-attention.md)

## 11. Further reading

- [arxiv.org](https://arxiv.org/abs/1706.03762)
- [huggingface.co](https://huggingface.co/docs/transformers/index)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
