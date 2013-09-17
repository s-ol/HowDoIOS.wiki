Syscalls are a way for user programs to communicate with the OS. 
By using syscalls, the user program can use IO functions, interface with hardware and do some other (cool) things.

## Usage
Syscalls are called by raising a software interrupt with the syscalls id.

You can include api.dasm in your project to comfortably call the syscalls by their names or type out the codes directly:
    INT [os_version]
    INT 0xf000
will both set A to the HowDoIOS version.  
Like function calls, syscalls may modify registers A, B and C and return a value in A.

## List
### OS (os.dasm)
|   | id | literal | description |
|:-:|:-- |:------- |:----------- |
| ![done][done] | 0xf000 | OS_VERSION | returns the OS' Version in A. MMMMMMMMmmmmmmmm M=Major m=minor |
| ![untested][untested] | 0xf001 | OS_SHUTDOWN | shuts the system down (kills all processes and halts) |
***
### PROC (proc.dasm)
|   | id | literal | description |
|:-:|:-- |:------- |:----------- |
| ![untested][untested] | 0xf010 | PROC_EXIT | terminates the current (calling) process |
| ![done][done] | 0xf011 | PROC_GETID | returns pid of the calling process |
| ![broken][broken] | 0xf012 | PROC_FORK | copies the calling process. returns the child pid in the main, 0 in the child process |
| ![untested][untested] | 0xf013 | PROC_KILL | terminates process with pid |
| ![untested][untested] | 0xf014 | PROC_EXEC | creates a new process from the memory at A, returns the new pid |
| ![untested][untested] | 0xf015 | PROC_SKIP | skips current process / slice (give other processes more time) |is directly mapped to _threading_next_slice, see handler.dasm |
***
### IO (io.dasm)
|   | id | literal | description |
|:-:|:-- |:------- |:----------- |
| ![broken][broken] | 0xf020 | PUTS | writes string at A to the console (if connected) |	
| ![broken][broken] | 0xf021 | GETS | waits for a string on the console, write to A (if connected) |	
| ![broken][broken] | 0xf022 | FOPEN | opens file with name string at A, returns file descriptor or 0 in A |	
| ![broken][broken] | 0xf023 | FCLOSE | closes file descriptor A |	
| ![broken][broken] | 0xf024 | FPUTS | writes string at B into file A, starting from current cursor |
| ![broken][broken] | 0xf025 | FGETS | gets zero-teminated string from file A to memory at B |
| ![broken][broken] | 0xf026 | FGETSN | gets zero-terminated string or C words from file A to memory at B |
| ![broken][broken] | 0xf027 | FSEEK | seeks forward B words in file A, starting from current cursor |
| ![broken][broken] | 0xf028 | FPOS | goes to position B words from start of file A |	
| ![broken][broken] | 0xf029 | FWRITE | writes C words from B into file A |	
| ![broken][broken] | 0xf02a | FREAD | reads C words from file A into memory at B, starting from current cursor |
***
### UTILS (utils.dasm)
|   | id | literal | description |
|:-:|:-- |:------- |:----------- |
| ![untested][untested] | 0xf030 | MEMSET | sets memory between (including) A and B to C |
| ![untested][untested] | 0xf031 | MEMCPY | copies memory between (including) A and B too memory starting at C |
| ![untested][untested] | 0xf032 | STRCMP | compares two strings, returns 1 on success, B is the last character tested |
***
### HARDWARE (hw.dasm)
|   | id | literal | description |
|:-:|:-- |:------- |:----------- |
| ![broken][broken] | 0xf040 | CLAIM_HARDWARE | turns off interrupts with message A in all other processes |
| ![broken][broken] | 0xf041 | RELEASE_HARDWARE | reenables interrupts for message A in other processes |
| ![broken][broken] | 0xf042 | REGISTER_INTERRUPT | registers the interrupt handler for message A at B |
| ![broken][broken] | 0xf043 | REMOVE_INTERRUPT | removes the interrupt handler for message A |
***
### MESSAGE (msg.dasm)
|   | id | literal | description |
|:-:|:-- |:------- |:----------- |
| ![broken][broken] | 0xf050 | MSG_POLL | polls a message from the queue into memory at A, returns 1 on success, 0 if no new message |
| ![broken][broken] | 0xf051 | MSG_SEND | sends message B to process with id A |
***
### MEMORY MANAGEMENT (mem.dasm)
|   | id | literal | description |
|:-:|:-- |:------- |:----------- |
| ![done][done] | 0xf060 | MEM_ALLOC | allocates A words of memory for the current process, returns 0 or the address |
| ![untested][untested] | 0xf061 | MEM_FREE | frees the memory at A |
*** 
   
![done][done] finished 
![untested][untested] not tested 
![broken][broken] not implemented / broken 


[done]: http://i.imgur.com/sP5cqwu.png "done icon"
[untested]: http://i.imgur.com/crFjkxm.png "untested icon"
[broken]: http://i.imgur.com/Otx8K0g.png "broken icon"