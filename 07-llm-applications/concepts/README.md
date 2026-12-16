# Concept Index

This index links to every individual concept note. Follow the category order for a gradual learning path.

## 01-foundations — AI Foundations and Model Architecture

- [Large Language Models (LLMs)](01-foundations/01-large-language-models.md) — A Large Language Model is a neural network trained on large text datasets to model language. Many modern generative LLMs are trained to predict the next token and generate text one token at a time.
- [Tokenization](01-foundations/02-tokenization.md) — Tokenization converts text into units called tokens and maps those tokens to numeric IDs using a model-specific vocabulary and algorithm.
- [Vectorization](01-foundations/03-vectorization.md) — Vectorization represents data as numerical vectors so algorithms can process it mathematically. In text processing, it may refer to converting words or documents into numeric features; in numerical computing, it can also mean performing array operations efficiently.
- [Attention Mechanism](01-foundations/04-attention.md) — Attention calculates how much information one token representation should take from other token representations. In self-attention, queries, keys and values are created from the same sequence.
- [Self-Supervised Learning](01-foundations/05-self-supervised-learning.md) — Self-supervised learning creates training targets from the data itself rather than relying on a human to label every example.
- [Transformer Architecture](01-foundations/06-transformer.md) — A Transformer is a neural-network architecture built around attention and feed-forward layers. It processes token representations through stacked blocks and underpins many modern LLMs.
- [Multimodal Models](01-foundations/17-multimodal-models.md) — A multimodal model can process, generate or combine more than one modality, such as text, images, audio and video. Some architectures use modality-specific encoders linked to a language model.
- [AI, Machine Learning and Deep Learning](01-foundations/21-ai-ml-deep-learning.md) — Artificial Intelligence is the broad field of creating systems that perform tasks associated with intelligent behaviour. Machine Learning is a part of AI in which systems learn patterns from data. Deep Learning is a part of ML that uses neural networks with many layers.
- [Neural Networks, Weights and Parameters](01-foundations/22-neural-networks.md) — A neural network is a learnable mathematical function made of connected units arranged in layers. Parameters such as weights and biases are adjusted during training to improve predictions.
- [Embeddings](01-foundations/23-embeddings.md) — An embedding is a dense numerical representation in which useful relationships between items are reflected in vector geometry. Text embeddings can represent words, sentences, passages or documents.
- [Context Window](01-foundations/24-context-window.md) — A context window is the amount of tokenized information a model can consider in a request or generation session, subject to model and API limits.
- [Pretraining, Fine-Tuning and Inference](01-foundations/25-pretraining-inference.md) — Pretraining is large-scale initial training. Fine-tuning is additional training for a more specific behaviour or task. Inference is using a trained model to produce outputs without updating learned parameters.
- [Positional Encoding](01-foundations/26-positional-encoding.md) — Positional encoding or position information tells a sequence model where tokens occur and can represent relative distance. Transformers need it because attention alone does not inherently encode token order.
- [Encoder, Decoder and Encoder–Decoder Models](01-foundations/27-encoder-decoder-models.md) — An encoder transforms an input sequence into contextual representations. A decoder generates an output sequence. An encoder–decoder architecture combines them, often using cross-attention from decoder to encoder outputs.

## 04-training-optimization — Model Training and Optimization

- [Fine-Tuning](04-training-optimization/07-fine-tuning.md) — Fine-tuning continues training a pretrained model on a smaller targeted dataset so its parameters adapt to a task, domain, format or desired behaviour.
- [Reinforcement Learning and Human Feedback](04-training-optimization/14-reinforcement-learning.md) — Reinforcement Learning trains an agent to choose actions using rewards or feedback from an environment. RLHF uses human preference feedback to shape model behaviour. DPO is a related preference-optimisation method that learns directly from preferred and rejected response pairs in its standard formulation.
- [Small Language Models (SLMs)](04-training-optimization/18-small-language-models.md) — An SLM is a comparatively compact language model designed to provide useful capabilities with lower compute, memory, latency or deployment cost. There is no universal parameter-count boundary for the term.
- [Knowledge Distillation](04-training-optimization/19-knowledge-distillation.md) — Knowledge distillation trains a smaller student model to imitate useful behaviour or output distributions from a larger teacher model.
- [Quantization](04-training-optimization/20-quantization.md) — Quantization represents model values or computations using lower numerical precision, such as 8-bit or 4-bit formats, to reduce memory and potentially improve inference efficiency.
- [Instruction Tuning and Alignment](04-training-optimization/36-instruction-tuning-alignment.md) — Instruction tuning trains a pretrained model on instructions and desired responses so it follows requests more effectively. Alignment is the broader effort to shape model behaviour toward intended preferences, policies and safety requirements.
- [LoRA and Parameter-Efficient Fine-Tuning (PEFT)](04-training-optimization/37-lora-peft.md) — PEFT adapts a model by training only a small subset of parameters or by adding a small number of trainable parameters. LoRA learns low-rank updates to selected weight matrices.

## 02-prompting-context — Prompting and Context Engineering

- [Few-Shot Prompting](02-prompting-context/08-few-shot-prompting.md) — Few-shot prompting places a small number of input-output examples inside the prompt so the model can imitate the demonstrated pattern at inference time.
- [Context Engineering](02-prompting-context/12-context-engineering.md) — Context engineering is the systematic design of all information supplied to a model at each step: instructions, selected history, retrieved knowledge, tool results, examples, memory and output constraints.
- [Prompt Engineering](02-prompting-context/28-prompt-engineering.md) — Prompt engineering designs and tests instructions, context and examples so a model is more likely to produce the required output.
- [System, Developer and User Instructions](02-prompting-context/29-instruction-hierarchy.md) — Instruction roles separate application-level behaviour, developer rules and the current user request. Exact role names and precedence depend on the model/API.
- [Structured Outputs and JSON Schema](02-prompting-context/30-structured-outputs.md) — Structured output constrains a model response to a machine-readable shape, often defined with JSON Schema, so applications can consume results predictably.

## 03-rag-retrieval — RAG and Retrieval Systems

- [Retrieval-Augmented Generation (RAG)](03-rag-retrieval/09-retrieval-augmented-generation.md) — RAG retrieves relevant external information at question time and supplies it to a generative model so the answer can use that evidence.
- [Vector Database](03-rag-retrieval/10-vector-database.md) — A vector database stores vector representations and supports similarity search, often alongside metadata filtering and source identifiers.
- [Document Ingestion and Chunking](03-rag-retrieval/31-document-chunking.md) — Document ingestion brings source files into a searchable system. Chunking divides extracted content into smaller passages that can be embedded, retrieved and supplied to a model.
- [Embedding Models for Retrieval](03-rag-retrieval/32-embedding-models.md) — An embedding model maps text or other data into dense vectors designed for semantic similarity. In RAG, document chunks and user queries are embedded so they can be compared in a shared vector space.
- [Similarity Search, ANN and HNSW](03-rag-retrieval/33-ann-hnsw.md) — Similarity search finds vectors close under a chosen distance. Approximate Nearest Neighbour methods trade exactness for speed. HNSW is a graph-based ANN indexing method.
- [Hybrid Search](03-rag-retrieval/34-hybrid-search.md) — Hybrid search combines lexical keyword search with semantic vector search to find relevant documents.
- [Reranking](03-rag-retrieval/35-reranking.md) — Reranking is a second retrieval stage that reorders an initial candidate set using a more detailed relevance score. Cross-encoders often score a query and passage together.

## 05-tools-agents — Tools, MCP, and Agents

- [Model Context Protocol (MCP)](05-tools-agents/11-model-context-protocol-mcp.md) — MCP is an open protocol that standardises how an AI application connects to external context and capabilities supplied by servers. Servers commonly expose tools, resources and prompt templates. MCP is an integration protocol, not a model or an agent.
- [AI Agents](05-tools-agents/13-ai-agents.md) — An AI agent is a system that uses a model to decide or propose steps toward a goal, often using tools, state and external systems. It may repeat a perceive–decide–act cycle until it finishes, reaches a limit or asks a person for help.
- [Function Calling and Tool Calling](05-tools-agents/38-function-tool-calling.md) — Tool calling lets a model request that an application execute a declared function with structured arguments. The application validates and executes the operation, then returns a result.
- [Agent Loop, Planning and Orchestration](05-tools-agents/39-agent-orchestration.md) — An agent loop repeatedly reads the current state, chooses an action, executes it, observes the result and decides what to do next. Planning decomposes a goal; orchestration coordinates models, tools and workflow state.
- [Memory in AI Applications and Agents](05-tools-agents/40-agent-memory.md) — Memory is application-managed information retained or retrieved across interactions, such as conversation summaries, preferences, task state or external records. It is distinct from model weights and the current context window.
- [Guardrails and Human-in-the-Loop Design](05-tools-agents/41-guardrails-human-review.md) — Guardrails are technical and procedural controls that constrain model inputs, outputs and actions. Human-in-the-loop design asks a person to review or approve selected decisions or actions.
- [Prompt Injection and Untrusted Inputs](05-tools-agents/42-prompt-injection.md) — Prompt injection is an attack where untrusted content attempts to alter model behaviour by including instructions that conflict with the application’s intended instructions. It can arrive directly or through retrieved documents, web pages, emails or tool outputs.

## 06-evaluation-production — Evaluation and Production AI

- [Chain of Thought (CoT)](06-evaluation-production/15-chain-of-thought.md) — Chain-of-thought is a prompting or training approach that encourages intermediate steps for multi-step tasks. A written reasoning trace is not guaranteed to be correct or a faithful explanation of a model’s internal computation.
- [Reasoning Models](06-evaluation-production/16-reasoning-models.md) — A reasoning model is a model or configuration designed to spend additional computation, use intermediate solution steps or call tools to improve performance on complex tasks. Methods vary between systems.
- [Hallucinations and Grounding](06-evaluation-production/43-hallucination-grounding.md) — A hallucination is an output presented as factual but false, unsupported or fabricated. Grounding connects an answer to trusted evidence such as retrieved documents or verified tool results.
- [LLM Evaluation](06-evaluation-production/44-llm-evaluation.md) — LLM evaluation measures whether a model or AI application performs its intended tasks reliably, safely and efficiently using test cases, metrics and human review where needed.
- [RAG Evaluation](06-evaluation-production/45-rag-evaluation.md) — RAG evaluation measures both retrieval and generated-answer quality: whether the system finds the right evidence and whether the answer is relevant and supported by it.
- [Decoding, Temperature and Top-p](06-evaluation-production/46-decoding-temperature-top-p.md) — Decoding selects output tokens from a model probability distribution. Temperature changes distribution sharpness; top-p restricts sampling to a set of likely tokens whose cumulative probability reaches a threshold.
- [Key-Value (KV) Cache](06-evaluation-production/47-kv-cache.md) — A KV cache stores attention keys and values from already processed tokens so an autoregressive model can reuse them rather than recomputing them at each generation step.
- [Inference Serving and Deployment](06-evaluation-production/48-inference-serving.md) — Inference serving is infrastructure that accepts model requests, runs inference and returns results. Deployment includes packaging, scaling, security, monitoring and maintaining the system.
- [Latency, Throughput and Cost Optimisation](06-evaluation-production/49-latency-throughput-cost.md) — Latency is the time a request takes. Throughput is work completed per unit time. Cost optimisation reduces compute, token and operational expense while preserving the required quality and reliability.
- [Exact and Semantic Caching](06-evaluation-production/50-semantic-caching.md) — Caching stores reusable results so repeated requests avoid repeating the full computation. Semantic caching can reuse results for meaningfully similar queries, not only exact text matches.

---

**Total concepts:** 50

[Back to the main README](../README.md)