---
title: "Representation Misdirection for Unlearning (RMU) — ICML 2024"
---

[Representation Misdirection for Unlearning (RMU)](https://arxiv.org/pdf/2408.06223)

[Original RMU paper, The WMDP Benchmark (ICML 2024)](https://proceedings.mlr.press/v235/li24bc.html)

Operates directly on a model’s hidden layer representations. Fine tunes the weights of a hidden layer l with a forget loss and a retain loss.

Forget loss - steers the layer activations towards a fixed, scaled random unit vector. This causes the output logits of subsequent tokens to have increased variance, causing the model to produce random outputs on the forget set.

Retain loss - Anchor the weights to the original ones with a L2 penalty.

Limitations: This method works well only in earlier layers. Also, supervised fine tuning on unlearnt knowledge results in relearning.
