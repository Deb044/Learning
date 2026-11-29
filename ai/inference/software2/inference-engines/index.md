---
title: "Inference Engines"
---

An inference engine is the software that runs a trained model on new inputs. Eg. for an LLM, it takes prompt tokens and manages the work needed to generate output tokens efficiently on the available hardware.

There are three competitive inference engines on the market: vLLM, SGLang, and TensorRT-LLM. These frameworks offer good out-of-the-box performance for LLMs and other modalities with similar architectures.

Inference engines are powerful because they are configurable. Working
with pre-optimized components at a higher level of abstraction, inference
engineers can spend their time testing combinations of techniques rather
than repeating routine implementations.

![Comparision](Comparision.png)

Inference engineers should be familiar with all three and select
on a deployment-by-deployment basis.
