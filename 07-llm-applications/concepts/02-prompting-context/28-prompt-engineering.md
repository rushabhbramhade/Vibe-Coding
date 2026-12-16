# Prompt Engineering

> **Learning path:** Prompting and Context Engineering  
> **Level:** Beginner → Intermediate

## 1. Define

Prompt engineering designs and tests instructions, context and examples so a model is more likely to produce the required output.

## 2. What is it? (simple explanation)

Treat a prompt like a clear work brief. “Write about sales” is vague. “Summarise this month’s sales in five bullets, compare with last month and identify missing data” gives a clearer task.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Task and success criteria"] --> B
    B["Instruction, audience and constraints"] --> C
    C["Relevant data and examples"] --> D
    D["Output format"] --> E
    E["Model response"] --> F
    F["Evaluation and revision"]
```

## 4. How it works

1. Define the task and what success means.
2. State the audience, tone, constraints and required output.
3. Provide relevant context and examples.
4. Test normal, edge and adversarial cases.
5. Measure results and revise the prompt.

## 5. Why and where it is used

Extraction, classification, summarisation, coding, customer support, reporting and tool selection.

## 6. Real-world understanding example

Ask a model to classify a complaint as billing, delivery or product quality and return defined fields rather than saying “review this complaint”.

## 7. Technical example

Keep prompt templates version-controlled. Separate trusted application instructions from untrusted user content. Evaluate prompt versions against the same test set.

## 8. Common mistakes and important notes

A clever prompt does not guarantee truth, replace access control or overcome every model limitation. Judge it on repeated tests, not one impressive example.

## 9. Interview quick check

**Q: What makes a prompt effective?** Clear task, relevant context, constraints, examples when useful and a defined output contract. **Q: How measure improvement?** Repeatable evaluation.

## 10. Related concepts

[Few-Shot Prompting](08-few-shot-prompting.md); [Context Engineering](12-context-engineering.md); [System, Developer and User Instructions](29-instruction-hierarchy.md); [Structured Outputs and JSON Schema](30-structured-outputs.md)

## 11. Further reading

- [platform.openai.com](https://platform.openai.com/docs/guides/prompt-engineering)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
