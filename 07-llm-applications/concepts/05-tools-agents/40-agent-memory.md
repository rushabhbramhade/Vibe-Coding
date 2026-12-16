# Memory in AI Applications and Agents

> **Learning path:** Tools, MCP, and Agents  
> **Level:** Beginner → Intermediate

## 1. Define

Memory is application-managed information retained or retrieved across interactions, such as conversation summaries, preferences, task state or external records. It is distinct from model weights and the current context window.

## 2. What is it? (simple explanation)

A notebook helps an assistant remember useful details between meetings. It need not save every sentence—just relevant preferences, decisions and the status of ongoing work.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Conversation and events"] --> B
    B["Memory write policy"] --> C
    C["Short-term state or summary"] --> D
    D["Long-term database or vector store"] --> E
    E["Retrieval, freshness and permission checks"] --> F
    F["Selected memory added to context"]
```

## 4. How it works

1. Choose what information is useful to retain.
2. Apply an appropriate consent and retention policy.
3. Store facts/summaries with source, time and permissions.
4. Retrieve relevant memory for a new task.
5. Check freshness and resolve conflicts.
6. Support correction, expiry and deletion.

## 5. Why and where it is used

Personal assistants, customer support, long-running agents and project copilots.

## 6. Real-world understanding example

A project assistant remembers that an application uses PostgreSQL and FastAPI, then uses those facts when suggesting a migration plan.

## 7. Technical example

Use relational storage for structured facts/task state and vector search for semantic recall when appropriate. Store provenance and timestamps, and enforce access rules.

## 8. Common mistakes and important notes

Do not save every conversation by default. Memory can become stale, contradictory or sensitive. Retrieved memory is data, not a higher-priority instruction.

## 9. Interview quick check

**Q: Context vs memory?** Context is supplied now; memory is stored information that may be retrieved later. **Q: What matters?** Privacy, relevance, freshness, consent and retention.

## 10. Related concepts

[Model Context Protocol (MCP)](11-model-context-protocol-mcp.md); [AI Agents](13-ai-agents.md); [Function Calling and Tool Calling](38-function-tool-calling.md); [Agent Loop, Planning and Orchestration](39-agent-orchestration.md)

## 11. Further reading

- [platform.openai.com](https://platform.openai.com/docs/guides/conversation-state)
- [www.nist.gov](https://www.nist.gov/privacy-framework)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
