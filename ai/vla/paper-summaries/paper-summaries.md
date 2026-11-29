---
title: "VLA Paper Summaries"
---

## [ACTIONS AS LANGUAGE: FINE-TUNING VLMS INTO VLAS WITHOUT CATASTROPHIC FORGETTING](https://proceedings.iclr.cc/paper_files/paper/2026/file/7a0f8055c838df8e62329a76c7c6403d-Paper-Conference.pdf)

**Problem:** When fine tuning VLM’s on robot teleoperation data to create VLA’s, the fundamental understanding capabilities of the VLM are greatly diminished.This is due to a distribution mismatch between VLM’s pretrained internet corpus and the fine tuning data.

**Approach:** Resolve the mismatch at the data level by representing action with natural language. This allows us to train VLA’s with purely LoRA alone, minimally modifying the VLM backbone and averting forgetting. Trajectories are annotated via an LLM/VLM into high, mid and low level subtask.

**Limitations:** Does not test the continual learning setting. Action to language conversion is done by a verifier which can be improved.

## [CLARE: Continual Learning for Vision-Language-Action Models via Autonomous Adapter Routing and Expansion](https://arxiv.org/abs/2601.09512?utm_source=chatgpt.com)

**Problem:** The CL problem for VLA’s

**Approach:** Creates new adapters for tasks that actually need them, else uses a router to an existing adapter. It measures how different the new tasks features are diff from those of existing ones, using autoencoders. Each autoencoder has been trained to reconstruct features from a particular task.

**Limitations:** Incorrect routing decisions

## [CRL-VLA: Continual Vision–Language–Action Learning](https://arxiv.org/pdf/2602.03445)

**Problem:** The CL problem for VLA’s

**Approach:** Use RL to train (PPO), do not let the new policy diverge from the prev ones. Two critics, one frozen and another trainable. Metric: KL divergence regularization between these two.

**Limitations:** Need more diverse and unstructured task streams

## [Can Vision-Language-Action Models Learn from Real-World Data Continually without Forgetting?](https://arxiv.org/pdf/2605.26820)

Authors provide a new real world continual manipulation benchmark consisting of 10 tasks. 5 single arm + 5 bimanual. They show that naive FT causes catastrophic forgetting. ER works, but with good configuration (optimal hyperparams for buffer size, replay frequency, episode level replay). The importance of action normalization is also depicted.

**Limitations:** Doesn’t address long horizon setting, memory issue with ER

## [Continually Evolving Skill Knowledge in Vision Language Action Model](https://arxiv.org/pdf/2511.18085)

**Problem:** Standard CL methods rely on adding new parameters or using sizeable amounts of data for the replay buffer. This is unsustainable for large VLAs. This approach provides SOTA performance with 1% data replay, and does not require any architectural growth.

**Approach:** Encodes vision and language inputs into latents using encoders. These latents are then clustered using a Dirichlet Prcoess Mixture Model or a Hierarchical Dirichlet Process, with an unbounded number of clusters. Altetrnate between updating the VAE and the posterior of the DPMM/HDP. The cluster assignments and distances are converted into a knowledge token alongside noise embeddings to route inputs across a diffusion MoE action head
