---
title: "Operating System Structures"
---

## User and OS Interface

CLI / Command Interpreter - Type commands into a shell (Eg. bash, PowerShell) The
command interpreters are known as shells. The main function of a shell is to get and
execute the next user specified command. Many commands at this level manipulate files.

Graphical User Interfaces - Eg. Mouse based window and menu system characterized by a
desktop. First GUI - Xerox Alto computer in 1973.

Touch screen - On a phone or tablet

**System Calls:** A request to the kernel to carry out the service requested. Systems execute
thousands of system calls per second. A simple task such as copying a file to another takes
many system calls.
A simple printf() function in C can take up to 36 system calls, a lot of this is from loading
libraries and preparing the runtime. A minimal assembly executable can avoid the C runtime
and shared libraries and request kernel services directly.

Application Programming Interface (API) - The functions and rules that an application uses
to request services from a library or the OS. Advantages of working with APIs over system
calls directly:

![Figure from page 5](os-p05-figure-01.png)

A system call is associated with a number that identifies the requested operation, while the
arguments supply details such as the file, the data, and its length. The system call interface
maintains a table indexed according to these numbers. The system call interface invokes the
intended system call in the OS kernel and returns the status of the system call and any
return values. Often more info is required than just the identity of the system call, we need to
pass some parameters as well.
Methods used to pass parameters to the OS:

1. Pass parameters as registers
2. Store the parameters as a block or table in memory and pass the address of the
   block as a parameter in a register. Linux and Solaris use this
3. Push the parameter on the stack by the program, pop by the OS

## Types of System calls

![Figure from page 6](os-p06-figure-01.png)

## OS Design

**Monolithic** - One where most of the core OS services run together in kernel space,
including scheduling, memory management, file systems, networking, and device drivers.
The components could call each other directly.
**Pros:** Very little overhead in system call or in communication within the kernel.
**Cons:** Difficult to implement and maintain. A bug in a kernel component, such as a driver,
can crash or corrupt the entire system.
Eg. MS-DOS

**Layered -** The OS is divided into levels, with each layer using services provided by lower
layers and offering services to higher layers.

![Figure from page 6](os-p06-figure-02.png)

**Pros:** Clear responsibilities make components easier to understand, test, and debug.
**Cons:** Defining clean layers is difficult, and passing through multiple layers can add
overhead. Each layer adds overhead to the system call.

**Microkernels -** Only a small set of essential mechanisms runs in kernel space—typically
basic scheduling, interprocess communication (IPC), and low-level address-space
management. Other services, such as file systems and many drivers, run as separate
user-space processes. The main function of the microkernel is to provide communication
between the client program and the various services that are also running in user space.

Communication is provided by message passing (exchanging messages with the
microkernel)

**Pros:** Better fault isolation, a failed service can be restarted without crashing the whole OS.
Makes extending the OS easier, i.e. all new features can be added to user space, kernel
modification is not required. Microkernel also provides more security and reliability.
**Cons:** Communication between separate processes can add overhead and make
coordination more complex.
Eg. QNX, Mach (CMU)

**Loadable kernel modules** - The kernel supports components that can be loaded and
unloaded as needed, through defined interfaces. For example, the OS can load a driver for a
device without rebuilding the whole kernel. Unloading is possible only when the module and
its dependencies can safely be released. Intuition: Similar to browser extensions
**Pros:** Flexible extension while retaining fast communication within the kernel.
**Cons:** Modules still run with kernel privileges, so a faulty module can crash the system.
Eg. Linux and Solaris loadable modules

![Figure from page 7](os-p07-figure-01.png)

## How an OS starts

![Figure from page 7](os-p07-figure-02.png)
