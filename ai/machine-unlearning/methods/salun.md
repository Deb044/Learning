---
title: "SaLUn — ICLR 2024"
---

[SALUN: EMPOWERING MACHINE UNLEARNING VIA GRADIENT-BASED WEIGHT SALIENCY IN BOTH IMAGE CLASSIFICATION AND GENERATION (ICLR 2024)](https://arxiv.org/pdf/2310.12508)

Optimizes only a sparse subset of influential model weights.

- Evaluates the gradient of the forget loss on the forget set. Forgetting loss can be cross entropy on the forget set for classification and MSE on the forget set for a generation task.
- Parameter updates are applied only to “salient” weights. The other weights remain frozen.
- A weight is considered salient if the magnitude of its gradient with respect to a forgetting loss on the target forget dataset exceeds a specified threshold (usually median of the absolute gradient vector. However this may change in certain scenarios, if the volume of data is very large then we prefer more sparsity and hence a larger threshold)
- Often combined with Random Labelling for better performance

## Limitations

- Dependent on the threshold and retain data
- Assumes that knowledge of the forget set is localized to a sparse subset of weights distinct from the retain set. This does not hold in the case of VLA’s.
- Shallow forgetting and Post quantization recovery
