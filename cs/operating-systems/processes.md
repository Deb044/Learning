---
title: "Processes"
---

A process is a program in execution. Composition of a process:

![Figure from page 8](os-p08-figure-01.png)

The stack and heap are at opposite ends because both need space to grow and their sizes
are difficult to predict.
The heap expands whenever the program requests dynamic memory.
The stack expands as functions call other functions.

## Process state

1. New - the process is being created
2. Ready - the process is waiting to be assigned to a processor
3. Running - Instructions are being executed
4. Waiting - the process is waiting for some event to occur (such as an I/O completion
   or reception of a signal)
5. Terminated - the process has finished execution

Only one process can be running on one CPU core at a time. There may be many reading or
waiting. In practice, most programs spend their time waiting.

**Process Control Block** - each process is represented in the OS by a process / task
control block. It’s stored in kernel memory. It consists of:

- Process state and number (PID)
- Program Counter - the address of the next instruction to be executed for this process.
- CPU registers - A saved copy of these. Accumulators (holds operands and
  arithmetic/logical results), index registers (helps calculate memory addresses), stack
  pointers (tracks the current top of the stack). Along with the PC, the state information
  must be saved for when an interrupt occurs.
- CPU Scheduling info - Process priority, pointers to scheduling queues
- Memory management info - Base (holds the starting physical address of the process
  memory) and limit (holds the size of the allowed region) registers, Page and segment
  tables.
- Accounting info - Amount of CPU time used, time limits, job and process numbers
- I/O status info - The list of I/O devices allocated to the process, list of open files

**Process Scheduling** - the processor has to select an available process for execution on
the CPU. A process stops due to:

- Waiting for I/O
- Time slice used up
- Waiting for a child process

I/O bound processes - spend much of the time waiting for operations such as disk reads,
network responses, or user input. It typically has short CPU bursts between waits. Eg. A
program downloading and saving data. More voluntary switches.

CPU-bound process - A CPU-bound process spends most of its time computing. It typically
has long CPU bursts, with relatively little I/O waiting. Eg. calculating prime numbers,
encoding video, training a model. More forced switches.

Voluntary switches happen when a process blocks, for example waiting for I/O. Forced or
involuntary switches happen when the scheduler takes the CPU away.

**Context switch:** When an interrupt occurs, the system needs to save the current context
of the process running on the CPU. The context is represented in the PCB. Generally, a
state save of the current state of the CPU is done and then a state restore to resume
operations. This task is called a context switch. This time is pure overhead as the system
does no useful work while switching. A typical speed is a few ms, though it varies largely
depending on the machine, memory speed, number of registers to be copied, hardware
support. The complexity of a context switch increases with OS complexity.

**Process Creation** - A process may create several new processes. The creating one is
called parent while the created process is called child. Eventually, we have a tree of
processes. The PID provides a unique value for each process in the system and it can be
used as an index to access various different attributes of a process within the kernel.
The init process (PID: 1) serves as the root parent process for all user processes.

To list complete info of all processes on UNIX/Linux: ps -el

A child process will need certain resources, which it can obtain from the OS or from a subset
of its parents resources. The parent may pass down initialization data or resources to child
processes.
When a process creates a new process, 2 possibilities for execution arise:

- The parent continues to execute concurrently with its children
- The parent waits until some or all of its children have terminated.

2 address space possibilities for the new process:

- The child process is a duplicate of its parent (same program and data)
- The child has a new program loaded into it

A new process is created with a fork() system call. The new process consists of a copy of
the address space of the original process. This allows the parent to communicate easily with

the child. Both processes continue execution at the instruction after fork(). The return code
for fork() is 0 for the child process, whereas the PID of the child is returned to the parent.
After a fork() system call, one of the two processes typically uses the exec() system call to
replace the process’s memory space with a new program. It loads a binary file into memory
(destroying the memory image of the program containing the exec() system call)
exec() does not create another process, it changes the program running inside the current
process. It returns only if it fails.

If the child does not run exec() it continues to execute as a copy of the parent process. In
this scenario, the parent and the child are concurrent processes running the same code
instructions. Each process has its own copy of the data.

The parent can create more children or if it has nothing to do while the child runs, it can
issue a wait() system call to move itself off the ready queue until the termination of the child.

When we run ls: fork + exec + wait are all called internally

**Process termination** - A process terminates when it finishes executing its final statement
and asks the OS to delete it using the exit() system call. All the resources of the OS
(physical and virtual memory, open files, I/O buffers) are deallocated by the OS.
A process can cause the termination of another process via an appropriate system call
(TerminateProcess() in Windows) Usually this can only be invoked by the parent of the
process to be terminated. A parent may terminate the execution of one of its child due to:

- The child exceeding its usage of resources allocated to it
- The task assigned to the child is no longer required
- The parent is exiting (the OS does not allow a child to continue if its parent
  terminates). In such a system, if a process terminates all its children must also be
  terminated. This is called cascading termination.

## Abnormalities

![Figure from page 10](os-p10-figure-01.png)

A process’s entry in the process table remains until its parent calls wait(), because the
process table contains the process’s exit status.

Real apps use many processes. Android ends processes from least to most important.
**Case Study: Multiprocess architecture of Chrome Browser**

- Browser process - Responsible for managing the user interface as well as the disk
  and network I/O.
- Renderer process - contain logic for rendering web pages. A new renderer process is
  created for each website opened in a new tab.
- Plug-In - Created for each type of plug-in.

The advantage of this architecture is that websites run in isolation from one another. If one
website crashes, only its renderer process is affected. Also, renderer processes run in a
sandbox, which means that access to disk and network I/O is restricted, minimizing the
effects of any security exploits.

## Inter Process Communication

Processes executing concurrently in the OS may be either independent (cannot be affected
by other processes executing in the system) or cooperating (can be affected). Any process
that shares data with other processes is cooperating. Reasons to cooperate:

- Information sharing - Several users may be interested in the same piece of info
- Computation speedup - breaking a task into subtasks and executing in parallel
- Modularity - constructing a system in a modular fashion, dividing the system
  functions into processes or threads
- Convenience - An individual user may want to work on many tasks at the same time

Cooperating processes require inter process communication to exchange data and info.

**Shared memory** - A region of memory that is shared by cooperating processes is
established. Processes can read and write data to the shared region. System calls required
only to establish the shared memory regions. Once established, no assistance from the
kernel is required. Suffers from cache coherency issues, because shared data migrate
amongst several caches.
The producer and consumer processes share a buffer (this lies in the shared memory
region). A producer can produce one item while the consumer consumes another. The buffer
can be either bounded (fixed size) or unbounded. The shared buffer is implemented as a
circular array with 2 logical pointers (in and out). In points to the first free position in the
buffer, out points to the first full position in the buffer.

**Message passing** - Communication takes place by means of messages exchanged
between the cooperating process. This is useful for exchanging small amounts of data.
Slower than shared memory, because these systems use system calls and thus require the
time consuming task of kernel intervention.

![Figure from page 11](os-p11-figure-01.png)

Comparison of both methods:

![Figure from page 12](os-p12-figure-01.png)

**Pipes** - lets one process send a stream of messages to another. The kernel manages the
buffer between the writer and reader. The key ‘ | ‘ connects the output of one program to the
input of another.

![Figure from page 12](os-p12-figure-02.png)

**Sockets** - An endpoint through which a process sends or receives data. For network
communication, an endpoint typically has an IP address and a port number. Uses a
client-server architecture. The server waits for incoming client requests by listening to a
specified port. Once a request is received, the server accepts a connection from the client
socket to complete the connection.

**Remote Procedure Call (RPC)** - lets a program request work from another process, often
on another computer using a function-call-style interface. A small stub packs the arguments
into a message, sends it, and unpacks the reply. The stub is helper code that handles these
communication details. Converting arguments and results into a transferable representation
is called serialization, or marshalling. RPC commonly uses sockets underneath. It simplifies
programming, but remote calls still take network time and can fail / time out independently of
the client.

![Figure from page 12](os-p12-figure-03.png)
