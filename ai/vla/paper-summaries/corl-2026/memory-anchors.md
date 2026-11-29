---
title: "Memory Anchors"
---

## [Memory Anchors for Continual Robot Learning](https://arxiv.org/pdf/2608.26545)

Rather than treating all replayed experiences equally, the authors discover that a tiny subset of past memories termed **Memory Anchors** plays a disproportionate role in preventing catastrophic forgetting.  
The authors find that past task retention varies widely (up to 20%) simply depending on which random memories happen to be sampled.  
They state that forgetting is **not uniform across all tasks**. It concentrates heavily at specific task borders where tasks are **homogeneous** i.e. they share similar visual and semantic observations (e.g. tabletop scene, object proximity, or shared words in instructions like *"bowl"*) but demand **conflicting, opposing physical actions** (e.g. *"put the cream cheese in the bowl"* vs. *"put the bowl on the plate"*; or unscrewing a jar lid clockwise vs. counterclockwise)

**A brief simplified explanation of how the memory anchors are located:**  
- Find Look-Alike States (Observation Overlap): Map new task observations into the policy's latent representation space and cluster them with k-means to isolate inputs that overlap with prior tasks.
- Catch Clashing Habits (Action Disagreement): Add noise to the new demonstration actions and have the existing policy denoise them, flagging the moments where predicted actions strongly disagree with ground truth.
- Extract the Anchors (Nearest-Neighbour Search): Search historical training data with k-nearest neighbours to retrieve the past frames that sit closest to those high-conflict states.
- Enrich the Replay Buffer: Seed the experience replay buffer with these extracted Memory Anchors so the robot actively rehearses those exact conflict boundaries.

The method ANCHORER explicitly reserves a portion (typically **10% to 20%**) of the buffer for the extracted **Memory Anchors**, filling the remainder with diverse samples.

**Some Results:**
- When excluding just the **top 10% of Memory Anchors** from the replay candidate pool, **catastrophic forgetting surges by more than 4.5x** on the same buffer size (and even removing just 1% noticeably worsens retention)
- On the most severe conflicting task pairs in LIBERO, reserving 10–20% of the buffer for Memory Anchors **cuts catastrophic forgetting by 63%**
- Stability and plasticity were balanced on the real world OpenJar suite (Three visually identical jars that require completely different opening maneuvers: counterclockwise turn, clockwise turn, or direct lift)

**Limitations:**  
- **Access to Policy Latents &amp; Past Data**: Extracting anchors requires querying the current policy’s internal representations and screening past training datasets, which is challenging for closed/black-box APIs
- **Computation at Task Boundaries**: Calculating pairwise latent distances across large historical trajectory datasets at the start of each new task introduces pre-computation overhead.
- **Short Evaluation Horizons**: Evaluations were conducted on sequences of 3 to 10 tasks, which may not capture lifelong adaptation spanning hundreds of tasks