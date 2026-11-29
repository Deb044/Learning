---
title: "Drifts"
---
![Drifts_Summary](Drifts_Summary.png)

## Representation drift

A VLA learns a multimodal representation from vision and language. 
It also learns a mapping from the multimodal representations to actions.

Representation drift occurs when the same input produces different internal feature representations after the VLA learns new tasks.

Its commonly measured with Centered Kernel Alignment (CKA)

![CKA](CKA.png)

**Mitigation strategies:** Experience replay, feature distillation, frozen backbones and PEFT adapters.

The weakness of these approaches is that representation change itself is not necessarily harmful. A model can change its features while preserving all the information required for successful action generation.

## Cross-modal alignment drift 

How the relationships between modalities change.

![Alignment](Alignment.png)

Measured with cross modal CKA or image-text similarity changes. The multimodal attention or feature interactions can also be seen.
Another way is to change one while preserving the other, i.e. change only the language instructions while preserving the image and measure whether the generated actions respond appropriately.

**Mitigation:** 

![Alignment_M](Alignment_M.png)

## Action policy drift

Measures changes in the policy's outputs

![Action_Policy_Drift](APD.png)

Happens because the action generating layers themselves change, thus altering previously learned motor commands.
Another reason is the VL backbone produces different representations, leading an otherwise capable action head to generate incorrect actions.

Measured as follows:
![APD_Measure](APD_M.png)

**Mitigation:** Experience Replay, Policy distillation (Penalizing deviations from old task-action predictions. In CL, a frozen snapshot of the model before learning a new task is consdiered to be the teacher). 
Another method is action/value preservation and PEFT (task specific adapters)

## Closed loop behavioural drift

Measures what happens when incorrect policies are executed in the environment. The error tends to compound over time. 

Measure:

![CLBD_M](CLBD_M.png)

**Mitigation:**  
Corrective imitation learning - Train the robot on states encountered after its own mistakes. DAgger is a foundational approach.  
Recovery training - Deliberately perturb robot or object states during training and teach corrective behavior.  
Critical state replay - Preserve experiences around grasping, contact, release and other sensitive manipulation phases.  
Execution monitoring - Detect discrepancies between expected and observed state transitions, and trigger replanning.

![Propagation_Path](Drift_Propagation.png)
