---
title: "Deep Learning Frameworks and Libraries"
---

Deep learning frameworks and libraries are the bridge between working
directly in CUDA and using off-the-shelf inference engines like vLLM.
These libraries are used in both training and inference.

### PyTorch

PyTorch is the industry standard technology underlying both training and inference for
generative AI models.

PyTorch is special because it isn’t just great for training, it’s also
powerful for inference. The step that transforms a model from training to inference is compilation. PyTorch compilation (torch.compile) targets a specific GPU and
performs automatic kernel selection and kernel fusion to ensure optimal
performance.

One limitation is torch.compile can’t fuse plugin kernels like DeepGEMM, FlashAttention, or custom kernels. This limits its utility for LLM inference, where most
kernels are custom.

#### Model File Formats

The dominant file format for serializing model weights is safetensors, created by Hugging Face. Unlike a general format that can execute arbitrary Python code
during deserialization, safetensors only hold tensor data, not executable
code.

Generative AI models have hundreds of gigabytes of weights. These weights are split across dozens of safetensors files. The safetensors format uses memory mapping to ensure that the files are loadable without
allocating the full memory, which makes loading model weights faster and safer.

Another leading format, ONNX (Open Neural Network Exchange), stores weights along with an execution graph for the model. ONNX files are highly portable. With deep integration into PyTorch and support for multiple hardware options, ONNX is a great alternative to safetensors for when you want to store model graphs, not just weights.

Use Safetensors to store or share model weights. Use ONNX to export the model’s computation for an inference runtime (An inference runtime is the software that takes a trained model and inputs, runs the model’s operations on hardware, and returns the outputs)

### ONNX Runtime and TensorRT

ONNX Runtime and TensorRT are high-performance inference runtimes.
PyTorch models can be exported to the ONNX format, which ONNX Runtime can execute directly or TensorRT can compile into a highly optimized engine.

![ONNX](ONNX.png)

The export process looks somewhat like Torch compilation. However, these standards do not support every data structure, type, and operation within PyTorch.

Today, it’s increasingly popular to skip directly from PyTorch to an inference
engine like vLLM or TensorRT-LLM for models that these engines support,
bypassing the intermediate representation step and exporting weights only
as safetensors.

#### Transformers and Diffusers

These libraries by Hugging Face offer reference implementations of
models for inference engineers to learn from and adapt. Its built on PyTorch but not designed to run large scale production inference.

The config.json file that ships with models implemented for transformers and diffusers contains essential information, and the
libraries’ utilities for Hugging Face operations like downloading model weights are widely used.

