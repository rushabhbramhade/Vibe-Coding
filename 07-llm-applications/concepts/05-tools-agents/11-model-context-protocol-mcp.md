# Model Context Protocol (MCP)

> **Learning path:** Tools, MCP, and Agents  
> **Level:** Beginner → Intermediate

## 1. Define

MCP is an open protocol that standardises how an AI application connects to external context and capabilities supplied by servers. Servers commonly expose tools, resources and prompt templates. MCP is an integration protocol, not a model or an agent.

## 2. What is it? (simple explanation)

Imagine many devices using different plug shapes. MCP is a shared connector standard that lets an AI application discover and communicate with different services, while each service still controls what it exposes.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["MCP Host: AI application"] --> B
    B["MCP Client: connection component"] --> C
    C["MCP Server: capabilities and data"] --> D
    D["Tools, resources and prompts"] --> E
    E["Transport and JSON-RPC messages"]
```

## 4. How it works

1. The host creates a client for a server.
2. Client and server establish communication and discover capabilities.
3. The server exposes supported tools, resources or prompts.
4. The host decides which capabilities to make available.
5. A requested tool call is sent with structured arguments.
6. The server validates and performs the operation, returning a result.
7. The host decides how to use and present the result.

## 5. Why and where it is used

Reusable integrations with files, databases, issue trackers, developer tools and business services.

## 6. Real-world understanding example

A coding assistant connects to a Git server and a database server through MCP. The host controls which operations are exposed and which user permissions apply.

## 7. Technical example

MCP uses JSON-RPC messages and supports local and remote transports. The architecture is host–client–server. Check the official specification for current message fields and transport details; the 2026-07-28 specification is current as of this repository update.

## 8. Common mistakes and important notes

MCP does not make the model intelligent, guarantee safe tool use or enforce business permissions. Servers must validate requests. Tool calling is a model/application interaction pattern; MCP standardises client-server integration.

## 9. Interview quick check

**Q: Participants?** Host, client and server. **Q: What can a server expose?** Tools, resources and prompts. **Q: Is MCP an agent?** No; it standardises integrations while the host controls orchestration.

## 10. Related concepts

[AI Agents](13-ai-agents.md); [Function Calling and Tool Calling](38-function-tool-calling.md); [Agent Loop, Planning and Orchestration](39-agent-orchestration.md); [Memory in AI Applications and Agents](40-agent-memory.md)

## 11. Further reading

- [modelcontextprotocol.io](https://modelcontextprotocol.io/specification/2026-07-28)
- [modelcontextprotocol.io](https://modelcontextprotocol.io/docs/learn/architecture)
- [developers.openai.com](https://developers.openai.com/api/docs/guides/tools)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
