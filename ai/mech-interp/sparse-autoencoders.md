---
title: "Sparse Autoencoders"
---

### [Stanford Notes](https://web.stanford.edu/class/cs294a/sparseAutoencoder.pdf)

SAE's are neural networks trained to reconstruct it's input through a wide hidden layer. The number of hidden units can be larger than the number of features. A sparsity penalty term is added, so the total loss is simply the normal backprop loss + the sparsity penalty.

Standard orthogonal decompositions (like PCA or SVD) fail here because they force basis vectors to be perpendicular, thus converting even the non-orthogonal features into linear mixtures. An SAE recovers the underlying non-orthogonal basis by exploiting sparsity.

The expansion ratio is the ratio of the SAE's dictionary width to the number of input dimensions. LLM interpretability usally uses ER of 4x to 32x, while for VLA's an ER of 1 has been found to be optimal (0.5 for OpenVLA)

The TopK Sparse Autoencoder replaces the soft L1 sparsity penalty of standard SAEs with a hard bottleneck: for every input activation vector, it keeps only the $k$ largest positive latent activations and zeroes out all remaining $m - k$ latents.