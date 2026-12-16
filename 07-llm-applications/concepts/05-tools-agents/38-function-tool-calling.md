# Function Calling and Tool Calling

> **Learning path:** Tools, MCP, and Agents  
> **Level:** Beginner → Intermediate

## 1. Define

Tool calling lets a model request that an application execute a declared function with structured arguments. The application validates and executes the operation, then returns a result.

## 2. What is it? (simple explanation)

A model cannot know a live order status just from language patterns. It can request a weather or order-status tool, receive the result and explain it.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Tool name, description and argument schema"] --> B
    B["User request"] --> C
    C["Model tool-call request"] --> D
    D["Application validation and permission check"] --> E
    E["Function execution"] --> F
    F["Tool result returned to model"]
```

## 4. How it works

1. Define a narrow tool with a clear purpose and typed arguments.
2. Expose its description and schema to the model.
3. Receive a tool-call request if the model selects it.
4. Validate arguments and check permissions.
5. Execute outside the model.
6. Return the result and handle errors or confirmation.

## 5. Why and where it is used

Database lookups, calculations, web search, ticket creation, business APIs and code execution.

## 6. Real-world understanding example

For “What is the status of order 5482?”, a model requests `get_order_status`. The backend checks that the signed-in user owns the order before returning data.

## 7. Technical example

Use JSON Schema or typed models; validate server-side; enforce authentication and authorisation; use idempotency for retryable operations.

## 8. Common mistakes and important notes

The model must not enforce permissions. Do not expose unrestricted shell commands or database access. A requested tool call is not proof of successful execution.

## 9. Interview quick check

**Q: Does the model execute the function?** Usually no; the host application executes it. **Q: Key protections?** Validation, authorization, rate limits, auditing and approval.

## 10. Related concepts

[Model Context Protocol (MCP)](11-model-context-protocol-mcp.md); [AI Agents](13-ai-agents.md); [Agent Loop, Planning and Orchestration](39-agent-orchestration.md); [Memory in AI Applications and Agents](40-agent-memory.md)

## 11. Further reading

- [platform.openai.com](https://platform.openai.com/docs/guides/function-calling)
- [developers.openai.com](https://developers.openai.com/api/docs/guides/tools)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
