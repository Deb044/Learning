---
title: "Machine Unlearning Paper Summaries"
---

## [Machine Unlearning: A Comprehensive Survey](https://arxiv.org/abs/2405.07406)

**Metrics:** L2 norm, KL divergence between unlearned and retained models

**Exact unlearning:** Trying to remove influence of data points in such a way that the resulting model is identical to a one trained from scratch on the remaining dataset. Split training dataset into smaller parts, when receiving an unlearning request, only the submodel associated with the erased data is retrained. Computationally expensive, have to store the entire training dataset.

**Approx unlearning:** Try to selectively remove the influence of the erased data without retraining or storing. Harder than exact. Problems: Stochasticity, incrementality of training and the unlearning catastrophe.

**Unlearning for LLMs:**

1. Parametric post Hoc unlearning: Updating weights to suppress the desired info
2. Non parametric: base model frozen, a detector identifies prompts associated with forgotten content and an embedding level intervention steers generation away from that content

**Methods:**

1. Gradient Ascent - this lacks a lower bound, which makes it harder to converge
2. NPO - reduces strength of the forgetting update as the unwanted response becomes less likely relative to the original model.
3. Gradient diff with retain set training
4. Representation methods. Train representations of forget set samples towards an arbitrary vector, while preserving the original representations on retain set samples
5. Task vector method. Fine tune the LLM on the forget dataset, thereby enhancing its knowledge on it, then subtract the offset from the original model. Proven to converge, thus less prone to over unlearning

## [Forget-It-All: Multi-Concept Machine Unlearning via Concept-Aware Neuron Masking](https://openreview.net/pdf?id=FfrpNZofIk)

**Problem:** Multi-concept unlearning methods still face two major challenges: (i) they either degrade generative performance after unlearning or fail to fully remove all target concepts, limiting the balance between unlearning efficacy and generation quality; (ii) most methods rely on fine-tuning and are thus sensitive to hyperparameters, leading to complex tuning, increased computational cost, and a risk of overfitting.

**Approach:** FIA introduces Contrastive Concept Saliency to quantify each weight connection’s contribution to a target concept. It identifies Concept-Sensitive Neurons by aggregating neuron responses across denoising timesteps and ranking them channel-wise and cross-channel, ensuring reliable association. Finally, FIA constructs per-concept masks and applies a multi-concept fusion strategy that preserves Concept-Agnostic Neurons, which respond broadly across concepts to maintain generative quality, while pruning concept-specific neurons. FIA requires neither fine-tuning nor concept mapping, and operates with only a small set of easily controlled parameters.

**Limitations:** Not extended for continual unlearning Prompt engineering dependence

## [Targeted Unlearning with Single Layer Unlearning Gradient](https://openreview.net/pdf?id=6Ofb0cGXb5)

**Problem:**

**Approach:**

**Limitations:**

## [Unlearning Isn’t Deletion: Investigating Reversibility of Machine Unlearning in LLMs](https://openreview.net/pdf?id=E5SVowO13b)

**Problem:** Current machine unlearning evaluations rely heavily on task-level metrics (such as forget-set accuracy, perplexity, and membership inference attacks), which create an impression of data deletion when information is merely suppressed. The internal representations remain, and can be recovered from minimal fine tuning, quantization, or adversarial prompting

They also name 4 types of forgetting (catastrophic vs non and reversible vs irreversible)

**Approach:** (These are metrics that measure drift) PCA Similarity & PCA Shift Centered Kernel Alignment Empirical Fisher Information Matrix Mean PCA Distance

Unlearning can enhance performance, in several runs relearning on the forget set exceeds original accuracy Under a bounded relearning budget and fixed data source, large layer-wise PCA shifts and high mean PCA distance predict recovery failure, while high CKA and concentrated Fisher spectra indicate reversibility

## [ICU-BENCH: BENCHMAiRKING CONTINUAL UNLEARNING IN MULTIMODAL LARGE LANGUAGE MODELS](https://arxiv.org/pdf/2605.05938)

A continual multimodal unlearning benchmark built on privacy critical documents. 1000 synthetic profiles from medical reports and labour contracts. Organised into 100 sequential forget tasks. They develop 3 long sequence failure modes of unlearning: recovery, degradation of retained knowledge and low forget accuracy.

**Metrics:** Retain stability rate (average variation of retained accuracy), Forgetting Rebound (whether prev forgotten info emerges with time)

**Experiments:** 6 standard unlearning methods (GA, GA-Diff, NPO, MANU, MMUnlearner, KL-Min) on two LLMs with diff architectures and multimodal capacities.

**Discussion:** Current forgetting is easier than historical forgetting. The two new sequential aware metrics provide insights that static metrics miss. Retained utility degrades cumulatively over time.

## [VLA-Forget: Vision-Language-Action Unlearning for Embodied Foundation Models](https://arxiv.org/abs/2604.03956?utm_source=chatgpt.com)

**Problem:** Undesirable behaviour can be spread across the vision, language, alignment, reasoning/action layers. Standard unlearning methods suffer from component entanglement. Linguistic blindness - VLA’s carry out visually plausible trajectories even when the instructions are semantically contradictory.

They formalise VLA unlearning as a 3 goal problem: targeted forgetting, perceptual preservation and reasoning retention

**Approach:** Find out which layers the undesired behaviour lies in, by comparing gradients between what to forget and what to keep. Modify the model with LoRA adapters in 3 stages: Vision stage, projector stage and action stage. Four objectives to optimise, PCGrad ensure these goals do not cancel out

**Baselines:** SSD, GA, NPO, SalUN

**Datasets:** Real robot benchmark from subset of OXE

**Ablations:** They show unlearning a single component is insufficient

**Limitations:** Not tested in continual setting and long horizon tasks, method dependent on quality of forget and retain sets

## [Sparse Feature Policy Unlearning Mitigates State Hallucination in Vision-Language-Action Models](https://arxiv.org/pdf/2610.09496)

**Problem:** State hallucinations in VLA’s (when a VLA continues assuming an unrealised physical state has been reached)

**Approach:** First run the policy and sort trajectories into Clean success, hallucination failure, and non hallucination feature. Then use an SAE to find interpretable features. Now divide the features into forget and retain (forget features are those that occur in hf trajectories frequently). From here do selective unlearning with LoRA (freeze the base policy and SAE), attach adapters. Optimise policy with a two sided loss (suppressing forgetting features and reinforcing forgetting ones)

## [Multimodal Unlearning Across Vision, Language, Video, and Audio: Survey of Methods, Datasets, and Benchmarks](https://aclanthology.org/2026.findings-acl.1379.pdf)

**Multimodal unlearning methods:**

1. Data Side: edit the data by adding noise and enforce robustness to common transformations.
2. Training time: Update params using targeted loss functions and optimisation constraints.
   - Direct gradient methods: formulate unlearning as targeted risk minimization over a retain set and a forget set.
   - Constraint updates: impose formal optimisation bounds
   - Distillation based - using a teacher student setup (does not require access to training data)
3. Architecture editing: Modality aware pruning, freezing or controlled regrowth
4. Training free unlearning: Weight space linear unlearning. Constructs an edited model from a reference model, with the direction and magnitude of the update encoding the behaviour to remove. Representation projection unlearning: replaces iterative optimisation with closed form edits in representation space. The operation applies an orthogonal projection that removes components aligned with the forget space.
5. Decode time: Leave weights completely frozen, intervene during inference or sampling

## [PULSE: Practical Evaluation Scenarios for Large Multimodal Model Unlearning](https://arxiv.org/pdf/2507.01271)

A new practical benchmark for LMM unlearning. Addresses pre-trained knowledge unlearning and long-term sustainability (for sequential requests).

**Gap filled:** Existing benchmarks only evaluate knowledge learnt during fine tuning.

**Approach:** Test GA, GA+KLR, NPO on LLaVA with LoRA.

**Findings:** Unlearning pretrained info causes a catastrophic drop in multimodal ability During the sequential unlearning test, accuracy drops with every step. Generality drops to almost 0 after the fifth request, indicating catastrophic forgetting. Existing unlearning methods largely break the alignment between different modals, instead of erasing the underlying knowledge. Text only knowledge is more resistant to unlearning. Restricting updates solely to LLM makes unlearning much harder and causes a huge drop in general capabilities.

## [Adaptive Localization of Knowledge Negation for Continual LLM Unlearning](https://proceedings.mlr.press/v267/wuerkaixi25a.html?utm_source=chatgpt.com)

They claim that model utility degrades with each unlearning task (accumulative decline) After a few unlearning tasks, knowledge of subsequent tasks is partially forgotten. Using a fixed unlearning intensity for these partially forgotten tasks can make them over-unlearn, leading to further model degradation. This is called cascading degradation.

**Proposed method:** AKLN. Builds on the task vector framework.

**Entropic Soft Labels:** Instead of one hot labels for cross entropy loss, use soft adaptive labels.

**Dynamic Gradient Sparsity:** Helps fine tune different sets of parameters for each task.

**Adaptive Parameter Modulation:** Assigns a lower LR to parameters that were previously adjusted in previous tasks.

They also introduce TRAVIS, a new dataset that serves as a more rigorous benchmark for evaluating an LLM’s utility after unlearning.

**Limitation:** does not address a multimodal setting. Computational and memory overhead due to iterative optimisation

## [Representation-Guided Parameter-Efficient LLM Unlearning](https://arxiv.org/pdf/2604.17396)

They hypothesise that the forget-retain tradeoff struggle is due to overeliance on estimating the importance of parameters. LLM parameters are polysemantic, i.e. they map to more than one concept and hence cannot be reliably isolated to remove knowledge on the forget datasets. However they say that the representation subspaces can be effectively disentangled.

**Approach:** Two components

1. RILA: An initialization strategy for LLM Unlearning. Identifies a balanced subspace that maximises variance on the forget set while minimising that on the retain one.
2. ROL: A regularization loss term for unlearning. Ensures that the LoRA update lies in the orthogonal complement of a subspace of the representations of the retain set, thereby minimizing the interference with the original model’s behavior.

**Limitations:** Requires computing covariance matrices and EVD at each layer, leading to a one-time computational overhead during initialisation. Forget and retain sets quality dependent Tested primarily on TOFU and WNDP benchmarks, need more broad testing Hyperparameter sensitive, need careful tuning

## [SineProject: Machine Unlearning for Stable Vision–Language Alignment](https://arxiv.org/pdf/2511.18444)

Systematically studies the failure mechanism of alignment drift.

The authors observe that unlearning can destabilize the cross-modal projector in VLMs, producing undesirable changes in image-language alignment. They connect this instability to poor conditioning of the projector's Jacobian.

**Approach:** Bounded sinusoidal modulation of projection weights constrains perturbations to [−1, 1], thereby maintaining well-conditioned Jacobians throughout the unlearning process.

**Limitations:** Method is specifically for MLLM’s that use MLP projections. Geometric conditioning preserves the alignment manifold structure but does not resolve the semantic entanglement of correlated concepts. Unlearning beyond 25% of the knowledge base reveals a fundamental capacity-forgetting trade-off independent of conditioning.

## [PhaseLORA: Control-Regime-Conditioned Low-Rank Adaptation for Continuous-Action Vision-Language-Action Policies](https://openreview.net/pdf?id=dZhUeQa53U)

Standard approaches use a fixed LoRA update, but this does not work well for downstream task manipulation for robotic policies. PhaseLoRA conditions the low rank update at each action chunk prediction step on the robot’s current control regime.

The left factor of the LoRA (the matrix B) update is changed at every time step. The method was evaluated on the pi 0.5 backbone across simulation and real world manipulation. Outperforms all standard PEFT baselines on LIBERO.

## [CATASTROPHIC FAILURE OF LLM UNLEARNING VIA QUANTIZATION](https://arxiv.org/pdf/2410.16454)

After post training quantization, forgotten knowledge is largely restored. Standard unlearning methods in FP32/BF16 do not forget but merely hide knowledge. Reasons given by authors: Most unlearning methods use very small learning rates (to prevent forgetting on the retain set), thus keeping the parameters very close to the original model. Now during 4 bit quantization both model weights fall into the same discrete bins as the bin width is larger compared to the difference in the weights. However 8 bit quantization works for the most part.

The proposed solution (SURE) : Use larger learning rate during unlearning. Construct a gradient based saliency map on the forget loss. Weights in modules exceeding a threshold percentile are updated rather aggressively while the others are kept frozen
