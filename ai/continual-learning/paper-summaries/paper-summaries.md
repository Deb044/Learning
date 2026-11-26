---
title: "Continual Learning Paper Summaries"
---

## [Continual Learning for VLMs: A Survey and Taxonomy Beyond Forgetting](https://arxiv.org/pdf/2508.04227)

**General methods of CL:**

1. Regularization based. Eg. EWC, which uses Fisher info matrix to estimate the importance of params
2. Architecture. Alters arch to adjust new tasks. Completely reduces forgetting but model params increase linearly with the number of tasks
3. Rehearsal. Storing a small subset of the data. Drawbacks: Storage and privacy issues

**VLM architectures:**

1. Dual encoder. Separate encoders for images and text. Representations are aligned in a shared embedding space using contrastive loss (InfoNCE). Linear projection layers map visual and textual layers into the shared embedding space.
2. Fusion based arch: Cross attention to capture fine grained relationships between the modalities.

**Challenges in VLM-CL:**

1. Cross Modal feature drift: The aligned space can become misaligned over time due to updating model params over sequential tasks. Existing solution: Cross modal regularization
2. Shared module interference: Fusion based VLMs use shared components (eg. cross attention modules). These can become vulnerable to interference from sequential adaptation
3. Zero shot capability erosion. An advantage of VLMs is their zero shot generalisation to unseen tasks due to a semantically structured embedding space. As models adapt to sequential tasks, the representations become increasingly inclined to the more recent tasks.

**Current VLM-CL Methods:**

1. Multi Modal Replay. Tries to address 1 and 3.
   - Explicit replay: Storing past samples. Overfitting due to limited memory diversity.
   - Implicit replay: Bypasses storage and privacy concerns by generating synthetic data or by approximating past data distributions.
2. Cross Modal Regularization: Constrained optim. Using a reference or historical model as guidance.
   - Structure preservation: Retain the geometric structure of the pre-trained joint embedding space.
   - Subspace constraints: Restrict model updates to subspaces that are orthogonal to activation features or weight spaces of prev tasks
   - Asymmetric regularisation: Text often more stable, vision more volatile
   - Fusion level regularization: For deep cross modal architectures, apply reg directly to the cross attention modules
3. Param Efficient Adaptation: Restrict updates to select few task specific params, while keeping the majority of the pre trained backbone frozen. Cons: Limited adaptation capacity.

**Metrics:** Avg accuracy, Last accuracy, BWT, ZSD, Forgetting ratio

**For VLA’s:** Check out hierarchical coupling and skill composition strategies

## [Don’t Forget Why You Started: Tackling Dual Forgetting in Vision-Language Continual Learning](https://proceedings.mlr.press/v306/kang26c.html?utm_source=chatgpt.com)

**Problem:** Dual Forgetting : Pretrained Knowledge Forgetting (PKF) and Incremental Knowledge Forgetting(IKF). PKF is either ignored or not evaluated using weak metrics. Fine tuning on a task might improve zero shot capabilities on semantically similar domains while degrading dissimilar domains. This is not evaluated.

**Approach:** Similarity-Calibrated Retention (SCR) Metric: DFA-CIL: DFA-MoE:

**Limitation:**

## [The Forgetting-Retention Dilemma: Certified Unlearning Theory in Continual Learning](https://proceedings.mlr.press/v306/hu26o.html?utm_source=chatgpt.com)

Theoretical framework that formulates the continual learning and unlearning objective as minimising post unlearning excess loss. They develop a Hessian based unlearning method that provides lower unlearning loss than the standard gradient based method. To reduce the storage costs, they incorporate gradient based unlearning for it. They provide an excess risk bound for the l2 regularized CL algorithm

**Gradient method:** Uses the internal forgetting of CL. It uses the internal model state and applies calibrated Gaussian noise to mask the discrepancy between the current model and the target retrained model. While it introduces zero storage overhead and effectively unlearns tasks from the distant past, it suffers from high unlearning loss when deleting recently learned tasks.

**Hessian method:** This approach utilizes second-order Taylor approximations and stored curvature information to approximate the retrained model in a single step upon receiving an unlearning request.

**Limitations:** Theoretical bound proved only for l2 reg. Hessian method is expensive to store
