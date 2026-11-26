---
title: "Task Arithmetic — ICLR 2023"
---

[EDITING MODELS WITH TASK ARITHMETIC](https://arxiv.org/pdf/2212.04089)

A task vector is the difference between the weights of a fine tuned model on a task and the original model. This task vector can be used for forgetting (negation), merging as well as learning new tasks without any labelled data for that task (with the help of analogies, eg. king - man + woman = queen) This works because task vectors are mostly orthogonal and thus they can be combined without much destructive parameter interference. Fine tuning with lower learning rates produces task vectors that align much better linearly.

Limitations: Arithmetic operations rely on direct element-wise weight additions, meaning all models must share the exact same architecture and have been fine-tuned from the same pre-trained checkpoint. The optimal scaling coefficient has to be determined with held out cross validation.
