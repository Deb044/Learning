---
title: "Introduction"
---

## Closed vs Open Models

**Closed Models:** A proprietary model where weights are unavailable to the public, like GPT-6.2 or Claude Opus 5.5.

**Open model:** A model where weights are publicly available, like Llama
or DeepSeek, usually released under the MIT license or a similar permissive license

Until December 2024, there was a meaningful gap in intelligence between
closed and open models. When DeepSeek V3 and R1 were released, that
gap disappeared.  
Today, new closed models are matched by open models within months if not weeks.  
Many fine-tune open models to cross capability thresholds faster and even exceed closed model quality for a specific product or domain.

![ClosedvsOpen](ClosedvOpen.png)

Switching to open models unlocks the opportunity to use inference engineering to make the models powering AI products better in new dimensions:
- **Latency:** Closed model APIs are built for throughput, but open models can be optimized for real-time applications.
- **Availability:** While APIs for GPT and Claude are stuck at two nines of uptime (99%), it’s possible to achieve four nines or better with dedicated deployments of open models.
- **Cost:** Open models are often at least 80 percent less expensive at
scale. A dedicated deployment charges mainly for GPU usage, while with closed models one can incur relatively heavy API charges.  

## What is Inference?  

Inference is the second phase in a generative AI model’s lifecycle.
- **Training:** The process of learning model weights from data.
- **Inference:** Serving generative AI models in production.

Inference for classic ML models is relatively straightforward. Inference for models built with tools like XGBoost can be run on lightweight CPUs with a simple software stack.  
In contrast, inference for generative AI models is complex. Doing inference well
requires three layers:
- **Runtime:** Optimizing the performance of a single model on a single
GPU-backed instance.
- **Infrastructure:** Scaling across clusters, regions, and clouds without
creating silos while maintaining excellent uptime.
- **Tooling:** Providing engineers working on inference with the right level
of abstraction to balance control with productivity.

![Inference_Stack](Inference_Stack.png)

### The Runtime Layer

It is responsible for ensuring that an individual model
running on a GPU (or across several GPUs in a single instance) is running
as performantly and efficiently as possible.  
This layer depends on a sophisticated software stack, from CUDA to
PyTorch to inference engines like vLLM, SGLang, and TensorRT-LLM.
Low-level optimization is important, with kernels like FlashAttention delivering significant performance gains.  

The runtime layer relies on a number of model performance techniques
that apply new research to the unique challenges of inference on generative AI models. Some of these are **batching, caching, quantization, speculation, parallelism and disaggregation.**  

These model performance techniques are used for models of all modalities, not just LLMs. Modalities like vision language models, embedding models, automatic speech recognition, speech synthesis, image generation, and video generation extend the capabilities of AI systems and require their own inference optimizations.  

However these runtime optimizations are not enough. No matter how performant a
single instance of a model server is, it will eventually receive more traffic
than it can handle. This is where the next layer, the infrastructure layer comes in.  

### The Infrastructure Layer  

The nature of infrastructure problems changes with each level of scale.
At first, the problems are around autoscaling: knowing when to add and
remove replicas and figuring out how to do so quickly.  

Past a certain scale, generally a few hundred GPUs, infrastructure problems are defined by capacity. To get access to enough GPUs, inference engineers begin spreading workloads across multiple regions and multiple
cloud providers.  

This quickly leads to silos, where models in one cluster may be starved for resources while other clusters have unused capacity. The final level of scale in infrastructure is a global system that treats all available resources as a single unified pool of compute.  

Once these runtime and infrastructure capabilities are built, they need to
be presented at the appropriate level of abstraction. Teams building inference need to consider what tooling and developer experience to provide as the critical third layer in a complete inference platform.  

### The Tooling Layer  

Developer experience is subjective. For inference, one extreme is the
black box: give a platform model weights, get back an API. At the other extreme is providing only basic constructs for compute, network, disk, and so forth.  
  
The right developer experience is somewhere in the middle, where inference engineers have enough control to run mission-critical inference confidently, but enough abstraction to work productively.