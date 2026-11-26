---
title: "Synchronization Tools"
---

Race condition - occurs when a program’s correctness depends on the timing or ordering of
concurrent operations.
A data race occurs when two threads access the same memory location, at least one access
is a write, and the accesses lack the required synchronization.
Critical section - code that accesses shared state and must be coordinated.

Requirements for a correct solution to the critical section problem:
Mutual exclusion - At most one thread can have access to the critical section at a time.
Progress - If the critical section is empty and some threads want to enter, choosing the next
thread cannot be postponed indefinitely.
Bounded waiting - Once a thread has requested access to the critical section, there is a limit
to the number of times other threads can access it before it gets its turn. This prevents
starvation.

Hardware solutions to the critical section problem are difficult to implement and generally
inaccessible to application programmers.

Mutex lock:
Used to protect critical regions. A process must acquire a lock before entering a critical
section and release the lock once it exits the critical section. A mutex lock has a boolean
variable “available” that determines if the lock is available or not. If it is, a call to acquire()
succeeds. A process that attempts to acquire an unavailable lock is blocked (spins) until the
lock is available. Calls to either acquire() or release() must be performed atomically.
Disadvantage - busy waiting. When a process is in its critical section any other process that
tries to enter its critical section must loop continuously in the call to acquire(). This type of
mutex lock is called a spinlock because the process spins while waiting for the lock to
become available. Busy waiting wastes CPU cycles. The advantage is that no context switch
is required when a process must wait on a lock. So spinlocks are useful when the locks are
expected to be held for short times.

Another method for waiting for a lock is sleeping / blocking - a thread that cannot acquire a
lock stops executing and waits for the OS to wake it. It gives up the CPU so another
runnable thread can use it. Blocking incurs scheduling and context-switch overhead. It is
used when the expected wait is long enough that repeatedly checking the lock would waste
substantial CPU time.

Test-and-set is an atomic operation that sets a memory location to 1 and returns its previous
value. The read and write happen as one indivisible operation. For a lock, 0 means free and
1 means held.

![Figure from page 20](os-p20-figure-01.png)

If two threads try simultaneously when locked=0, only one receives 0 and enters. The other
receives 1 and keeps waiting. Hardware ensures they cannot both read the initial 0 as part
of their test-and-set operations. The above implementation is a spinlock.

Semaphore:
An integer variable that counts the number of free resources. It can only be accessed
through two atomic operations - wait() and signal(). All modifications to the value of the
semaphore in the wait() and signal() operations must be executed indivisibly.

![Figure from page 20](os-p20-figure-02.png)

![Figure from page 20](os-p20-figure-03.png)

Counting semaphore - starts at N. Can be used to control access to a given resource
consisting of a finite number of instances.
Binary semaphore  starts at 1 (works like a mutex)
Semaphores have no “owner” unlike a mutex, which is owned by the thread that locks it.
Each process that wishes to use a resource performs a wait() operation (decreasing the
count). When a process releases the resource, it performs the signal() operation (increasing
the count)
A semaphore starting at 0 indicates waiting for an event.

![Figure from page 20](os-p20-figure-04.png)

Classic problems:
Producer Consumer
Readers-Writers - lock modes (read and write). A writer who wants to modify data must
acquire the lock in write mode. Many threads can acquire the lock in read mode concurrently
Dining Philosophers
