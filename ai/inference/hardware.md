---
title: "Hardware"
---

Inference engineering relies on accelerators: powerful hardware designed to load terabytes of data and perform trillions of operations per second. The most common type of accelerator for inference is the GPU, and the market leader in GPUs for inference is NVIDIA. 

Across vendors, there are three types of GPUs on the market:
- **Datacenter GPUs:** Racked servers with interconnected high-performance GPUs. Example: NVIDIA B200
- **Workstation GPUs:** Individual desktop GPUs for professional workflows. Example: NVIDIA RTX Pro 6000.
- **Personal computing GPUs:** Individual desktop GPUs for everyday
use. Example: NVIDIA GeForce RTX 5090.
 
Inference at a large scale uses datacenter GPUs mounted on racks: refrigerator-sized chassis with standardized power, networking, and cooling.

Datacenter GPUs like the NVIDIA B200 offer the highest individual performance, but more importantly, include high-bandwidth GPU-to-GPU interconnects.  

Most inference engineers use cloud GPUs (GPUs rented in someone else's datacenter).

### GPU Architecture

GPUs are throughput machines. Where CPUs are great at complex sequential execution, GPUs are designed for simple, massively parallel
workloads, i.e. they're great at performing one uniform operation on thousands of independent pieces of data.

#### Compute

GPUs have Streaming Multiprocessors (SMs), while each SM contains multiple cores. There are three types of compute in GPUs:
- **CUDA Core:** Operates on individual numbers (scalars).
- **Tensor Core:** Operates on vectors and matrices
- **Special Function Unit (SFU):** Accelerates certain mathematical operations like sin, cos, and log.

When measuring GPU compute for inference, measure in terms of Tensor
Core compute. SFUs are essential for softmax, but Tensor Cores are
responsible for Matrix Multiply and Accumulate (MMA) instructions, which
are foundational to inference.

A CPU has dozens to hundreds of threads, GPUs have tens to hundreds of thousands of threads that can work concurrently, switch tasks in a single clock cycle, and execute simple instructions in parallel.  

Compute is measured in FLOPS. A spec sheet has two measurements for Tensor Core compute:
- **Dense:** The raw fl oating-point operations per second if every element
of the tensor is used.
- **Sparse:** In tensors with 2:4 structured sparsity, where 50 percent of the
values are 0, Tensor Cores can skip multiplication by 0.

A GPU’s FLOPS at a given precision with sparsity are often (but not always)
double that of dense operations at the same precision. By default, inference is dense, so  the dense metric is generally more important.

FLOPS generally double with each halving of precision. A GPU capable of
one petaFLOPS on 16-bit numbers will be able to do two petaFLOPS on
8-bit numbers. This is relevant for inference, a comparision of FLOPS across GPUs at identical precisions is a good step.

For compute bound workflows eg. LLM Prefill, Image and Video generation use the accelerator that offers more FLOPS.

### Memory and Caches

GPUs contain high-speed onboard memory called VRAM, often containing dozens or hundreds of gigabytes. There are two types of memory on any chip (CPU or GPU):
- **DRAM (Dynamic RAM):** General-purpose off-chip memory denominated in gigabytes.
- **SRAM (Static RAM):** Faster, more expensive, on-chip memory denominated in kilobytes or megabytes.

VRAM is a type of DRAM. GPUs also feature SRAM on-chip in the form
of caches. GPUs have three levels of cache:
- **L0:** Instruction cache for a single Tensor Core.
- **L1:** Shared memory per SM.
- **L2:** Global cache across SMs. 

VRAM bandwidth measures the peak transfer rate between GPU cores and VRAM via the memory bus. In practice, this determines how quickly VRAM can supply data into the GPU’s cache hierarchy.

An H100 GPU has 256 KB of L1 cache per Streaming Multiprocessor and
50 MB total L2 cache on chip.

![GPU](GPU.png)

The total amount of VRAM on a GPU limits the size of the model you can
load onto it. The VRAM should hold the model weights, plus at least 50
percent headroom for KV cache (more for long context, high batch sizes,
or video generation models).

### GPU Architecture Generations

![GPU_Generations](GPUGen.png)

For years, training AI models was the primary use for GPUs. Now, with
inference rising as the dominant use case, the latest architectures are
introducing inference-focused features.

Inference engineers generally
work within the three to five most recent generations of GPUs.

The Hopper and Blackwell architectures offer low-precision Tensor Cores, high-bandwidth memory, and inference-focused features, while Lovelace GPUs are used for low-cost inference on small models.

#### Hopper GPUs

![Hopper](Hopper.png)

Hopper introduces support for FP8. FP8 Tensor Cores are twice as fast as FP16 Tensor Cores, and moving FP8 values around takes half as much memory bandwidth.

The Hopper architecture adds fourth-generation Tensor Cores within more and faster Streaming Multiprocessors than previous generations. Alongside dynamic programming instructions, thread block clusters, and distributed shared memory, Hopper GPUs give CUDA engineers more
tools for writing high-performance kernels (eg. FlashAttention 3)

The H100 and H200 GPUs are among the most widely used inference
accelerators, and for good reason. The Hopper architecture is new enough
to be performant but established enough for industry-wide support and
highly optimized kernels, and H100 and H200 GPUs are right-sized for
common workloads across all modalities.

#### Ada Lovelace GPUs

![AdaLovelace](AdaLovelace.png)

It was released 6 months after Hopper. Where Hopper is focused on AI applications, Lovelace GPUs are more
graphics oriented. Lovelace GPUs do not support NVLink interconnect.
This is a major limitation. Nodes with eight Hopper or Blackwell GPUs
use these high-bandwidth interconnects for efficient parallelism. Lovelace
GPUs must be used individually or via inefficient parallelism methods like
Pipeline Parallelism.  

L4 GPUs can be a cheap and convenient way to run small models for modalities like text embeddings and computer vision.

L40 GPUs generally aren’t a great choice for inference. For the same memory footprint, multi-instance GPUs offer much higher compute and memory bandwidth on fractional H100s.

#### Blackwell GPUs 

![Blackwell](Blackwell.png)

First released in Nov 2024 with the B200.  
Where Hopper introduced FP8, Blackwell goes further in low-precision
computing with FP4, plus a set of microscaling formats (MXFP8, MXFP4, NVFP4) for better quality retention during
inference. 

Blackwell builds on Hopper’s asynchronous programming paradigm with
more features for loading and storing between tensor and global memory. 

The B200 and B300 are the new gold standard for inference, offering the highest performance for large language models and demanding workloads like video generation.

#### Rubin GPUs

The Rubin architecture uses HBM4, an upgrade from the HBM3 and HBM3e that has powered the last few generations of GPUs. Inference
tasks like LLM decode that are bound on memory bandwidth will benefit from this higher-throughput VRAM.
Rubin also introduces the new CPX, a separate chip that’s built for compute-bound tasks like LLM prefill. 

### Grace and Vera CPUs

Grace CPUs use NVIDIA NVLink Chip to Chip for
up to 900 GB/s bi-directional bandwidth between the CPU and GPU memory.

![GraceCPU](GraceCPU.png)

This CPU-to-GPU interconnect is several times faster than PCIe or other standard connections between CPUs and GPUs.

Some inference setups call for offloading important information like LoRA
fine-tune weights and KV caches from previous inference calls to CPU
memory, which is far larger than GPU memory. With Grace CPUs, this
information can be retrieved much faster.

### Instances

The atomic unit of GPU allocation on the cloud is an instance. An instance
is a virtual machine that includes:
- **GPUs (device):** One or more GPUs for inference tasks.
- **CPUs (host):** General-purpose compute for any tasks that don’t run on
the GPU.
- **Memory (host memory):** General-purpose memory for CPU operations
(traditional RAM).
- **Storage:** Disk memory for loading and storing large files.
- **Networking:** Physical network connections to the datacenter and eventually the public internet.
- **Interconnect:** Physical GPU-to-GPU and node-to-node connections
for running on multiple GPUs at once.

Depending on your cloud provider, instances vary in compute, memory, storage, and interconnect. When provisioning instances, it’s essential to understand exactly what
you’re getting. Any component of the instance, not just the GPU, could
present a bottleneck or failure point during inference.

#### Multi-GPU Instances

Often, a model is too big to run on a single GPU, or inference engineerswant to use multiple GPUs together to improve performance.

The standard unit for GPUs is a node, which contains eight individual GPUs. These GPUs are connected together via two systems:
- **NVLink:** A one-to-one communication layer between GPUs, up to 1800
GB/s on Blackwell and 900 GB/s on Hopper.
- **NVSwitch:** An all-to-all communication layer on top of NVLink for coordination among all GPUs in a node.

These high-bandwidth interconnects make it possible to spread inference
on a single model across multiple GPUs, up to a full 8-GPU node.

Running extremely demanding inference workloads on more than eight GPUs requires a high-bandwidth interconnect between nodes. The standard in node-to-node interconnect for NVIDIA GPUs is InfiniBand.

InfiniBand is much slower than NVLink, with specs up to 400 Gb/s per Network Interface Controller (The hardware that connects a GPU server to the InfiniBand network so it can exchange data with other servers). But it’s the fastest node-to-node interconnect on the market – Ethernet maxes out at 100 Gb/s per NIC.

![Multi_GPU_Instances](Multi_GPU_Instances.png)

When working with multi-GPU and multi-node systems, keep relative bandwidths in mind. When an interconnect like NVLink is an order of magnitude faster than InfiniBand, it can handle far more data before becoming a bottleneck.

### Multi-Instance GPUs

Sometimes, inference engineers run into the opposite problem: the GPU is too big for the model.

For models with a couple of billion parameters or fewer, it’s hard to utilize GPUs like the H100 or B200 effectively. Even with large batch sizes, valuable GPU resources are wasted.

Multi-instance GPU (MIG) is a hardware-level capability in larger GPUs. These GPUs can be split into as many as seven pieces. These fractional GPUs also receive a slice of
CPU, RAM, storage, and other resources required to form an instance.

![Multi_Instance_GPU](Multi_Instance_GPU.png)

### Local Inference

Running AI model inference directly on the end user’s device rather than on a centralized server. Advantages:
- Zero network latency
- Independence
- Impoved privacy
- Cheaper

Weaknesses:
- Hardware limitations 
- Thermal constraints
- Battery life

### Desktop Inference

Increasingly, Apple is the leader in the desktop inference market. Apple’s
custom M-series CPUs and GPUs draw from a single unified memory, giving inference on GPUs access to far more memory, albeit at slower speeds.

![AppleNVIDIA](AppleNVIDIA.png)

The increased popularity of Mixture of Experts is also a tailwind for desktop inference. These models have fewer active parameters, meaning that
3.5.2 Mobile Inference 91
an individual user’s single request only touches a fraction of the model’s
total weights.

#### Mobile Inference

Mobile devices have extremely limited hardware capabilities and battery capacities, making inference even more challenging. Even high-end phones struggle to run models with more than one or two billion parameters.

Still, some modalities are well-suited for edge inference on phones. For
example, transcription and speech synthesis models are latency-sensitive,
and some models are small enough to run in real time on modern phones. 
