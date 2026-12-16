# System, Developer and User Instructions

> **Learning path:** Prompting and Context Engineering  
> **Level:** Beginner → Intermediate

## 1. Define

Instruction roles separate application-level behaviour, developer rules and the current user request. Exact role names and precedence depend on the model/API.

## 2. What is it? (simple explanation)

A workplace has company policy, a manager’s task instructions and a customer’s request. The assistant should follow the operating rules while helping with the customer request where possible.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["System-level behaviour and boundaries"] --> B
    B["Developer or application instructions"] --> C
    C["User request and supplied content"] --> D
    D["Model combines instructions by API rules"] --> E
    E["Application validates result"]
```

## 4. How it works

1. Set high-level behaviour in the appropriate instruction role.
2. Add application constraints and expected output format.
3. Pass the user’s request as user content.
4. Keep external documents clearly separated as untrusted data.
5. Validate sensitive actions and outputs in backend code.

## 5. Why and where it is used

Chat applications, support bots, coding tools, extraction pipelines and agents.

## 6. Real-world understanding example

A travel assistant may have a developer rule never to claim a booking is complete without confirmation. A user request cannot make a booking successful by itself.

## 7. Technical example

Store prompts as versioned templates. Enforce permissions and business rules in backend code, not only natural-language instructions.

## 8. Common mistakes and important notes

Role separation is not a security boundary by itself. User text and retrieved documents may contain malicious instructions. Never put secrets or API keys in prompts.

## 9. Interview quick check

**Q: Why separate developer instructions from user input?** To separate stable application behaviour from user-controlled content. **Q: Can prompts enforce authorization?** No; backend code must.

## 10. Related concepts

[Few-Shot Prompting](08-few-shot-prompting.md); [Context Engineering](12-context-engineering.md); [Prompt Engineering](28-prompt-engineering.md); [Structured Outputs and JSON Schema](30-structured-outputs.md)

## 11. Further reading

- [platform.openai.com](https://platform.openai.com/docs/guides/prompt-engineering)
- [platform.openai.com](https://platform.openai.com/docs/guides/text)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
