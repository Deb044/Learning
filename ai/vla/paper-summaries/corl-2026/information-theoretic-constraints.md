---
title: "Information Theoretic Constraints"
---

## [Information-Theoretic Constraints for Continual Vision-Language-Action Alignment](https://arxiv.org/pdf/2603.13335)

The authors observe that catastrophic forgetting in VLAs is related to the deterioration of cross-modal information structure, where dependencies among visual observations, language instructions, and actions progressively diffuse during continual adaptation.  
Existing continual learning methods fail to preserve such cross-modal information dependencies.

The authors isolated the causal effect of cross modal drift using cross modal attention maps. **Immediately After Learning the Base Task (Task 0)**, the cross-modal attention maps show compact, high-response heatmaps focused precisely on instruction-relevant objects. Later after CL and re-evaluating the model on Task 0 , there is severe attention diffusion. High-response regions fragment and diffuse away from the target objects into irrelevant background textures.

**Why previous CL methods fail:**
- **Experience Replay**: Replaying historical raw trajectories approximates past *marginal* data distributions, but raw data recovery alone is insufficient to reconstruct or protect fine-grained cross-modal alignments
- **Parameter Regularisation (e.g., EWC)**: Imposing quadratic penalties via the Fisher Information Matrix restricts parameter movement, but is too rigid to accommodate non-stationary semantic shifts across multimodal spaces.
- **Architectural Expansion**: Isolating parameters prevents weight interference, but prevents the sharing of multimodal dependencies needed for generalized behavior.

**Approach:** Info-VLA adopts a teacher–student replay distillation architecture5. When training on task k, a copy of the model from stage k-1 is frozen as a teacher to supervise the active student model. To maintain stability, the multimodal vision-language backbone is kept frozen while updating only the flow-matching action head.  
Two objectives are introduced:
- **Replay Anchor Contrastive Learning:** Separate task representations in latent space and prevent incoming task updates from overwriting historical representation coordinates.
- **Cross Modal Mutual Information:** Maximizes mutual information between the teacher's vision-language representations and student's representations. Pure mutual information maximization can lead to degenerate, overly sharp marginal distributions so the authors add an explicit marginal alignment term.

**Experimental Setup:** Pi 0.5 with an extremely compact memory buffer (storing only a single trajectory per task). Tested on LIBERO-Long and LIBERO-Goal. Compared against sequential fine tuning, EWC and standard ER.

**Results:** Better performance on both datasets. Cross-attention visualizations show that Info-VLA prevents attention diffusion across tasks, maintaining tight, focused heatmaps on task-relevant objects matching the base stage. Ablations show that removal of either RAC or CMI hurts performance.