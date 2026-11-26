---
title: "Selective Synaptic Dampening (SSD) — AAAI 2024"
---

[Fast Machine Unlearning Without Retraining Through Selective Synaptic Dampening (AAAI 2024)](https://arxiv.org/pdf/2308.07707)

Two step parameter modification process using the diagonal of the Fischer Info matrix

- The sensitivity/importance of each parameter near optimal weights is quantified using the diagonal of the FIM, computed efficiently with first-order gradients.
- A parameter is only modified if its importance to the forget set is much higher than the importance on the retain set. Naive pruning of the weights which have non zero importance on the forget set causes forgetting on the retain set too due to parameter sharing.
- It is a sparse method, often modifying only a few parameters.

## Limitations

- Empirical, i.e. no theoretical guarantees
- Scaling to large forgetting datasets has not been tested
- Finite capacity for repeated forgetting requests since it is retraining free and each consecutive unlearning operation causes a permanent, unrecovered reduction in parameter magnitude
