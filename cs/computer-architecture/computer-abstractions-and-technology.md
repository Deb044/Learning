---
title: "Computer Abstractions and Technology"
---

A computer has 3 layers:

- Application software - Programs written to solve a user’s problem. Written in high
  level languages. Eg. A word processor, browser
- System software - Software that supports the execution of application software. Eg.
  OS, Compilers, loaders and linkers
- Hardware - Processor, memory, Input / output

![Figure from page 1](ca-p01-figure-01.png)

## Program Translation Pipeline

![Figure from page 1](ca-p01-figure-02.png)

Machine instructions consist of only bits (0s and 1s)

## Some hardware components

- **Motherboard** - Plastic board containing packages of integrated circuits or chips
  including the processor, cache, memory and connectors for I/O devices
- **Integrated circuit / chip** - A device combining dozens to millions of transistors.
- **Memory** - the storage area where programs are kept when they’re running. Also
  contains the data required for these programs
- **DRAM** - Memory built as an integrated circuit. It provided random access to any
  location.
- **Processor** - consists of the datapath and control. It contains cache memory, which is
  built using SRAM (faster and less dense than DRAM)
- **Instruction Set Architecture (ISA)** - the interface between software and the CPU. It
  defines what machine-code instructions the CPU understands and what happens
  when it executes them. An ISA also defines things the operating system relies on,
  such as privilege levels, how a program enters the kernel for a system call, and how
  the CPU responds to interrupts and exceptions. Eg. x86-64

## Program Execution Pipeline

Application Program → OS → Hardware

![Figure from page 1](ca-p01-figure-03.png)

## Performance

![Figure from page 2](ca-p02-figure-01.png)

Can be measured in terms of elapsed time (total time to do a task including disk access,
memory, I/O) or CPU execution time (time when the processor is working on our behalf) We
use CPU time to compare processor designs.

CPU Time = User CPU time (running the program itself) + System CPU time (OS work done
on the system’s behalf)

## Clock cycle

![Figure from page 2](ca-p02-figure-02.png)

Clock rate is measured in Hz (cycles per second). Controlled by process technology and
circuit design.

**Instruction Count** - The number of instructions actually executed when the program runs.
Depends on ISA, algorithm and the compiler. The same program can compile to different
instruction counts on different ISAs and compilers.

**Clock cycles Per Instruction (CPI)** is the average number of clock cycles each
instruction takes, for a given program on a given machine. Different instructions take
different numbers of cycles. Controlled by instruction mix and hardware design.

![Figure from page 2](ca-p02-figure-03.png)

![Figure from page 2](ca-p02-figure-04.png)

A program’s overall CPI is the weighted average of these classes, by how often each occurs.

## Amdahl’s Law

![Figure from page 3](ca-p03-figure-01.png)

In 2004, we reached the power wall (processor clock rates have barely doubled since then,
in comparison to increasing 500 times from 1986 to 2004)

![Figure from page 3](ca-p03-figure-02.png)

## Reasons why frequency scaling stopped

![Figure from page 3](ca-p03-figure-03.png)

## A core

![Figure from page 3](ca-p03-figure-04.png)

We began to move to a multicore architecture from a single core one. Each core runs at a
lower voltage and frequency and hence power falls faster than performance per core,
keeping total power in budget.

## Challenges of multicore programming

![Figure from page 4](ca-p04-figure-01.png)

## Formulae summary

![Figure from page 4](ca-p04-figure-02.png)
