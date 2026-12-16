# Guardrails and Human-in-the-Loop Design

> **Learning path:** Tools, MCP, and Agents  
> **Level:** Beginner → Intermediate

## 1. Define

Guardrails are technical and procedural controls that constrain model inputs, outputs and actions. Human-in-the-loop design asks a person to review or approve selected decisions or actions.

## 2. What is it? (simple explanation)

A convincing sentence should not be enough to transfer money. Guardrails are the locks, checks and approvals surrounding the assistant.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Input validation and permissions"] --> B
    B["Model instructions"] --> C
    C["Tool/action permission checks"] --> D
    D["Output and business-rule validation"] --> E
    E["Risk-based human approval"] --> F
    F["Audit logs and monitoring"]
```

## 4. How it works

1. Identify possible harms and sensitive operations.
2. Validate identity and input data.
3. Limit tools and data to what is needed.
4. Validate model outputs and action arguments.
5. Require approval for high-impact or irreversible actions.
6. Log decisions, monitor incidents and provide escalation.

## 5. Why and where it is used

Healthcare, finance, hiring, customer support, enterprise search and agents that can modify records.

## 6. Real-world understanding example

An assistant can prepare a refund automatically, but refunds above a policy limit require a human reviewer.

## 7. Technical example

Implement authorization, allowlists, validation, rate limits, audit logs, transaction boundaries and approval workflows in trusted code.

## 8. Common mistakes and important notes

No single moderation model or prompt guarantees safety. Use multiple layers and test against realistic misuse and failure cases.

## 9. Interview quick check

**Q: Why is a prompt instruction not enough?** Instructions can fail; critical controls belong in application logic. **Q: When require review?** High-impact, uncertain or irreversible actions.

## 10. Related concepts

[Model Context Protocol (MCP)](11-model-context-protocol-mcp.md); [AI Agents](13-ai-agents.md); [Function Calling and Tool Calling](38-function-tool-calling.md); [Agent Loop, Planning and Orchestration](39-agent-orchestration.md)

## 11. Further reading

- [www.nist.gov](https://www.nist.gov/itl/ai-risk-management-framework)
- [owasp.org](https://owasp.org/www-project-top-10-for-large-language-model-applications/)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
