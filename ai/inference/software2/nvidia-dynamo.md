---
title: "NVIDIA Dynamo"
---

NVIDIA Dynamo is a distributed system for model serving first announced at NVIDIA GTC in March 2025.

Dynamo works with every inference engine – vLLM, SGLang, and TensorRT-LLM – as backends, with Dynamo itself providing an orchestration
layer for large-scale deployments. 

Dynamo provides support for essential model performance techniques:
- **KV cache re-use:** Retaining KV information between requests and
routing requests based on prefix match.
- **Disaggregation:** Separating prefill and decode onto individually optimized engines with independent scaling.
- **Multi-node parallelism:** Optionally using two or more nodes of GPUs
in a single replica for a model, usually with Expert Parallelism.

As a general principle, the more scale you have, the more tools and techniques there are available to you for inference optimization.

Dynamo is built for scale: big models, big traffic. It excels at serving foundation models like the trillion-parameter Kimi family to a large number of
concurrent users. For smaller models, Dynamo can still offer moderate performance improvements on large-scale deployments.

When building an inference API for a built-from scratch foundation model or serving an open model in a high-usage product, Dynamo is a great choice.

However unless you’re operating with enough volume for disaggregation and KV-aware routing to matter, Dynamo will be unnecessary work and excess overhead. In these cases, you can use inference engines directly.