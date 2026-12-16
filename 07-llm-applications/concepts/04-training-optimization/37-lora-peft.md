# LoRA and Parameter-Efficient Fine-Tuning (PEFT)

> **Learning path:** Model Training and Optimization  
> **Level:** Beginner → Intermediate

## 1. Define

PEFT adapts a model by training only a small subset of parameters or by adding a small number of trainable parameters. LoRA learns low-rank updates to selected weight matrices.

## 2. What is it? (simple explanation)

Instead of rewriting a huge textbook, imagine attaching a small set of specialist notes. LoRA freezes most base weights and trains small adapter matrices.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Base model weights frozen"] --> B
    B["Low-rank adapter matrices added"] --> C
    C["Train adapter parameters"] --> D
    D["Save or merge adapter"] --> E
    E["Load base model plus adapter"]
```

## 4. How it works

1. Choose a base model and target layers.
2. Freeze most base weights.
3. Add low-rank trainable matrices.
4. Train adapters on task examples.
5. Evaluate and save or merge the adapter.

## 5. Why and where it is used

Limited GPU memory/training budgets and multiple specialised adaptations of one base model.

## 6. Real-world understanding example

A team adds company engineering terminology to an open model by training a LoRA adapter rather than updating every base parameter.

## 7. Technical example

LoRA represents a weight update as `ΔW = B A`, reducing trainable parameters. Rank, scaling, target modules and data quality affect outcomes.

## 8. Common mistakes and important notes

LoRA is not automatically equivalent to full fine-tuning. Adapters depend on base-model compatibility. It reduces training parameters but does not make training/inference free.

## 9. Interview quick check

**Q: Why efficient?** It learns low-rank updates while most base weights remain frozen. **Q: What is an adapter?** Small trainable parameters that modify a base model.

## 10. Related concepts

[Fine-Tuning](07-fine-tuning.md); [Reinforcement Learning and Human Feedback](14-reinforcement-learning.md); [Small Language Models (SLMs)](18-small-language-models.md); [Knowledge Distillation](19-knowledge-distillation.md)

## 11. Further reading

- [arxiv.org](https://arxiv.org/abs/2106.09685)
- [huggingface.co](https://huggingface.co/docs/peft/index)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
