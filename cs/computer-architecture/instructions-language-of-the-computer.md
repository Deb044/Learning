---
title: "Instructions: Language of the Computer"
---

The hardware understands only the instruction set.

MIPS Instruction set - Contains 32 registers, each containing 32 bits. MIPS memory is byte
addressed and a word is 4 bytes.
Register - A small and fast storage location inside the processor.

MIPS register names:

![Figure from page 5](ca-p05-figure-01.png)

Load and Store:

![Figure from page 5](ca-p05-figure-02.png)

To access a word in memory, the instruction must supply the memory address. Memory is
usually a large, single dimensional array. Load - memory to register. Store - register to
memory. The effective address is the base + offset.

Immediate operands - A constant stored inside the instruction itself, so no memory load is
needed to use it.

![Figure from page 5](ca-p05-figure-03.png)

Ways to widen a binary value:

- Sign extension - copies the original leftmost bit into every new bit. Preserves the
  signed value in 2’s complement
- Zero extension - copies zeroes to all the leftmost bits. Preserves unsigned value.

We widen a binary value when it’s stored in fewer bits than the operation or destination uses.

Types of instructions in MIPS:
R-format - Performed entirely using CPU registers. It reads data from source registers and
writes the result to a destination register.

![Figure from page 6](ca-p06-figure-01.png)

I-format - uses one register and one immediate value. Used for immediate arithmetic, loads,
stores and branches

![Figure from page 6](ca-p06-figure-02.png)

An I-format instruction takes only 16 bits for an immediate, so larger constants require two
instructions. Lui - load upper immediate. Ori - OR immediate (zero extended and then
combined with bitwise OR with the upper immediate)

J-format - used for control flow. Forces the processor to jump to a different memory address.
Consists of a 6 bit opcode and 26 bit target address, so it reaches a large region of memory.

A procedure is an alternate name for a function. Steps:

- Put parameters in a place where the procedure can find them
- Transfer control to the procedure
- Acquire the storage necessary for the task
- Perform the task
- Place result where the caller can find it
- Return control to the caller

Jal procedure - jump and link. Saves the return address, then jumps
Jr - jump register. It returns to the caller.

When a procedure needs more registers than allocated, the stack is used for “spilling” the
registers to memory. Any registers that the caller uses must be returned to the values they
contained before the procedure was invoked.
The stack pointer - A value denoting the most recently allocated address in a stack that
shows where registers should be spilled or where old register values can be found.
The stack grows towards lower addresses. It holds a procedure’s saved registers and local
variables in a segment called the procedure frame or activation record.
Push - subtract from the stack pointer
Pop - adding to the stack
Nested and recursive calls get their own stack frame.

Byte loads and stores:

![Figure from page 7](ca-p07-figure-01.png)

When loading a byte, the CPU fills the upper 24 bits using either sign extension or zero
extension. When storing a byte, it takes only the lowest 8 bits.

Complete pipeline:

![Figure from page 7](ca-p07-figure-02.png)

![Figure from page 7](ca-p07-figure-03.png)

Just in Time compilation - When a runtime translates part of a program into native machine
code while the program is running. The CPU can then execute that machine code directly.

A comparison:

![Figure from page 7](ca-p07-figure-04.png)

An addressing mode is the rule an instruction uses to find an operand or calculate a target
address. The instruction might take a value directly from a register, use a number encoded in
the instruction, or calculate a memory address. MIPS mainly has 3, but there are 2 more
when we include control flow instructions. Eg. register, immediate, base + offset

![Figure from page 7](ca-p07-figure-05.png)

Jal (jump and link) - Consider an example “jal calculate”. It saves a return address in the
return address register ($ra) and then jumps to the instruction labelled calculate

Jr (jump register) - Eg. jr $ra jumps to the address of the return register

Common execution flow: Caller → jal → procedure → jr → caller resumes

$ra is a CPU register that stores the address where execution should resume after a function
returns. Its name means return address. In 32-bit MIPS, it is register 31, holding a 32-bit
value.
