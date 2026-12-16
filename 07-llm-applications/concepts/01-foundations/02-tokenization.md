# Tokenization

> **Learning path:** AI Foundations and Model Architecture  
> **Level:** Beginner → Intermediate

## 1. Define

Tokenization converts text into units called tokens and maps those tokens to numeric IDs using a model-specific vocabulary and algorithm.

## 2. What is it? (simple explanation)

A person sees a sentence as words. A model usually receives smaller pieces: whole words, parts of words, punctuation or other units. A rare word may be split into familiar pieces.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Raw text"] --> B
    B["Tokenizer rules and vocabulary"] --> C
    C["Token pieces"] --> D
    D["Integer token IDs"] --> E
    E["Model input"]
```

## 4. How it works

1. Receive text.
2. Split it into token pieces using the tokenizer vocabulary.
3. Map each piece to a token ID.
4. Pass IDs to the model; decode generated IDs back to text.

## 5. Why and where it is used

Training, inference, context-window planning, latency and token-based API cost.

## 6. Real-world understanding example

The word `unbelievable` may be one token for one tokenizer or several pieces for another. There is no universal split shared by every model.

## 7. Technical example

Use the tokenizer associated with the exact model when calculating token counts. Counting words is not a reliable way to estimate tokens.

## 8. Common mistakes and important notes

A token is not always a word or character. Token IDs are discrete labels, not semantic embeddings. Different models can tokenize the same sentence differently.

## 9. Interview quick check

**Q: Why use subword tokenization?** It balances vocabulary size with the ability to represent rare words. **Q: Why does it matter?** Context limits and many costs are token-based.

## 10. Related concepts

[Large Language Models (LLMs)](01-large-language-models.md); [Vectorization](03-vectorization.md); [Attention Mechanism](04-attention.md); [Self-Supervised Learning](05-self-supervised-learning.md)

## 11. Further reading

- [huggingface.co](https://huggingface.co/docs/transformers/main/tokenizer_summary)
- [platform.openai.com](https://platform.openai.com/tokenizer)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
