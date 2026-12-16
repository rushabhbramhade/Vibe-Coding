# Fine-Tuning

> **Learning path:** Model Training and Optimization  
> **Level:** Beginner → Intermediate

## 1. Define

Fine-tuning continues training a pretrained model on a smaller targeted dataset so its parameters adapt to a task, domain, format or desired behaviour.

## 2. What is it? (simple explanation)

A general model is like a graduate with broad knowledge. Fine-tuning is additional specialist practice—for example, learning a company’s support-ticket categories or domain terminology.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Pretrained checkpoint"] --> B
    B["Curated examples"] --> C
    C["Training objective and optimiser"] --> D
    D["Updated model parameters"] --> E
    E["Validation and safety evaluation"] --> F
    F["Fine-tuned checkpoint"]
```

## 4. How it works

1. Define a capability gap.
2. Prepare representative high-quality examples.
3. Choose full fine-tuning or a parameter-efficient method.
4. Split train, validation and test data.
5. Train and monitor loss and task metrics.
6. Evaluate regressions and deploy with versioning.

## 5. Why and where it is used

Consistent task behaviour, domain language, style, classification patterns and structured extraction when prompts are not sufficient.

## 6. Real-world understanding example

A company has reviewed support conversations and wants a model to classify tickets using its own internal categories. It fine-tunes a base model and tests on unseen tickets.

## 7. Technical example

Use a compatible model/tokenizer, training dataset, training configuration, checkpoints and held-out evaluation. Compare the fine-tuned model with a prompt-only baseline.

## 8. Common mistakes and important notes

RAG is usually better for frequently changing factual knowledge; fine-tuning changes model behaviour. Poor labels teach poor behaviour. Fine-tuning never removes the need for evaluation.

## 9. Interview quick check

**Q: RAG or fine-tuning?** Use RAG for changing external facts and citations; fine-tune for behaviour or task adaptation. **Q: Why keep a test set?** To measure performance on unseen examples.

## 10. Related concepts

[Reinforcement Learning and Human Feedback](14-reinforcement-learning.md); [Small Language Models (SLMs)](18-small-language-models.md); [Knowledge Distillation](19-knowledge-distillation.md); [Quantization](20-quantization.md)

## 11. Further reading

- [huggingface.co](https://huggingface.co/docs/transformers/main/training)
- [platform.openai.com](https://platform.openai.com/docs/guides/model-optimization)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
