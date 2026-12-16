# Multimodal Models

> **Learning path:** AI Foundations and Model Architecture  
> **Level:** Beginner → Intermediate

## 1. Define

A multimodal model can process, generate or combine more than one modality, such as text, images, audio and video. Some architectures use modality-specific encoders linked to a language model.

## 2. What is it? (simple explanation)

A text-only assistant reads a description of a photo. A multimodal assistant can inspect the photo, connect it with your question and answer in words. Some systems also work with speech or video.

## 3. Architecture

This is a simplified conceptual flow. Real implementations may add, remove or combine components.

```mermaid
flowchart LR
    A["Text / image / audio / video input"] --> B
    B["Modality-specific preprocessing or encoder"] --> C
    C["Shared representation or fusion"] --> D
    D["Multimodal model"] --> E
    E["Text / audio / image / structured output"]
```

## 4. How it works

1. Receive one or more modalities.
2. Convert them to model-compatible representations.
3. Align or combine representations.
4. Process the combined information.
5. Generate an output and evaluate cross-modal consistency.

## 5. Why and where it is used

Visual question answering, document understanding, speech assistants, video summaries, accessibility, medical-image support and robotics.

## 6. Real-world understanding example

A user uploads a photo of a broken appliance and asks what a warning light means. The model analyses the image with the text question.

## 7. Technical example

Images may be split into patches/crops; audio may be represented as features or tokens; video may be sampled into frames with timestamps. Details vary by model.

## 8. Common mistakes and important notes

Accepting images does not mean understanding every detail. Resolution, cropping, OCR, frame sampling and audio noise affect output. Privacy and modality-specific evaluation matter.

## 9. Interview quick check

**Q: What does multimodal mean?** Working with more than one data modality. **Q: Why use specialised encoders?** Each modality has different structure and features.

## 10. Related concepts

[Large Language Models (LLMs)](01-large-language-models.md); [Tokenization](02-tokenization.md); [Vectorization](03-vectorization.md); [Attention Mechanism](04-attention.md)

## 11. Further reading

- [arxiv.org](https://arxiv.org/abs/2304.08485)
- [platform.openai.com](https://platform.openai.com/docs/guides/images-vision)

---

*Practice: explain this concept aloud, redraw the architecture without looking, and build a small example before moving on.*
