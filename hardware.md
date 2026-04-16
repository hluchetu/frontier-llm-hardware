---
layout: default
title: "Why We Can't Run Frontier Open-Weight LLMs on Personal Computers"
description: "Memory capacity gets the headlines, but memory bandwidth is the real reason frontier open-weight models won't run on personal hardware — and what you can actually run instead"
---

# Why We Can't Run Frontier Open-Weight LLMs on Personal Computers

A modern GPU can deliver enormous amounts of compute on paper. Models like Gemma 4 31B are open-weight and publicly downloadable. So why can't most of us run frontier models comfortably on a personal computer? The answer is not just that the models are large. It is that running them requires far more memory capacity and memory bandwidth than consumer machines are built to provide. Frontier LLM inference is limited not only by compute, but by how quickly the system can move tens or hundreds of gigabytes of weights and cached state through the hardware, token after token.

## What happens when a model generates one token

To understand why consumer hardware falls short, it helps to see what the hardware is actually doing during inference.

```mermaid
flowchart TB
    A["CPU"]:::cpu
    B["System RAM / Unified Memory<br/>Model Weights"]:::memory
    subgraph GPU["GPU"]
        C["Fast On-Chip Memory"]:::cache
        D["Compute Units"]:::gpu
    end
    E["Next Token"]:::output

    A --> D
    B --> C
    C --> D
    D --> E
    E --> D

    classDef cpu fill:#e5e7eb,stroke:#6b7280,color:#111827
    classDef memory fill:#fde68a,stroke:#d97706,color:#111827
    classDef cache fill:#bfdbfe,stroke:#2563eb,color:#111827
    classDef gpu fill:#c7d2fe,stroke:#4338ca,color:#111827
    classDef output fill:#bbf7d0,stroke:#16a34a,color:#111827
```

A large language model is mostly a huge collection of learned weights arranged across many layers. When you send in a prompt, the model passes that input through those layers to predict the next token. The problem is that frontier models have far too many weights to fit inside the chip's small pool of very fast memory, so they have to live in larger system or GPU memory instead.

This is where consumer hardware runs into limits. Modern personal computers do have powerful GPUs, and systems like Apple's M-series chips even give the CPU and GPU access to a shared pool of high-bandwidth unified memory. But frontier models still need memory capacity and memory bandwidth at a scale most personal machines cannot provide comfortably. As the model runs, the hardware has to keep moving weights into the processor layer by layer. And because LLMs generate text one token at a time, that work repeats again and again.

Take Llama 3.1 405B as an example. It is an open-weight dense model with 405 billion parameters. In FP16, the weights alone would require roughly 810 GB of memory. That is already far beyond what a personal computer can hold. And even if a machine could store it, it would still need to move those weights through the hardware fast enough to generate tokens at a usable speed.

## Memory capacity is only half the problem

Memory capacity tells you whether a model can fit on a machine at all. Memory bandwidth tells you whether the machine can keep that model running at a usable speed once it fits.

That difference matters because LLMs do not generate an entire response in one shot. They generate one token at a time. For each token, the hardware has to work through the model's layers again, feeding weights into the processor fast enough to keep generation going. If memory cannot supply data quickly enough, the processor waits.

To make this concrete: an Apple M3 Max — one of the best consumer chips available — has around 400 GB/s of memory bandwidth. An NVIDIA H100 in a datacenter has 3.35 TB/s. That is more than an 8× gap, before accounting for the fact that the H100 also has far more memory capacity. The problem is not that consumer chips are slow. It is that the gap between what frontier models need and what a personal machine can provide is very wide.

This is why local inference can fail in two different ways. A frontier model may not fit in memory at all. Or it may fit only after quantization or offloading, but still run too slowly to be practical because the machine cannot move the data fast enough.

## What you can actually run locally

That does not mean local inference is out of reach. The most popular local-friendly families today are Qwen, Gemma, Llama, and Phi. People usually run them through Ollama, LM Studio, or llama.cpp, and on Apple Silicon a lot of developers use MLX. The smallest models in these families can run on ordinary laptops, mini PCs, and in some cases even phones, while the larger ones still need 32 GB or 64 GB-class machines to feel comfortable.

Google's Gemma 3n is a good example of how far local models have come. The E2B version is designed for low-resource devices and, according to Hugging Face's Gemma 3n release notes, can run with as little as 2 GB of GPU memory. Qwen and Llama also have small local-friendly variants, while Phi remains one of the most common choices when people want a compact model for laptops. These models are what make local AI practical today. They are not frontier models, but they are often good enough for chat, summarization, extraction, coding help, and offline workflows.

The downside is quality and headroom. Small local models are cheaper and easier to run, but they usually know less, reason less reliably, and break down sooner on long, multi-step tasks. They are also more sensitive to quantization, weaker at tool use, and less dependable when the prompt gets complicated. That is the real tradeoff: local models buy privacy, cost control, and speed on your own machine, but they do not yet replace frontier models for the hardest work.

---

So why can't you run a frontier open-weight model on a personal computer? Because the hardware gap is not about processor speed — it is about memory. Frontier models need hundreds of gigabytes of capacity just to load, and then need to move that data through the hardware at speeds consumer machines cannot sustain. The chips that make it possible are not in laptops. They are in data centers, behind APIs.

What you can run locally is a different and still genuinely useful class of models. They are smaller, faster, and increasingly capable for everyday tasks. But knowing the difference — and why it exists — is what lets you make the right call about when to run locally and when to reach for an API.
