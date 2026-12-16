# Quantization

> **Learning path:** Model Training and Optimization  
> **Level:** Beginner → Intermediate

## 1. Define

Quantization represents model values or computations using lower numerical precision, such as 8-bit or 4-bit formats, to reduce memory and potentially improve inference efficiency.

## 2. What is it? (simple explanation)

Like storing an image with fewer bits when the saved detail is acceptable, quantization stores model numbers using fewer bits so a model can fit into less memory.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Original weights / activations"] --> B
    B["Quantization method and calibration"] --> C
    C["Lower-precision values"] --> D
    D["Compatible hardware and runtime"] --> E
    E["Quality / memory / latency measurement"]
```

## 4. How it works

1. Choose weights or activations to quantize.
2. Select precision and format.
3. Apply post-training quantization or quantization-aware training.
4. Load in a compatible runtime.
5. Measure output quality, memory and speed.

## 5. Why and where it is used

Local LLMs, limited GPU memory, edge devices, lower-cost deployment and higher model density per GPU.

## 6. Real-world understanding example

A model that does not fit in laptop GPU memory at full precision may fit after 4-bit quantization, with some possible quality trade-off.

## 7. Technical example

Quantization may use scales and zero-points per tensor/channel, grouped quantization or special low-bit formats. Actual speed depends on kernels, hardware and batch size.

## 8. Common mistakes and important notes

Lower precision can reduce output quality. Four bits does not mean one quarter of total runtime memory because other tensors and overhead remain.

## 9. Interview quick check

**Q: Why quantize?** Reduce memory and potentially cost/latency. **Q: What should you benchmark?** Task quality, memory, throughput and latency on target hardware.

## 10. Related concepts

[Fine-Tuning](07-fine-tuning.md); [Reinforcement Learning and Human Feedback](14-reinforcement-learning.md); [Small Language Models (SLMs)](18-small-language-models.md); [Knowledge Distillation](19-knowledge-distillation.md)

## 11. Further reading

- [huggingface.co](https://huggingface.co/docs/transformers/main/quantization/overview)
- [github.com](https://github.com/bitsandbytes-foundation/bitsandbytes)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
