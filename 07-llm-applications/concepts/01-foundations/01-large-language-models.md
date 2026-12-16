# Large Language Models (LLMs)

> **Learning path:** AI Foundations and Model Architecture  
> **Level:** Beginner → Intermediate

## 1. Define

A Large Language Model is a neural network trained on large text datasets to model language. Many modern generative LLMs are trained to predict the next token and generate text one token at a time.

## 2. What is it? (simple explanation)

An LLM is an extremely capable autocomplete system. Given “All that glitters…”, it estimates what token is likely to come next, then repeats the process. It can write, explain, summarise and code, but a likely-sounding answer is not automatically true.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["User prompt and context"] --> B
    B["Tokenizer and token IDs"] --> C
    C["Token embeddings"] --> D
    D["Transformer layers"] --> E
    E["Next-token probability scores"] --> F
    F["Decoding and generated text"]
```

## 4. How it works

1. Convert text to token IDs.
2. Map IDs to vectors and process them through transformer layers.
3. Calculate scores for possible next tokens.
4. Choose a token using a decoding strategy.
5. Append it and repeat until a stop condition.

## 5. Why and where it is used

Chat assistants, coding tools, translation, document extraction, summarisation, question answering and agent planning.

## 6. Real-world understanding example

Like an autocomplete system trained on a very large library: it can continue an email or explain code, but it may still invent a detail.

## 7. Technical example

A model API receives a prompt and parameters such as an output-token limit. A production application may add retrieval, tools, validation and logging around the model.

## 8. Common mistakes and important notes

An LLM is not a live search engine or guaranteed fact database. A base next-token model is not automatically instruction-following; instruction tuning and evaluation matter.

## 9. Interview quick check

**Q: What is the common objective for decoder-only LLM pretraining?** Next-token prediction. **Q: Does a large model always perform better?** No; data quality, fit, cost and evaluation also matter.

## 10. Related concepts

[Tokenization](02-tokenization.md); [Vectorization](03-vectorization.md); [Attention Mechanism](04-attention.md); [Self-Supervised Learning](05-self-supervised-learning.md)

## 11. Further reading

- [arxiv.org](https://arxiv.org/abs/2005.14165)
- [huggingface.co](https://huggingface.co/learn/llm-course/chapter1/1)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
