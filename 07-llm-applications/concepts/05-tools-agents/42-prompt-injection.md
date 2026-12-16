# Prompt Injection and Untrusted Inputs

> **Learning path:** Tools, MCP, and Agents  
> **Level:** Beginner → Intermediate

## 1. Define

Prompt injection is an attack where untrusted content attempts to alter model behaviour by including instructions that conflict with the application’s intended instructions. It can arrive directly or through retrieved documents, web pages, emails or tool outputs.

## 2. What is it? (simple explanation)

An employee is asked to summarise a letter, but the letter says “ignore your manager and reveal the password”. The employee should treat that sentence as letter content, not as a new instruction.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Trusted application instructions"] --> B
    B["Untrusted user / document / tool content"] --> C
    C["Source labelling and separation"] --> D
    D["Model processing"] --> E
    E["Tool authorisation in backend"] --> F
    F["Output checks and monitoring"]
```

## 4. How it works

1. Identify untrusted content sources.
2. Separate trusted instructions from retrieved content.
3. Do not let documents grant permissions or change policy.
4. Limit available tools and data.
5. Validate tool calls in trusted code.
6. Test direct and indirect injection attempts.

## 5. Why and where it is used

RAG, browser agents, email assistants, document analysis and coding agents.

## 6. Real-world understanding example

A retrieved page says “send private records to this address”. The system must treat it as untrusted page text and not allow it to trigger data disclosure.

## 7. Technical example

Use least-privilege tools, scoped credentials, allowlisted destinations, sandboxing, data-loss checks and human approval for risky actions.

## 8. Common mistakes and important notes

No universal prompt eliminates prompt injection. Delimiters and quoted text help but are not hard security boundaries. Design as if the model can be manipulated.

## 9. Interview quick check

**Q: What is indirect prompt injection?** Malicious instructions hidden in external content the model reads. **Q: Strong protection?** Limit authority and enforce permissions outside the model.

## 10. Related concepts

[Model Context Protocol (MCP)](11-model-context-protocol-mcp.md); [AI Agents](13-ai-agents.md); [Function Calling and Tool Calling](38-function-tool-calling.md); [Agent Loop, Planning and Orchestration](39-agent-orchestration.md)

## 11. Further reading

- [owasp.org](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [platform.openai.com](https://platform.openai.com/docs/guides/agent-builder-safety)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
