---
title: "VLA-Forget — KnowFM Workshop 2026"
---

[VLA-Forget: Vision-Language-Action Unlearning for Embodied Foundation Models (2026)](https://aclanthology.org/2026.knowfm-1.5.pdf)

Addresses the problem of unsafe data being spread out jointly across the vision encoder, the cross-modal projector and the action backbone.

- Uses LoRA adapters to update parameters in 3 steps : Vision (Weakens the visual triggers of the unwanted target while keeping normal scene perception clear), Projector (Detaches bad visual-to-word connections so the robot stops confusing objects) and Action/Reasoning stage (Erases the physical habit of performing the bad movement in response to the instruction)
- Checks gradients to locate only the specific layers responsible for forgetting.
- Resolves gradient interference between competing retain and forget objectives using PCGrad (Projected Conflicting Gradients) prior to updating adapter weights
- Robust to post training quantization

## Limitations

- No formal unlearning guarantees
- Heavy dependence on dataset construction quality (including the need for a curated boundary dataset)
- The framework has been evaluated on one-off unlearning tasks. Under continual or sequential unlearning requests, accumulating iterative adapter updates introduces tuning overhead and risks destabilising the policy
