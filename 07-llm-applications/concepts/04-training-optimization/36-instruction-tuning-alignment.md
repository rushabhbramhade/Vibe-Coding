# Instruction Tuning and Alignment

> **Learning path:** Model Training and Optimization  
> **Level:** Beginner → Intermediate

## 1. Define

Instruction tuning trains a pretrained model on instructions and desired responses so it follows requests more effectively. Alignment is the broader effort to shape model behaviour toward intended preferences, policies and safety requirements.

## 2. What is it? (simple explanation)

A base model may be good at continuing text but not acting like a helpful assistant. Instruction examples teach it how to respond to questions and tasks.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Pretrained model"] --> B
    B["Instruction-response dataset"] --> C
    C["Supervised fine-tuning"] --> D
    D["Optional preference optimisation"] --> E
    E["Evaluation and deployment"]
```

## 4. How it works

1. Collect diverse instruction-response examples.
2. Filter for correctness, clarity and safety.
3. Train the model to produce desired responses.
4. Optionally use preference data or alignment methods.
5. Test helpfulness, reliability, refusals and robustness.

## 5. Why and where it is used

Chat assistants, domain copilots, coding assistants and models that need to follow output instructions.

## 6. Real-world understanding example

A base model might continue a textbook paragraph after “What is photosynthesis?” An instruction-tuned model is more likely to answer the question directly.

## 7. Technical example

Supervised instruction tuning commonly minimises token-level loss on curated responses. Other methods optimise preference comparisons or reward signals.

## 8. Common mistakes and important notes

Alignment does not guarantee perfect safety or truth. Models can overfit to preference data or learn superficial patterns. Define and evaluate concrete behaviours.

## 9. Interview quick check

**Q: How does instruction tuning differ from pretraining?** It focuses on following instructions and producing target responses.

## 10. Related concepts

[Fine-Tuning](07-fine-tuning.md); [Reinforcement Learning and Human Feedback](14-reinforcement-learning.md); [Small Language Models (SLMs)](18-small-language-models.md); [Knowledge Distillation](19-knowledge-distillation.md)

## 11. Further reading

- [arxiv.org](https://arxiv.org/abs/2203.02155)
- [arxiv.org](https://arxiv.org/abs/2302.13971)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
