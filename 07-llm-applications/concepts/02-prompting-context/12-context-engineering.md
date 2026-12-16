# Context Engineering

> **Learning path:** Prompting and Context Engineering  
> **Level:** Beginner → Intermediate

## 1. Define

Context engineering is the systematic design of all information supplied to a model at each step: instructions, selected history, retrieved knowledge, tool results, examples, memory and output constraints.

## 2. What is it? (simple explanation)

Prompt engineering writes the work brief. Context engineering chooses which files, notes, decisions and tools the worker should have on the desk before starting.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["User task"] --> B
    B["Context assembly/orchestrator"] --> C
    C["Instructions and selected history"] --> D
    D["Retrieved knowledge and tool results"] --> E
    E["Relevance and token-budget checks"] --> F
    F["LLM response or next action"]
```

## 4. How it works

1. Understand what information the task needs.
2. Retrieve relevant data rather than inserting everything.
3. Summarise or select history.
4. Add only useful user preferences and tool results.
5. Label and order the context clearly.
6. Remove stale/conflicting data and monitor token limits.

## 5. Why and where it is used

RAG, coding copilots, agents, long-running chats and applications using many data sources.

## 6. Real-world understanding example

A refund assistant needs the current refund policy, the order status and a short relevant conversation summary—not every message the customer has ever sent.

## 7. Technical example

A context builder assembles messages from a template, task state, retrieval and tool responses. Check permissions before retrieving, enforce token budgets and track source provenance.

## 8. Common mistakes and important notes

More context is not always better. Irrelevant or stale content can hurt quality. Conversation history is not automatically reliable long-term memory.

## 9. Interview quick check

**Q: How is context engineering broader than prompt engineering?** It controls the full information environment, not only wording. **Q: Key concerns?** Relevance, freshness, provenance, token budget and privacy.

## 10. Related concepts

[Few-Shot Prompting](08-few-shot-prompting.md); [Prompt Engineering](28-prompt-engineering.md); [System, Developer and User Instructions](29-instruction-hierarchy.md); [Structured Outputs and JSON Schema](30-structured-outputs.md)

## 11. Further reading

- [platform.openai.com](https://platform.openai.com/docs/guides/conversation-state)
- [platform.openai.com](https://platform.openai.com/docs/guides/tools)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
