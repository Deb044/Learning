---
title: "SGLang"
---

SGLang’s unique angle on the problem of model serving is expressed in
its developer experience, which pairs a fast backend runtime with a flexible frontend language. In practice, that means you can choose individual
components of your engine for deep customization without needing to
rewrite everything else from scratch.

SGLang supports both NVIDIA and AMD GPUs, and has strong day-zero
support for a wide range of models. SGLang works closely with labs like
DeepSeek, Qwen, Kimi, and Z AI to release optimized implementations of
new architectural features like DeepSeek’s Multi-Latent Attention.

![SGLang](SGLang.png)

SGLang also supports image and video generation model inference via
SGLang Diffusion. It introduces a pipeline abstraction which orchestrates
a number of stages. This flexible approach maps closely to the architecture of image and video generation models. For performance, SGLang Diffusion adds support for various diffusion-specific parallelism methods
and re-uses the scheduler and optimized kernels from the main SGLang package.

Prefer SGLang when:
- You want excellent out-of-the-box throughput with decent latency on
large MoE models like DeepSeek and Kimi.
- You want the inference engine experience for image and video generation models.
- You want control and customization.