# Self-Supervised Learning

> **Learning path:** AI Foundations and Model Architecture  
> **Level:** Beginner → Intermediate

## 1. Define

Self-supervised learning creates training targets from the data itself rather than relying on a human to label every example.

## 2. What is it? (simple explanation)

Cover a word in a sentence and try to guess it. The original sentence supplies both the practice question and the answer, so a model can learn from raw text at scale.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Raw unlabelled data"] --> B
    B["Automatically create a prediction task"] --> C
    C["Model predicts hidden or next part"] --> D
    D["Compare prediction with generated target"] --> E
    E["Update model weights"]
```

## 4. How it works

1. Collect text, image, audio or other data.
2. Create a task such as next-token prediction or masked-token recovery.
3. Ask the model to predict the target.
4. Calculate loss and update parameters.
5. Repeat over many examples.

## 5. Why and where it is used

Pretraining language models, image representations, speech systems and multimodal learning.

## 6. Real-world understanding example

From “The patient took the medicine after lunch”, hide `medicine` and train a model to recover it, or train a causal model to predict each next token.

## 7. Technical example

Causal language modelling predicts token t+1 from tokens up to t. Masked language modelling hides selected tokens and predicts them using surrounding context.

## 8. Common mistakes and important notes

Self-supervised does not mean no data preparation, no objective or no evaluation. Raw data can contain bias and errors.

## 9. Interview quick check

**Q: How does it differ from supervised learning?** Its targets are generated from the input data, instead of being manually supplied labels for each example.

## 10. Related concepts

[Large Language Models (LLMs)](01-large-language-models.md); [Tokenization](02-tokenization.md); [Vectorization](03-vectorization.md); [Attention Mechanism](04-attention.md)

## 11. Further reading

- [huggingface.co](https://huggingface.co/learn/nlp-course/chapter7/3)
- [arxiv.org](https://arxiv.org/abs/1810.04805)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
