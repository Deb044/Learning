---
title: "CUDA"
---

Software iteration is much faster compared to hardware release cycles.  

The software technologies are presented in increasing levels of abstraction. Most inference engineering today happens at the higher levels of abstraction, configuring and deploying inference engines and orchestrating inference across multiple GPUs. 

CUDA (Compute Unified Device Architecture) is how you write code to run on NVIDIA GPUs. Some of its component parts:
- **CUDA kernel:** A user-defined function that executes parallelized code
on the GPU.
- **CUDA graph:** A directed acyclic graph (DAG) of kernels and other GPU
operations for optimizing repeated workflows.
- **CUDA driver:** A low-level interface between the application and the
GPU hardware to manage memory and execution.
- **CUDA runtime:** A developer-facing API for launching kernels and managing memory.

CUDA is not a programming language. Instead, CUDA programs are specified in a programming language, most often C++, then compiled into
separate CPU and GPU code by a compiler like nvcc.

Eg. A snippet of CUDA that doubles each value in an array

![CUDA](CUDA.png)

Ordinarily, on a CPU, this function would run in linear time, with each element in the array being doubled sequentially. But on a GPU, thousands of elements can be processed simultaneously, making this function much
more efficient.

Writing CUDA kernels shifts inference engineering from thinking about algorithms to thinking about implementations.

### CUDA Kernels for Inference

Writing CUDA kernels does not mean building from scratch. 

There are pre-existing libraries that can be used for common workflows. cuBLAS (BLAS is a specification for common linear algebra operations), cuDNN (provides primitives for neural networks).

Within BLAS, the most frequently used operation in inference is GEMM
(General Matrix-Matrix Multiplication). Every linear layer in a model uses matrix multiplication, and cuBLAS provides a strong starting point. As operations like
GEMM are so essential for inference, you may need more fine-grained
control. You might write different GEMM kernels for matrices of different
shapes or to better run on specific GPU architectures.

Additional templates:
- **CUTLASS:** Provides building blocks for writing high-performance kernels.
- **CuTe:** Introduces abstractions for tiled tensor operations for recent architectures.
-  **FlashInfer:** A library with high-performance implementations of kernels for LLM inference.

### CUDA Kernel Selection

Kernel selection is choosing the best kernel from a range of options. It is an important part of inference optimization.

Kernel implementations are highly specialized, often having hard-coded values based on the memory bandwidth or the number or layout of Tensor Cores on a given GPU.

A kernel written for an H100 will likely fail to take advantage of the architecture and extra memory of a B200, while a kernel written for that B200 could be backwards incompatible with the previous-generation Hopper architecture.

Most kernel selection is automatic. Deep learning frameworks and inference engines have pre-configured kernels for various architectures, while PyTorch and TensorRT-LLM include automatic kernel selection in their
compilation steps.

However, you might manually choose a few kernels for essential algorithms to speed up inference.

### Reducing Memory Accesses with Kernel Fusion

Running two different kernels back-to-back on the same data results in wasted reads from and writes to memory. Kernel fusion is the process of taking two or more kernels and re-implementing them into a single kernel that handles both operations.

Kernel fusion can be an automatic or a manual process. Compilers can identify straightforward fusion opportunities and automatically create fused kernels. But more sophisticated algorithms, like FlashAttention, require handwritten fused kernels.

