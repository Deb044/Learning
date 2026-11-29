---
title: "vLLM"
---

vLLM’s best selling point is its broad support. It supports the most hardware options – NVIDIA, AMD, and Intel GPUs along with Google TPUs, as well as the most models and architectures.

vLLM also supports
multimodal inference via vLLM Omni, which extends the engine to support
image, audio, and video inputs and outputs.

One of the core principles of inference engineering is that the more
constraints you can introduce, the better performance you can achieve.
vLLM’s broad platform can achieve impressive performance results when
properly confi gured, but it sometimes falls short of the highest-end performance possible with narrow frameworks like TensorRT-LLM.

A vLLM inference example on 8 GPUs:
![vLLM](vLLM.png)

Prefer vLLM when:
- You want to quickly stand up a model server that will offer solid performance out of the box for almost any open model.
- You want to run an “Omni” model with multiple input and output modalities.
- You are using a smaller GPU or older architecture where TensorRT-LLM
offers few performance benefi ts.
