# AI Agents

> **Learning path:** Tools, MCP, and Agents  
> **Level:** Beginner → Intermediate

## 1. Define

An AI agent is a system that uses a model to decide or propose steps toward a goal, often using tools, state and external systems. It may repeat a perceive–decide–act cycle until it finishes, reaches a limit or asks a person for help.

## 2. What is it? (simple explanation)

A chatbot answers a message. An agent is closer to an assistant given a goal: check stock, compare options, prepare an order and ask for approval before purchasing.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Goal and constraints"] --> B
    B["Agent orchestrator and state"] --> C
    C["Model planning or decision"] --> D
    D["Tool selection and execution"] --> E
    E["Observe results and update state"] --> F
    F["Stop, retry or human handoff"]
```

## 4. How it works

1. Receive goal, constraints and permissions.
2. Inspect context and available tools.
3. Choose a next step.
4. Call a tool through trusted code.
5. Observe the result and update task state.
6. Repeat until success, budget limit or handoff condition.
7. Summarise what was done.

## 5. Why and where it is used

Multi-step research, coding workflows, support operations, data analysis and workflow automation.

## 6. Real-world understanding example

A travel agent can compare flight and hotel options and build an itinerary. It should not purchase tickets or charge a card without explicit approval.

## 7. Technical example

Define tools, step limits, timeouts, budgets, durable task state, retries and approval points. Log tool calls and results. Keep business rules and authorization in code.

## 8. Common mistakes and important notes

An agent is not automatically reliable or fully autonomous. Long loops can repeat errors or take unsafe actions. Autonomy needs limits and checkpoints.

## 9. Interview quick check

**Q: How is an agent different from a chatbot?** It can manage state and take multi-step actions with tools. **Q: Important controls?** Permissions, step limits, approvals, observability and fallbacks.

## 10. Related concepts

[Model Context Protocol (MCP)](11-model-context-protocol-mcp.md); [Function Calling and Tool Calling](38-function-tool-calling.md); [Agent Loop, Planning and Orchestration](39-agent-orchestration.md); [Memory in AI Applications and Agents](40-agent-memory.md)

## 11. Further reading

- [developers.openai.com](https://developers.openai.com/api/docs/guides/agents)
- [arxiv.org](https://arxiv.org/abs/2308.08155)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
