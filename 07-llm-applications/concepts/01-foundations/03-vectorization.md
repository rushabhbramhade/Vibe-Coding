# Vectorization

> **Learning path:** AI Foundations and Model Architecture  
> **Level:** Beginner → Intermediate

## 1. Define

Vectorization represents data as numerical vectors so algorithms can process it mathematically. In text processing, it may refer to converting words or documents into numeric features; in numerical computing, it can also mean performing array operations efficiently.

## 2. What is it? (simple explanation)

A computer model needs numbers. Vectorization turns a sentence, image or customer record into a list of numbers that can be used by a mathematical model.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Text / image / record"] --> B
    B["Feature extraction or representation method"] --> C
    C["Numeric vector or tensor"] --> D
    D["Model or similarity operation"] --> E
    E["Prediction / ranking / grouping"]
```

## 4. How it works

1. Choose the information to represent.
2. Apply a method such as one-hot encoding, counts, TF-IDF or learned embeddings.
3. Create the numeric vector.
4. Pass it to a model or compare it with other vectors.

## 5. Why and where it is used

Spam detection, classification, search, clustering, recommendations and faster numerical computation.

## 6. Real-world understanding example

Represent a customer using monthly spend, order count and days since last purchase. A clustering algorithm compares these vectors to identify similar customer groups.

## 7. Technical example

A bag-of-words vector for `red apple` might have a 1 in the `red` position and a 1 in the `apple` position, with zeros in other vocabulary positions.

## 8. Common mistakes and important notes

Vectorization is broad; an embedding is one learned representation. Do not assume opposite words are necessarily far apart in embedding space: antonyms often occur in similar contexts.

## 9. Interview quick check

**Q: Vectorization vs embedding?** Vectorization is the broader conversion to numbers; embeddings are usually dense learned vectors designed to preserve useful relationships.

## 10. Related concepts

[Large Language Models (LLMs)](01-large-language-models.md); [Tokenization](02-tokenization.md); [Attention Mechanism](04-attention.md); [Self-Supervised Learning](05-self-supervised-learning.md)

## 11. Further reading

- [scikit-learn.org](https://scikit-learn.org/stable/modules/feature_extraction.html)
- [numpy.org](https://numpy.org/doc/stable/user/basics.broadcasting.html)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
