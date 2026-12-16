# AI, Machine Learning and Deep Learning

> **Learning path:** AI Foundations and Model Architecture  
> **Level:** Beginner → Intermediate

## 1. Define

Artificial Intelligence is the broad field of creating systems that perform tasks associated with intelligent behaviour. Machine Learning is a part of AI in which systems learn patterns from data. Deep Learning is a part of ML that uses neural networks with many layers.

## 2. What is it? (simple explanation)

Think of three nested circles: AI is the overall goal, ML is one way to reach it by learning from examples, and DL is a type of ML that learns patterns through multi-layer neural networks.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["AI: problem or intelligent task"] --> B
    B["ML: examples and learning algorithm"] --> C
    C["DL: multi-layer neural network"] --> D
    D["Application: prediction, classification or generation"]
```

## 4. How it works

1. Choose a task, such as recognising spam.
2. Collect examples and define what a correct output looks like.
3. Train an ML algorithm to learn patterns from examples.
4. Use a deep neural network when the data/task benefits from learned multi-level features.
5. Test on unseen data before deployment.

## 5. Why and where it is used

AI is used in search, recommendations, assistants and robotics. ML is common in fraud detection and forecasting. DL is especially useful for images, speech, language and complex patterns.

## 6. Real-world understanding example

A bank may begin with fixed rules to flag unusually large payments. An ML model can learn from historical fraud examples. A deep-learning system may learn complicated combinations of transaction, device and behaviour signals.

## 7. Technical example

A spam classifier might use TF-IDF plus logistic regression as an ML baseline, then compare it with a neural network or transformer. Evaluate both on a held-out test set.

## 8. Common mistakes and important notes

AI does not always mean ML. ML does not always mean DL. A more complex model is not automatically better than a simple, well-tested baseline.

## 9. Interview quick check

**Q: Is every AI system based on ML?** No; rule-based systems can be AI. **Q: How are ML and DL related?** DL is a subset of ML using deep neural networks.

## 10. Related concepts

[Large Language Models (LLMs)](01-large-language-models.md); [Tokenization](02-tokenization.md); [Vectorization](03-vectorization.md); [Attention Mechanism](04-attention.md)

## 11. Further reading

- [www.ibm.com](https://www.ibm.com/think/topics/artificial-intelligence)
- [www.ibm.com](https://www.ibm.com/think/topics/machine-learning)
- [www.deeplearning.ai](https://www.deeplearning.ai/resources/)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
