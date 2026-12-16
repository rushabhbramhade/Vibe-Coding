# Context Window

> **Learning path:** AI Foundations and Model Architecture  
> **Level:** Beginner → Intermediate

## 1. Define

A context window is the amount of tokenized information a model can consider in a request or generation session, subject to model and API limits.

## 2. What is it? (simple explanation)

Think of a desk with limited space. Instructions, messages, retrieved documents and tool results all need room. If too much is placed on the desk, the application must select, shorten or summarise information.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Instructions and user message"] --> B
    B["Relevant history and memory"] --> C
    C["Retrieved documents and tool results"] --> D
    D["Context limit and output budget"] --> E
    E["Generated response"]
```

## 4. How it works

1. Collect only the information needed for the task.
2. Tokenize the combined input.
3. Check it against context and output limits.
4. Retrieve selectively, summarise or trim when necessary.
5. Generate within the remaining budget.

## 5. Why and where it is used

Long chats, RAG, coding assistants, document analysis, agents and cost/latency planning.

## 6. Real-world understanding example

For a 500-page textbook, retrieve the relevant chapter sections instead of sending every page with every question.

## 7. Technical example

Track input tokens and reserve output tokens. Leave room for tool results and intermediate agent turns. Use the model’s own tokenizer for estimates.

## 8. Common mistakes and important notes

A large context window does not guarantee the model will use every detail correctly. Context is not the same as long-term memory or training data.

## 9. Interview quick check

**Q: What consumes context?** Instructions, messages, retrieved text, tool results and output budget. **Q: How handle long documents?** Chunk, retrieve and summarise selectively.

## 10. Related concepts

[Large Language Models (LLMs)](01-large-language-models.md); [Tokenization](02-tokenization.md); [Vectorization](03-vectorization.md); [Attention Mechanism](04-attention.md)

## 11. Further reading

- [platform.openai.com](https://platform.openai.com/docs/guides/conversation-state)
- [huggingface.co](https://huggingface.co/docs/transformers/index)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
