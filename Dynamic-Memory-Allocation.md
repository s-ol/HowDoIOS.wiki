The memory manager is to be found in memory.dasm.  
It currently uses a 0x2000 word big arena, which will be set to the remaining space once the kernel is finished.

The memory manager is an implementation of the [Buddy Memory Allocation][1] (binary buddies). 
The buddy sizes available are all powers of two between 4 and the arena size (0x2000).

## Buddy Info / Descriptor Structures
The information about the buddies is stored in the buddy info / buddy descriptor structures.
All buddies of the same size make up a linked list:

| field | size | notes |
| ----- |:----:| ----- |
| pid   |  1w  | 0 if unallocated |
| *address | 1w | address of buddy|
| *next entry | 1w | 0 if last entry |

The heads of these lists are kept in **_mem_core_buddies**, the smallest at **_mem_core_buddies** itself, the largest (0x2000) at **_mem_core_buddies+11**

To manage the buddie info structures are kept in **_mem_kernel_memory** (which is currently 0xf90 words big).
To make the allocation dynamic, there is a memory map in **_mem_kernel_memory_map**.
The bit for a memory descriptor can be found at 1<<(*offset*%16) inside the corresponding word of the map.

The MEM_FREE (0xf061) syscall is yet to be implemented.

[1]: https://en.wikipedia.org/wiki/Buddy_memory_allocation