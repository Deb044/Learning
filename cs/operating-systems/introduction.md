---
title: "Introduction"
---

## Four parts of a computer system

- Hardware
- CPU
- Memory
- I/O Devices

The OS provides the means for proper use of the resources in the operation of a computer
system. It provides the environment in which other programs can do useful work.

**User view** - optimise for ease of use. Some attention paid to performance and none to
resource utilisation.
In some cases a user sits at a terminal connected to a mainframe or a minicomputer. Other
users are accessing the same computer through other terminals. These users share
resources and may exchange info. The OS here is designed to maximize resource utilization
- ensuring available CPU time, memory and I/O are used efficiently and no individual user
takes more time than their fair share.
Sometimes users sit at workstations connected to networks of other workstations and
servers.  Here the OS has to strike a balance between individual usability and resource
utilization.

Some computers have little/no user view. Eg. embedded computers in home devices and
automobiles.

**System view** - resource allocator. It is also a control program (one that manages the
execution of user programs to prevent errors and improper use of the computer)

**Moore’s Law:** the number of transistors on an integrated circuit would double every 18
months.

The OS is the one program running at all times on a computer.
System programs - associated with the OS but not necessarily part of the OS
Application programs - all programs not associated with the operation of the system

Mobile OS include middleware along with the core kernel, these are a set of software
frameworks that provide additional services to application developers.

## Computer System Organization

A modern general purpose computer system consists of one or more CPUs and a number of
device controllers connected through a common bus that provides access to shared
memory. Each device controller is in charge of a specific type of device. The CPU and the
device controllers can execute in parallel, competing for memory cycles. To ensure orderly
access of shared memory, a memory controller synchronizes access to the memory.

The initial program that is run when a computer is powered on is the bootstrap program. It is
stored within the hardware in ROM or electrically erasable programmable ROM, known as
firmware. It initializes all aspects of the system, from CPU registers to device controllers to
memory contents. It must know how to load the OS and how to start executing that system.

System daemons - they are loaded in the memory at boot time and run the entire time the
kernel is running.

## Interrupts

The occurrence of an event is usually signalled by an interrupt from either hardware or
software. Hardware may trigger an interrupt any time by sending a signal to the CPU, usually
through the system bus. Software may trigger an interrupt by executing a special operation
called a system call. When the CPU is interrupted, it immediately transfers execution to a
fixed location, which usually contains the starting address where the service routine for the
interrupt is located.

The interrupt must transfer control to the appropriate interrupt service routine (ISR - the code
that handles a particular interrupt)
Interrupt Vector Table (IVT) - The CPU needs to know which handler to run when an interrupt
occurs. Each interrupt is associated with an identifying number, called an interrupt vector.
The vector selects an entry in the interrupt vector table. It is a table of pointers that is stored
in low memory. It holds the addresses of the interrupt service routines for the various
devices. The interrupt vector is indexed by a unique device number given with the interrupt
request, to provide the access of the ISR for the interrupting device.

A trap / exception is a software generated interrupt caused either by an error (Eg. division by
0 or invalid memory access) or by a request by a user program to perform an OS service.

**Tracing an action in its entirety:** Ctrl + S in VSCode

1. Keypress – Interrupt – Keyboard driver
2. VS Code requests a file write. It calls through its runtime and OS APIs.
3. A system call enters the kernel. The kernel checks the file handle, permissions, and
   other request details.
4. The file system handles the write. It determines where the data belongs in the file
   and manages the storage allocation and related metadata.
5. The storage driver arranges the transfer. It submits commands to the SSD controller.
   DMA commonly transfers the data from RAM to the controller for a write.
6. The device reports completion. An interrupt can direct the CPU to an ISR, which
   handles the completion event. The kernel can then wake any thread waiting for that
   operation.

**Storage structure:** The CPU can only run what is in memory, so any programs to be run
must be stored there.
All forms of memory provide an array of bytes. Interaction is achieved through a sequence of
load or store instructions. The load instruction moves a byte or a word from memory to
registers, whereas the store moves from register to memory.
The memory unit only sees a stream of addresses.
Main memory is usually small and volatile.

![Figure from page 3](os-p03-figure-01.png)

**I/O:** Each device has a driver and a controller. The driver is the software that understands
the controller (hardware) and provides the rest of the OS with an interface to the device.

- To start an I/O operation, the driver loads the appropriate registers within the
  controller.
- The controller examines the nature of these registers to determine what action to
  take.
- The controller starts transfer of data from the device to its local buffer.
- Once complete, the controller informs the driver via an interrupt
- The driver returns control to the OS, returning either the data or a pointer to the data
  if the operation was a read.

Interrupt driven I/O works for small amounts of data, but for transfer of bulk data Direct
Memory Access (DMA) is used. The device controller transfers blocks of data from its local
buffer directly to memory, without CPU intervention. Only one interrupt is generated per
block, to tell the driver the operation is complete.

## OS Structure

**Multiprogramming -** Increasing CPU utilisation by organizing jobs such that the CPU
always has one to execute. Idea: OS keeps several jobs in memory. Since it’s too small to
store all jobs, they are initially kept in the job pool. This pool consists of all processes
residing on disk awaiting allocation of main memory. The jobs in memory are a subset of
those kept in the pool.

**Multi-tasking** - CPU executes jobs by switching among them, but the switches occur so
frequently that the users can interact with each program while it is running. This requires an
interactive computer system which requires direct communication between the computer and
the user.

## OS Modes

![Figure from page 3](os-p03-figure-02.png)

At system boot time, the hardware starts in kernel mode. The OS is then loaded and starts
applications in user mode.

Privileged instructions are allowed in kernel mode only. The include:

- Talking to I/O devices directly
- Setting the timer
- Turning interrupts on or off
- Switching to kernel mode

If there is an attempt to execute a privileged instruction from user mode, the hardware does
not execute the instruction but treats it as illegal and traps it to the OS.

The concept of modes can be extended beyond two modes An example is Intel’s 4 Rings.
These are different privilege levels.

![Figure from page 4](os-p04-figure-01.png)

**The timer:** A hardware mechanism that lets the OS arrange to receive an interrupt after a
specified amount of time. The period may be fixed or variable. The OS sets the counter, it
goes down every clock tick and at 0, throws a timer interrupt. It’s privileged (only kernel
mode can change the timer). A simple technique is to initialise the timer with the amount of
time a program is allowed to run.

## Jobs of an OS

![Figure from page 4](os-p04-figure-02.png)

Program - A passive file on a disk.
Process - That program that is running. It is an active entity.
