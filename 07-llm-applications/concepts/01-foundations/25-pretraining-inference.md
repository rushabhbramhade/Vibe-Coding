# Pretraining, Fine-Tuning and Inference

> **Learning path:** AI Foundations and Model Architecture  
> **Level:** Beginner → Intermediate

## 1. Define

Pretraining is large-scale initial training. Fine-tuning is additional training for a more specific behaviour or task. Inference is using a trained model to produce outputs without updating learned parameters.

## 2. What is it? (simple explanation)

Training is studying; inference is taking the exam. Weights change during training. During normal inference, weights remain fixed while the model processes input and generates output.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Pretraining data and objective"] --> B
    B["Base model checkpoint"] --> C
    C["Optional fine-tuning or alignment"] --> D
    D["Prompt and input at inference"] --> E
    E["Output returned to application"]
```

## 4. How it works

1. Pretrain a model on broad data.
2. Optionally fine-tune or align it for desired behaviours.
3. Load the chosen checkpoint for inference.
4. Process new input and generate output.
5. Evaluate the output and monitor runtime behaviour.

## 5. Why and where it is used

Model development, AI product architecture, compute estimation and choosing between prompt changes, retrieval or further training.

## 6. Real-world understanding example

A company uses a trained model to summarise support tickets. Each summary is inference; it is not retraining the model for every ticket.

## 7. Technical example

Fine-tuning needs a training dataset, loss, optimiser and checkpointing. Inference needs a model runtime, preprocessing, decoding, monitoring and capacity planning.

## 8. Common mistakes and important notes

Prompting can change an answer without changing weights; that is not fine-tuning. Inference can use temporary context and caches without learning new parameters.

## 9. Interview quick check

**Q: Do weights normally change during inference?** No. **Q: When consider fine-tuning?** When prompts, context and retrieval do not provide the required repeatable task behaviour.

## 10. Related concepts

[Large Language Models (LLMs)](01-large-language-models.md); [Tokenization](02-tokenization.md); [Vectorization](03-vectorization.md); [Attention Mechanism](04-attention.md)

## 11. Further reading

- [huggingface.co](https://huggingface.co/docs/transformers/main/training)
- [huggingface.co](https://huggingface.co/docs/transformers/index)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
