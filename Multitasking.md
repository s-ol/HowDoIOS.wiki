Every process / task gets a CPU slice every once in a while.
The current task is switched every time a 0xFFFF interrupt is received from the system clock or through syscall 0xf015 (PROC_SKIP).

## Task Info
The task info structure contains the pid of a process, the following entry and all the saved register values (except IA) and the main interrupt address. Last are two words reserved for flags.
The list is cyclic, meaning the last element should point to the first.

| field | size | notes |
| ----- |:----:| ----- |
| pid | 1w | - |
| next entry | 1w | if there's only one task, make it point to itself |
| general purpose registers | 8w | - |
| PC | 1w | - |
| SP | 1w | - |
| EX | 1w | - |
| general interrupt address | 1w | not to be confused with IA,<br/> this is not saved / restored |
| flags | 2w | 000000do 000000sl<br/>d - driver-flag; o - OS-flag: 1 for system processes<br/>l - locked: if set don't run this task, s - semaphore'd: don't go here, instead freeze calling process (libs) |

This makes a total size of 16 words, perfectly fitting into a dynamically allocated piece of memory.