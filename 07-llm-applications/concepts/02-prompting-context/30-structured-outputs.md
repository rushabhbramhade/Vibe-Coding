# Structured Outputs and JSON Schema

> **Learning path:** Prompting and Context Engineering  
> **Level:** Beginner → Intermediate

## 1. Define

Structured output constrains a model response to a machine-readable shape, often defined with JSON Schema, so applications can consume results predictably.

## 2. What is it? (simple explanation)

If a program needs a delivery address, named fields are easier to process than a paragraph where the address could appear anywhere. A schema describes the fields and types expected.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Application defines schema"] --> B
    B["Schema and prompt sent to model"] --> C
    C["Constrained response (if supported)"] --> D
    D["Application parses and validates"] --> E
    E["Business rules and error handling"]
```

## 4. How it works

1. Define fields, types, enums and required properties.
2. Send schema using the model API’s supported feature.
3. Receive the response.
4. Validate it in application code.
5. Handle missing values, refusals and business-rule failures.

## 5. Why and where it is used

Extraction, classification, API integration, workflow automation, reporting and tool arguments.

## 6. Real-world understanding example

Extract invoice number, date, total and currency into a JSON object; then check that total is numeric and currency is supported.

## 7. Technical example

Use JSON Schema or Pydantic/Zod. Validate both format and domain rules—for example, invoice total must be non-negative and a user must own the record.

## 8. Common mistakes and important notes

Valid JSON does not mean true facts. Schema validation does not replace authorization or domain checks. API support varies across model providers.

## 9. Interview quick check

**Q: Why structured output?** Predictable machine-readable responses. **Q: Does valid JSON guarantee correctness?** No; it checks format, not truth.

## 10. Related concepts

[Few-Shot Prompting](08-few-shot-prompting.md); [Context Engineering](12-context-engineering.md); [Prompt Engineering](28-prompt-engineering.md); [System, Developer and User Instructions](29-instruction-hierarchy.md)

## 11. Further reading

- [platform.openai.com](https://platform.openai.com/docs/guides/structured-outputs)
- [json-schema.org](https://json-schema.org/)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
