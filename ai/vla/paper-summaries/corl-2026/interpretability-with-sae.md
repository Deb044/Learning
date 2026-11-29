---
title: "Interpretability with SAE"
---

## [Sparse Autoencoders Reveal Interpretable and Steerable Features in VLA Models](https://arxiv.org/pdf/2603.19183)

The authors use TopK architecture of SAE's with AuxK auxillary loss.  
Expansion Ratio = 1 (0.5 for OpenVLA)  

Evaluation was done on LIBERO and real world DROID.  

The paper finds interpetable features by training SAE's on the dense residual-stream activations of models like $\pi_{0.5}$ and OpenVLA, the authors disentangle superimposed activations into human-interpretable directions. 

- In a rigorous random sampling protocol across different layers and architectures, **79.2% of sampled SAE features (95 out of 120) were found to be human-interpretable** (Their temporal activations consistently aligned with identifiable sensorimotor events, physical states, or task phases)
- By comparison, examining raw feed-forward network (FFN) neurons yielded only **30.0% interpretability**  

**Types of Interpretable features:**
- General Features: These features activate consistently across diverse tasks, objects, and visual scenes, typically exhibiting bursty, event-triggered spikes (Grasping, Sub-task transitions etc.)
- Memorized / Narrow features: Features that activate continuously or only within narrow, specific training trajectories or backgrounds.

**Causal Verification:**
- **Ablative Steering (Removing a feature)**: Projecting out features like the top 4 general features causes policy success to drop sharply or collapse to **0%**, whereas ablating memorized features has virtually no effect on novel evaluation tasks.
- **Additive steering (Amplifying a feature):** Steering a semantic feature (e.g. sponge or towel) physically **biases the robot arm to reach for that object**, even without a text prompt.

The interpretability benchmark was done by manual human evalaution. A feature is deemed "interpretable" if:  
&gt; Its temporal activation pattern, both within individual episodes and across diverse episodes, **consistently aligns with an identifiable sensorimotor event, visual state, object configuration, or task phase** (e.g. pre-grasp alignment, gripper contact, lifting/carrying, or the presence of a specific object)

To determine whether an activation pattern is consistent, evaluators analyze each sampled candidate through an activation viewer (temporal heatmap) and a feature search index (An inverted index over the entire dataset that retrieves the **globally top-activating timesteps** and the **top 10 diverse episodes**)