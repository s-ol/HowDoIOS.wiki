Every process / task gets a CPU slice every once in a while.
The current task is switched every time a 0xFFFF interrupt is received from the system clock or through syscall 0xf015 (PROC_SKIP).

## The Task List
The task list is a linked list somewhere in memory that stores the Process ID (pid) and the address of the task info structure, as well as a pointer to the next task. It is ordered by ascending pids.

| field | size | notes |
| ----- |:----:| ----- |
| pid   |  1w  | -     |
| *task info | 1w | - |
| *next entry | 1w | 0 if last entry |
## Task Info
The task info structure contains the location and size of (executable) memory used for the process, followed by all the saved register values (except IA) and the main interrupt address. Last are two words reserved for flags.

| field | size | notes |
| ----- |:----:| ----- |
| start of memory | 1w | - |
| memory size | 1w | - |
| general purpose registers | 8w | - |
| PC | 1w | - |
| SP | 1w | - |
| EX | 1w | - |
| general interrupt address | 1w | not to be confused with IA,<br/> this is not saved / restored |
| flags | 2w | reserved |

This makes a total size of 16 words, perfectly fitting into a dynamically allocated piece of memory.