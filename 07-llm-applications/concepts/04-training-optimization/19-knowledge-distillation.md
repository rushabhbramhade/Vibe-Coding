# Knowledge Distillation

> **Learning path:** Model Training and Optimization  
> **Level:** Beginner → Intermediate

## 1. Define

Knowledge distillation trains a smaller student model to imitate useful behaviour or output distributions from a larger teacher model.

## 2. What is it? (simple explanation)

A senior teacher demonstrates examples to a smaller student. The student learns a useful subset of the teacher’s behaviour and can be cheaper to run.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Teacher produces labels or probabilities"] --> B
    B["Inputs and teacher targets"] --> C
    C["Student model training"] --> D
    D["Evaluate task quality and efficiency"] --> E
    E["Deploy if trade-off is acceptable"]
```

## 4. How it works

1. Choose teacher and target capability.
2. Generate teacher outputs or probability targets.
3. Train the student to match useful targets.
4. Evaluate quality, robustness, speed and memory.
5. Deploy only if it meets requirements.

## 5. Why and where it is used

Edge devices, mobile apps, low-latency services, lower-cost APIs and specialised high-volume tasks.

## 6. Real-world understanding example

A large model labels many product reviews with sentiment. A small model is trained on those examples and deployed to classify new reviews cheaply.

## 7. Technical example

Distillation can use soft logits, hard labels, intermediate representations or teacher-generated text. Choose the objective according to task and architecture.

## 8. Common mistakes and important notes

Distillation can preserve teacher mistakes. A smaller parameter count does not guarantee faster execution on every hardware platform.

## 9. Interview quick check

**Q: What is a teacher model?** The model that supplies target behaviour. **Q: Why distil?** Reduce inference cost, memory and latency while retaining enough task quality.

## 10. Related concepts

[Fine-Tuning](07-fine-tuning.md); [Reinforcement Learning and Human Feedback](14-reinforcement-learning.md); [Small Language Models (SLMs)](18-small-language-models.md); [Quantization](20-quantization.md)

## 11. Further reading

- [arxiv.org](https://arxiv.org/abs/1503.02531)
- [huggingface.co](https://huggingface.co/docs/transformers/main/tasks/knowledge_distillation)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
