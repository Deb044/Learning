---
title: "Negative Preference Optimization (NPO) — COLM 2024"
---

[Negative Preference Optimization: From Catastrophic Collapse to Effective Unlearning (2024)](https://arxiv.org/pdf/2404.05868)

- Similar to DPO, NPO formulates unlearning as preference optimization using only negative feedback, removing the need to fabricate artificial positive responses
- NPO loss is strictly bounded below by 0
- NPO-RT adds a supervised retain loss on the retain set

## Limitations

- Theoretically diverges to infinity, though much slower than GA
- Standalone NPO (without the retain loss) degrades model utility
- Architectural mismatch with continuous flow matching action heads (since it has to compute the log likelihood, which works cleanly for discrete autoregressive VLA’s)
