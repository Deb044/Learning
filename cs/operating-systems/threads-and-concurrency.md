---
title: "Threads and Concurrency"
---

A thread is a basic unit of CPU utilization. It comprises a thread ID, a program counter, a
register set and a stack. It shares with other threads its code section, data section, heap and
open files. A traditional / heavyweight process has a single thread of control.

![Figure from page 13](os-p13-figure-01.png)

A comparison between processes and threads:

![Figure from page 13](os-p13-figure-02.png)

Use processes when:

- **Tasks should fail independently.** A browser can put different tabs or sites in
  separate processes to contain crashes.
- **Tasks need different security permissions.**
- **You are running separate programs.** A shell uses separate processes for
  commands such as ls and wc.
- **Your language runtime restricts parallel execution by threads.** Processes may
  help CPU-heavy work use multiple cores.

Use threads when:

- **Tasks need frequent access to the same data.** Worker threads can process
  different parts of a shared in-memory dataset.
- **An application must stay responsive.** For example, a GUI thread handles input
  while a worker thread performs a lengthy operation.
- **You need several activities within one application.** A server can use a pool of
  threads to handle requests.

Process creation overheads:

- Creation of the PCB
- Setting up virtual address space
- Preparing resources
- Creating the initial thread

Thread creation overheads:

- Create the thread control block (TCB)
- Allocate a stack
- Initialize registers
- Set up thread local storage

Most apps we use are multithreaded.

![Figure from page 14](os-p14-figure-01.png)

## Benefits of multithreaded programming

- Responsiveness - Allows a program to continue running even if part of it is blocked or
  is performing a lengthy operation. This is especially useful in UI / UX.
- Resource sharing - Threads share the memory and resources of the process they
  belong to by default. Allows having several different threads of activity within the
  same address space.
- Economy - Allocating memory and resources for processes is costly. More
  economical to create and context switch threads. Eg. In Solaris process creation is
  30x slower and context switching is 5x slower compared to a thread.
- Scalability - Benefits are even greater in multiprocessor architecture, where threads
  can run on several cores at once.

## Multicore programming

Concurrency - A concurrent system supports more than one task by allowing all of them to
make progress.
Parallelism - A system is parallel if it can perform more than one task simultaneously.

![Figure from page 14](os-p14-figure-02.png)

More cores only speed up the part of code that can be split. The formula is given by
Amdahl’s Law.

![Figure from page 14](os-p14-figure-03.png)

## Challenges of multicore programming

- Identifying tasks - examining applications to find areas that can be divided into
  separate concurrent tasks.
- Balance - Give each core equal work of equal value.
- Data splitting - The data accessed and manipulated by the tasks must be divided
- Data dependency - When one task depends on data from another, programmers
  must ensure that the execution of the task is synchronised to accommodate the data
  dependency.
- Testing and debugging - Difficult since there are many different execution paths.

## Types of Parallelism

- Data parallelism - Distributing subsets of the data across multiple computing cores
  and performing the same operation on each.
- Task parallelism - Distributing tasks (threads) across different computing cores.

## Multithreading Models

Support for threads may be provided at the user level or at the kernel level. User threads are
supported above the kernel and are managed without kernel support whereas kernel threads
are supported and managed directly by the OS.

- **Many to One model** - Many user level threads are mapped to one kernel thread.
  Because only one thread can access the kernel at a time, multiple threads are unable
  to run in parallel on multicore systems. Hence very few systems continue to use this
  model.
- **One to One model** - Maps each user thread to a kernel thread. Provides more
  concurrency than many to one by allowing another thread to run when a thread
  makes a blocking system call. Drawback is that creating a user thread requires
  creating the corresponding kernel thread, which leads to more overhead (entering the
  kernel through a system call). Hence there is a bound on the number of threads
  supported by such systems.
- **Many to many** - multiplexes many user threads to a smaller or equal number of
  kernel threads. Not truly concurrent because the kernel can only schedule one thread
  at a time. **Two level model** - a user thread is bound to a kernel thread. A bound
  thread has a dedicated kernel thread, so it does not have to compete within the
  runtime’s shared pool. It still competes for CPU time through the OS scheduler.

![Figure from page 15](os-p15-figure-01.png)

A thread library provides programmers with an API for creating and managing threads. All
code and data structures for the library exist in user space.

**Implicit threading -** Transferring the creation and management of threading from
application developers to compilers and run-time libraries.

- **Thread pool** - The idea is to create a number of threads at process startup and place
  them into a pool where they sit and wait for work. When a server receives a request,
  it awakens a thread from this pool and passes it the request. Once the thread
  completes its service, it returns to the pool and awaits more work. If the pool contains
  no available thread, the server waits until one is free.
- **Fork join** - A task splits into several tasks that can run concurrently, i.e. the fork. It
  then waits for those tasks to finish, i.e. the join before continuing. The results are
  joined after the computations.
- **OpenMP** - an API for shared-memory parallel programming in C, C++, and Fortran.
  You use compiler directives to identify work that can run in parallel; the compiler and
  runtime manage the threads.
- **Apple’s Grand Central Dispatch** - Apple’s task-dispatch system, exposed through
  Dispatch APIs. Instead of explicitly creating a thread for each activity, you submit a
  task to a dispatch queue. The system arranges its execution.

## Threading Issues

fork() and exec() system calls - If one thread calls fork(), the new process can either copy all
threads or start a new single threaded process. Linux copies only the calling thread, some
UNIX systems have two variants of fork()

**Signal handling** - A signal is used to notify a process that an event has happened. Unclear
which thread should handle it. A signal can be handled by a default signal handler or a
user-defined signal handler. The signal can be delivered to all threads, a certain few threads
or only the thread to which the signal applies. Multithreaded versions of UNIX allow a thread
to specify which signals it will accept and which it will block.

**Thread cancellation** - Terminating a thread before it has completed. A thread that is to be
cancelled is called a target thread. Cancellation can be either asynchronous (one thread
immediately terminates the target) or deferred (target periodically checks whether it should
terminate). Difficulty occurs in situations where resources are allocated to a cancelled thread
or a thread is cancelled in the midst of updating data it is sharing with other threads. In
deferred mode, cancellation occurs only after the target thread has checked a flag to
determine whether or not it should be cancelled.

**Thread-local storage** - Sometimes each thread might need its copy of certain data. TLS is
similar to static data, they are visible across function invocations.

![Figure from page 16](os-p16-figure-01.png)
