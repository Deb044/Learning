---
title: "OOD Robustness"
---

## [Near-Zero Forgetting Is Not Enough: Out-of-Distribution Robustness in Continual Learning of Pretrained VLAs](https://arxiv.org/pdf/2611.31511)

The authors tested performance of Pi 0.5 (fine tuned with LoRA and experience replay) on OOD tasks. The training suites were the 4 suites of LIBERO, and it was tested on LIBERO Plus, which which applies 7 controlled perturbation categories to the original LIBERO tasks (lighting variations, camera viewpoint changes etc.)

**Metrics**: Success Rate (SR), Average Cumulative Accuracy (ACA), and Negative Backward Transfer (NBT, where higher positive values indicate worse forgetting)

Results: In distribution retention was replicated (near zero forgetting) but there was a collapse when evaluated on LIBERO Plus. The mean OOD NBT surged to **+0.40** (Spatial), **+0.48** (Object), **+0.42** (Goal), and **+0.16** (LIBERO-10).

- When evaluating out-of-distribution (OOD) performance on the simpler suites (`Spatial` and `Object`), the model did **not** forget all past tasks smoothly, evenly, or uniformly to zero  
- Instead, while most past tasks collapsed to a 0% success rate under distribution shifts, a few isolated task-checkpoint combinations retained non-trivial performance (Success Rate > 0) 
- These "success spikes" occured at the exact same places. Eg. If the model retained some OOD performance on Task 2 when tested at Checkpoint 6 under altered lighting, **it also retained performance on Task 2 at Checkpoint 6 under camera shifts, background changes, and sensor noise**  
- Because the exact same tasks failed or survived at the exact same training steps across every single perturbation, the failure must be caused by **how the model internally organizes and narrows its representations during continual training**

By measuring CKA drift from task acquisition to the end of continual training across internal modules, the authors located where the breakdown occurs:  
- **Vision Encoder:** Remains comparatively robust, showing almost no gap between in-domain and out-of-domain drift (at most $0.02$ CKA difference)  
- **Multimodal Backbone (VLM)**: Exhibits systematic, low-variance representational drift under domain shifts  
- **Action Expert (Flow-Matching Head)**: Suffers the **largest representational drift** and highest variance between ID and OOD, indicating that the action-generation layers are the most sensitive to accumulated shift  

**Another important finding is that Experience Replay narrows the representational space.**  
As the model repeatedly trains on new tasks alongside past in-domain demonstrations, the policy continually optimises for that narrow data manifold. This preserves in-domain task execution but progressively **erodes the broader zero-shot generalization capabilities** inherited from the foundation model pretraining

**The Linear Probe experiment:**  
Background - A linear probe is an Ordinary Least Squares linear regressor trained directly on top of the model’s **frozen internal features**. Because the probe is strictly linear, it cannot learn complex new features on its own. If a linear probe can accurately predict a physical property, that property **must already be linearly encoded and accessible within the network's latent representation**  

The features were taken from:
- **Multimodal features**: Extracted after the PaliGemma VLM backbone (jointly pooling image and language tokens)
- **Action features**: Extracted from the flow-matching action expert just before the projection layers

What the probes predicted:  
- **3D End-Effector (Wrist) Position**: An easier baseline task, as the robot receives proprioceptive state input
- **3D Manipulated Object Position**: A pure test of visual-semantic understanding and spatial perception, as this cannot be inferred from proprioception and must be extracted from visual observations

The metric used was the R squared score with 5 fold cross validation. A score = 1 indicates perfect decoding, while a negative one indicates worse than guessing the average coordinate.

**Three experiments:**   
- ID - ID (Baseline) This achieved a high score (0.8 to 1).
- ID - OOD (Transfer) This suffered a catastrophic collapse.
- OOD - OOD (Recovery) High score again.

**Conclusion:**  
- **Information is not lost**: If the model had suffered from catastrophic feature erasure, the OOD representations would contain only noise, and the `OOD-OOD` probe would also achieve a negative score.
- Because continual fine-tuning trains the policy solely on the narrow in-domain replay buffer, the latent representation manifold shifts and rotates under OOD perturbations
- The robot's downstream action readout head was trained strictly on in-domain representations. When tested out-of-distribution, it attempts to read the shifted feature manifold as if it were still in-domain, extracting incorrect spatial coordinates and causing physical task failure

