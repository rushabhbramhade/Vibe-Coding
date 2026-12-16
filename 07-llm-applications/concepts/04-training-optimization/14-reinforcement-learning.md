# Reinforcement Learning and Human Feedback

> **Learning path:** Model Training and Optimization  
> **Level:** Beginner → Intermediate

## 1. Define

Reinforcement Learning trains an agent to choose actions using rewards or feedback from an environment. RLHF uses human preference feedback to shape model behaviour. DPO is a related preference-optimisation method that learns directly from preferred and rejected response pairs in its standard formulation.

## 2. What is it? (simple explanation)

Imagine reviewers compare two answers and prefer one because it is clearer and safer. Preference training uses many comparisons to make preferred response patterns more likely.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Task and candidate responses"] --> B
    B["Human preference comparisons"] --> C
    C["Reward or preference objective"] --> D
    D["Policy update (RLHF / DPO)"] --> E
    E["Evaluation and monitoring"]
```

## 4. How it works

1. Define the desired behaviour.
2. Generate candidate outputs.
3. Collect preference comparisons or reward signals.
4. Optimise the model toward preferred outputs.
5. Evaluate quality, robustness and side effects.

## 5. Why and where it is used

Robotics, games, sequential decisions and language-model alignment for helpfulness, clarity or style.

## 6. Real-world understanding example

Reviewers compare two code explanations. They prefer the one that identifies the bug, gives a minimal fix and explains why it works. Preference training can encourage that pattern.

## 7. Technical example

A classic RLHF pipeline may train a reward model from comparisons and optimise the policy with PPO. DPO directly optimises from chosen/rejected pairs and a reference policy in its standard form.

## 8. Common mistakes and important notes

Rewards are imperfect proxies for what people value. Models can exploit weak feedback. RLHF does not mean the model understands human values perfectly; DPO is not the same as every RLHF pipeline.

## 9. Interview quick check

**Q: What is a reward model?** A model trained to score outputs according to preferences. **Q: How does standard DPO differ?** It optimises from preference pairs without the separate reward-model stage used in classic RLHF.

## 10. Related concepts

[Fine-Tuning](07-fine-tuning.md); [Small Language Models (SLMs)](18-small-language-models.md); [Knowledge Distillation](19-knowledge-distillation.md); [Quantization](20-quantization.md)

## 11. Further reading

- [arxiv.org](https://arxiv.org/abs/1707.06347)
- [arxiv.org](https://arxiv.org/abs/2203.02155)
- [arxiv.org](https://arxiv.org/abs/2305.18290)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
