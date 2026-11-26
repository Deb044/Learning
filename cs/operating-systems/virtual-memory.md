---
title: "Virtual Memory"
---

A page is loaded only when it is used.

Page fault - happens when a program touches a page that was not in RAM. Its page-table
entry is marked “invalid”, so the hardware stops and calls the OS. Handling a page fault:

- The MMU sees “not in RAM” and traps to the OS
- An internal table (usually kept within the PCB) is checked to determine whether the
  reference was a valid memory access.
- If invalid, the process is terminated. If valid, the page table is brought in.
- Find a free frame
- Schedule a disk operation to read the desired page into the newly allocated frame.
- When disk read is complete, modify the internal table kept with the process and the
  page table to indicate that the page is now in memory
- Restart the instruction that was interrupted by the trap

Cost: RAM access ≈ 100 ns; reading a page from disk ≈ several ms, tens of thousands of
times slower. So page faults that need the disk must be very rare

Page Replacement - different algorithms decide which page to throw out when the RAM is
full.

![Figure from page 25](os-p25-figure-01.png)

Thrashing - occurs when the system spends most of its time moving pages between RAM
and storage, leaving little time for useful execution. This produces frequent page faults,
heavy paging I/O, and poor performance. CPU utilization may fall because processes spend
so much time waiting for pages.

![Figure from page 25](os-p25-figure-02.png)

Solutions:

- **Reduce the number of competing processes.** Suspend some processes so the
  remaining ones have enough frames for their active pages.
- **Use working-set allocation.** Keep each process’s recently used pages in RAM. If
  their combined requirements exceed RAM, reduce the active workload.
- **Add more RAM or reduce application memory use.** This allows more of the active
  workload to remain resident.
- **Use working-set allocation.** Keep each process’s recently used pages in RAM. If
  their combined requirements exceed RAM, reduce the active workload.
