---
title: "CPU Scheduling"
---

The motivation of scheduling is to allow efficient multiprogramming. When one process is
waiting for I/O another process can execute its instructions.
A CPU burst is a period when a process executes instructions on the CPU. An I/O burst is a
period when it waits for an input/output operation, such as a disk read or network response,
to complete.
A CPU bound program has long CPU bursts while an I/O bound one has short ones.

Non preemptive - used when a process terminates or switches from the running state to a
waiting state.

![Figure from page 17](os-p17-figure-01.png)

Arrival time - when a process enters the ready queue and becomes available for CPU
scheduling.
Turnaround time = Completion time - Arrival time
Response time - time from arrival until process first starts executing ( First start time - Arrival
time)

Main metric - average waiting time. For apps - response time
PCB’s are stored in the ready queue.

Algorithms:
FCFS (Non preemptive)

Shortest Job First - uses the times of the next CPU burst. Can be either preemptive or non
preemptive. The choice arises when a new process appears in the ready queue while a
previous one is executing. A preemptive one would preempt the currently executing process,
while a non preemptive one would let it finish its CPU burst. We usually predict the length of
the next CPU burst by an exponential average of the measured lengths of the previous CPU
bursts. This algorithm is provably optimal as it provides the minimum average waiting time
for all the processes. In case of a tie, FCFS scheduling is used as the tiebreaker.

Round Robin - Preemptive. Each process runs for a fixed quantum / time slice. Then a timer
interrupts it and it goes to the back of the queue. A quantum is generally 10 - 100 ms long.
The ready queue here is implemented as a circular queue. Performance depends heavily on
the time quantum. If too long, it's equivalent to FCFS. If too short, the OS spends a lot of
time in context switches. Rule of thumb - 80% of CPU bursts should be shorter than the time
quantum.

Priority - Each process is assigned a priority number and the CPU goes to the process with
the highest priority. In cases of ties, FCFS is used. SJF is a special case of where priority is
inversely related to next CPU burst time. Can be either preemptive or non preemptive. When

a new process arrives at the ready queue, its priority is compared with the priority of the
currently running process. A preemptive one would preempt the currently running process if
it has lower priority than the new one, while a non preemptive one would simply place the
new process at the head of the ready queue.
Issue - Starvation / indefinite blocking. Low priority processes might be waiting indefinitely if
there is a continuous stream of high priority processes. This can cause the computer system
to crash and lose all unfinished low priority processes. The solution is aging - gradually
increase the priority of the processes that wait in the system for a long time.

Linux CFS (Completely Fair Scheduler) - Tries to give every process a fair share of the CPU.
Each process has a nice value ranging from -20 to 19. A lower nice value implies a larger
share of the CPU, a higher nice value a smaller one. 0 is the default.

![Figure from page 18](os-p18-figure-01.png)

A scheduler can stop a thread between any two instructions.
