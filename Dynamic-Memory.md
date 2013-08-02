The memory manager is to be found in memory.dasm.  
It currently uses a 0x2000 word big arena, which will be set to the remaining space once the kernel is finished.

The memory manager is an implementation of the [Buddy Memory Allocation][1] (binary buddies). 
The buddy sizes available are all powers of two between 4 and the arena size (0x2000).

The MEM_FREE (0xf061) syscall is yet to be implemented.

[1]: https://en.wikipedia.org/wiki/Buddy_memory_allocation