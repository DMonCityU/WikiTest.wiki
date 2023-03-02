In computer science, a page table is a data structure used by the memory management unit (MMU) of a computer operating system to map virtual addresses used by a process to physical addresses in physical memory.

In a virtual memory system, each process has its own virtual address space, which is divided into pages. These pages are mapped to physical memory by the page table, which is typically stored in the kernel portion of memory.

When a process running on the computer accesses a memory location using a virtual address, the MMU consults the page table to translate the virtual address to a physical address. The page table stores information about the physical address of each page of memory, as well as other attributes such as whether the page is present in physical memory or stored on disk.

The page table is an important component of virtual memory systems, as it allows the operating system to manage physical memory efficiently and transparently to running processes. By using the page table, the operating system can allocate and deallocate physical memory as needed, and can move pages between physical memory and disk storage to optimize memory usage and performance.

However, the page table can also be a performance bottleneck, as it must be consulted for each memory access made by a running process. To mitigate this issue, modern computer architectures often use hierarchical page tables or other techniques to reduce the overhead of page table lookups.