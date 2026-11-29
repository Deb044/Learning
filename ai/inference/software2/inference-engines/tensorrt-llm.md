---
title: "TensorRT-LLM"
---

TensorRT-LLM is NVIDIA’s open-source inference engine. Of the three main options, TensorRT-LLM offers the highest performance and the most
flexibility to expert users.

With the modern PyTorch-based version, TensorRT-LLM
bypasses the intermediate representation of TensorRT and uses PyTorch
directly.

TensorRT-LLM achieves the best performance in large part because it has access to kernels written by NVIDIA engineers, including some closedsource kernels. These handwritten and manually fused kernels offer excellent support for the latest hardware architectures like Hopper and Blackwell and for NVIDIA-specific number formats like NVFP4.

TensorRT-LLM offers a robust implementation of in-flight batching (token level continuous batching), which helps with throughput. It also supports just about every model performance optimization setting there is.

![trtllm](trtllm.png)

Prefer TensorRT-LLM when:
- You are running a well-supported model architecture on a Hopper or later GPU.
- You are willing to do extra engineering work to get the best possible
performance.
- Optionally, you are planning to use NVIDIA Dynamo for serving and
want the most deeply integrated engine.
