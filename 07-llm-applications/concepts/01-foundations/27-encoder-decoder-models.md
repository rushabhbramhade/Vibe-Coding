# Encoder, Decoder and Encoder–Decoder Models

> **Learning path:** AI Foundations and Model Architecture  
> **Level:** Beginner → Intermediate

## 1. Define

An encoder transforms an input sequence into contextual representations. A decoder generates an output sequence. An encoder–decoder architecture combines them, often using cross-attention from decoder to encoder outputs.

## 2. What is it? (simple explanation)

An encoder is like a reader who studies a document. A decoder is like a writer who produces an answer. An encoder–decoder system reads the source and then writes a related output.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Encoder-only: full input context to representations"] --> B
    B["Decoder-only: causal context to next token"] --> C
    C["Encoder-decoder: encode source"] --> D
    D["Decoder cross-attends to encoded source"] --> E
    E["Generated target sequence"]
```

## 4. How it works

1. Encoder-only models build input representations.
2. Decoder-only models predict left-to-right using causal masking.
3. Encoder–decoder models encode the source, then generate while attending to the encoded information.

## 5. Why and where it is used

Classification and embeddings, open-ended generation, translation, summarisation and sequence-to-sequence tasks.

## 6. Real-world understanding example

For translation, an encoder reads “Good morning” and a decoder generates “Buenos días” using the source representation.

## 7. Technical example

BERT is a familiar encoder-only family, GPT-style models are decoder-only, and T5 is an encoder–decoder family. Individual model designs can vary.

## 8. Common mistakes and important notes

Encoder does not mean old or weak. Decoder does not mean that the model only converts IDs back to text. Choose architecture based on the task.

## 9. Interview quick check

**Q: Which is naturally suited to autoregressive next-token generation?** Decoder-only. **Q: A classic source-to-target architecture?** Encoder–decoder.

## 10. Related concepts

[Large Language Models (LLMs)](01-large-language-models.md); [Tokenization](02-tokenization.md); [Vectorization](03-vectorization.md); [Attention Mechanism](04-attention.md)

## 11. Further reading

- [arxiv.org](https://arxiv.org/abs/1810.04805)
- [arxiv.org](https://arxiv.org/abs/1910.10683)
- [arxiv.org](https://arxiv.org/abs/2005.14165)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
