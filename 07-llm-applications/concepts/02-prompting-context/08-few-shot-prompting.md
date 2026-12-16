# Few-Shot Prompting

> **Learning path:** Prompting and Context Engineering  
> **Level:** Beginner → Intermediate

## 1. Define

Few-shot prompting places a small number of input-output examples inside the prompt so the model can imitate the demonstrated pattern at inference time.

## 2. What is it? (simple explanation)

Instead of only saying “sort these emails”, show two or three correctly sorted examples first. The model uses them as demonstrations for the new email.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Task instructions"] --> B
    B["Example input-output pairs"] --> C
    C["New input"] --> D
    D["LLM inference"] --> E
    E["Predicted output"]
```

## 4. How it works

1. Write the task instruction.
2. Choose a few representative examples.
3. Show each example input and expected output clearly.
4. Provide the new input.
5. Evaluate the new output on unseen test cases.

## 5. Why and where it is used

Classification, extraction, tone matching, specialised labels and output-format control.

## 6. Real-world understanding example

Show examples of delivery, refund and login tickets with their labels; then ask the model to classify a new ticket.

## 7. Technical example

Keep demonstrations concise, diverse and consistent. Include difficult classes where useful. Do not include private or misleading examples.

## 8. Common mistakes and important notes

Few-shot prompting does not update the model weights. Too many examples consume context and noisy examples can hurt results.

## 9. Interview quick check

**Q: Does few-shot prompting train the model?** No, it is in-context learning at inference time. **Q: Why use it?** Examples can show a pattern more clearly than a long instruction.

## 10. Related concepts

[Context Engineering](12-context-engineering.md); [Prompt Engineering](28-prompt-engineering.md); [System, Developer and User Instructions](29-instruction-hierarchy.md); [Structured Outputs and JSON Schema](30-structured-outputs.md)

## 11. Further reading

- [platform.openai.com](https://platform.openai.com/docs/guides/prompt-engineering)
- [arxiv.org](https://arxiv.org/abs/2005.14165)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
