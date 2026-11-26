---
title: "Deadlocks"
---

![Figure from page 21](os-p21-figure-01.png)

Conditions for a deadlock:

![Figure from page 21](os-p21-figure-02.png)

Resource allocation graph to visualize deadlocks:

![Figure from page 21](os-p21-figure-03.png)

Ways of dealing with deadlocks:

![Figure from page 21](os-p21-figure-04.png)

Prevention - Number the locks and take them in increasing order.

Avoidance - check for a safe state. Banker’s algorithm

Detection and recovery - Stop all or one thread (victim thread, could be lowest priority or
least work done) in the cycle. Or roll back to a safe state.
