---
title: "Benchmarking"
---

Benchmarking is an essential part of model performance optimization.
Without precise, accurate performance benchmarks, there’s no way of
knowing if your optimizations are actually working.

A high-quality benchmark simulates real life as closely as possible. The best benchmark is to shadow real-world production traffic onto the system you are testing. Shadowing is the process of copying incoming requests
onto the test system so that you can benchmark its performance without
affecting the original request.

If you can’t shadow real usage, you’ll need to simulate it. LLM performance
is affected by a number of factors. When simulating traffic, you need to
match your expected production workload on multiple dimensions:
- **Sequence lengths:** Time to first token and memory usage rely on the
input sequence length (ISL) and output sequence length (OSL) (the number of tokens in the prompt and response)
- **Volume and pattern of traffic:** Batching and server load depend on
the number of concurrent requests. Jitter traffic to mimic real usage.
- **Request contents:** The actual prompt within each request affects performance factors like cache hit rate and draft token acceptance.
- **Input parameters:** Settings like temperature and reasoning effort that
affect inference should be set to their anticipated production values.

### Performance Benchmarking Tooling

A few common tools:
- **SGLang Genai-bench:** A CLI and dashboard by the SGLang team for
benchmarking models deployed with any inference framework.
- **NVIDIA GenAI-Perf:** A client-side tool by NVIDIA for measuring latency
and throughput on varied traffic.
- **Locust:** An open-source load-testing tool, not specific to generative AI
systems, that simulates as many as millions of simultaneous users.

Another great tool for benchmarking is open-source evals datasets: from
general evals like MMLU and gsm8k to domain-specific evals like SWEbench.

When possible, choose an eval dataset that matches the expected use
of your production system.

### Performance Benchmarking Tips

Make sure your benchmarks send enough traffic to get a good read on performance without being swayed by outliers. When in doubt, run a benchmark multiple times and average the results.

Before you do any performance optimization work, start with a solid baseline benchmark. As you test optimizations, keep a consistent configuration in your benchmarking setup, and test each optimization individually as well
as collectively to fully understand what is driving performance improvement. In some cases, optimizations can work against each other, eg. trying to run speculative decoding with large batch sizes.

Change one variable at a time to ensure that you are getting clear results.

### Profiling Performance

Profiling is one click deeper than benchmarking. Where a benchmark gives a single figure (e.g., the P90 TTFT is 350 ms), a profiling tool shows where each of those milliseconds was spent in the inference process. Benchmarking tells you how your system is performing; profiling tells you
why it’s performing that way.

Most inference engineers won’t need to do profiling as part of their daily Work. When using an already high-performance tool like the inference engine TensorRT-LLM, your workflow is a cycle of configuration and
benchmarking – profiling would be extraneous.

Popular profiling tools for inference:
- **PyTorch Profiler:** An easy-to-use profiling library for capturing step-bystep performance metrics (CPU time, GPU time, memory usage) during inference.
- **NVIDIA Nsight Systems (NSys):** A featureful but complex tool for
GPU and CPU sampling and tracing that provides system-wide analysis across multiple GPUs and their interconnects.
- **NVIDIA Nsight Compute (NCU):** A profiling utility and CLI for in-depth
analysis of individual CUDA kernels on both compute and memory usage.

In addition, frameworks like TensorFlow and TensorRT ship with their own built-in profilers.

Profilers are valuable because they give you granular information about compute and memory usage, which guides your optimization work toward improving the most expensive steps in your inference pipeline.

Eg. using PyTorch Profiler you might find that activation functions are taking an unusually long time due to excess memory reads, and figure out how to write a fused kernel that runs activations alongside attention to prevent the excess reads. Then, you would insert that new kernel into
your PyTorch code and re-run system-level benchmarks to see if you’ve achieved your latency targets.

Together, profiling and benchmarking give you the information you need
to improve system performance and, eventually, the confidence to deploy
your optimizations in production.
