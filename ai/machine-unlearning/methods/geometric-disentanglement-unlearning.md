---
title: "Geometric-disentanglement Unlearning — EMNLP 2026"
---

[Geometric-disentanglement Unlearning (EMNLP 2026)](https://arxiv.org/pdf/2511.17100)

- Authors prove mathematically that a parameter update has zero first-order side effect on retained knowledge iff the update direction is orthogonal to the retain-gradient subspace under the optimizer’s geometry
- The method takes the forgetting gradient and splits it into normal and tangential components
- The update is projected onto the retain orthogonal subspace
- If a small portion of the forgetting update naturally helps reduce the retain loss (moving in the same beneficial direction), GU keeps it instead of discarding it

## Limitations

- Under unlearning as often the forget and retain gradients can be similar, and projecting out the parallel component strips away most of the gradient norm
- Every optimization step requires computing separate backward passes for the forget and retain datasets, storing both full gradient tensors simultaneously in VRAM
- The first order orthogonality condition is merely an approximation arising from the Taylor series.
