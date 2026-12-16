# Neural Networks, Weights and Parameters

> **Learning path:** AI Foundations and Model Architecture  
> **Level:** Beginner → Intermediate

## 1. Define

A neural network is a learnable mathematical function made of connected units arranged in layers. Parameters such as weights and biases are adjusted during training to improve predictions.

## 2. What is it? (simple explanation)

Imagine several stages passing information along. Each stage combines incoming signals and passes a transformed result forward. Weights are adjustable connection strengths; training changes them so the network makes fewer mistakes.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Input layer receives numeric data"] --> B
    B["Hidden layers transform representations"] --> C
    C["Weights and biases control transformations"] --> D
    D["Output layer predicts"] --> E
    E["Loss and optimiser update parameters"]
```

## 4. How it works

1. Convert input data into numbers.
2. Pass values through layers using matrix operations and activation functions.
3. Compare the result with the expected answer using a loss function.
4. Use backpropagation to calculate gradients.
5. Use an optimiser such as Adam to update weights and biases.
6. Repeat across training examples.

## 5. Why and where it is used

Image recognition, speech, forecasting, language models and recommendation systems.

## 6. Real-world understanding example

For digit recognition, early layers may detect edges, later layers combine them into shapes, and an output layer estimates which digit is shown.

## 7. Technical example

A dense layer computes `y = activation(Wx + b)`. Here `W` is the weight matrix and `b` is the bias. Backpropagation calculates how parameters affect the loss.

## 8. Common mistakes and important notes

A neuron is not literally a tiny brain cell. More parameters do not guarantee better results. Neural networks can overfit, so validation and regularisation matter.

## 9. Interview quick check

**Q: What is a parameter?** A learned value such as a weight or bias. **Q: What is backpropagation?** A method for calculating gradients used to update parameters.

## 10. Related concepts

[Large Language Models (LLMs)](01-large-language-models.md); [Tokenization](02-tokenization.md); [Vectorization](03-vectorization.md); [Attention Mechanism](04-attention.md)

## 11. Further reading

- [www.deeplearningbook.org](https://www.deeplearningbook.org/)
- [pytorch.org](https://pytorch.org/tutorials/beginner/basics/intro.html)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
