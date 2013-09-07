Syscalls a way for user programs to communicate with the OS. 
By using syscalls, the user program can use IO functions, interface with hardware and do some other (cool) things.

## Usage
Syscalls are called by raising a software interrupt with the syscalls id.

You can include api.dasm in your project to comfortably call the syscalls by their names or type out the codes directly:
    INT [os_version]
    INT 0xf000
will both set A to the S0lllOS version.  
Like function calls, syscalls may modify registers A, B and C and return a value in A.

## List
### OS (os.dasm)
**![done](http://i.imgur.com/sP5cqwu.png) OS_VERSION (0xf000)**
returns the OS' Version in A. MMMMMMMMmmmmmmmm M=Major m=minor
	
**![done](http://i.imgur.com/Otx8K0g.png)OS_SHUTDOWN (0xf001)**
shuts the system down (kills all processes and halts)
***
### PROC (proc.dasm)
**![done](http://i.imgur.com/Otx8K0g.png)PROC_EXIT (0xf010)**
terminates the current (calling) process

**![done](http://i.imgur.com/sP5cqwu.png)PROC_GETID (0xf012)**
returns pid of the calling process

**![done](http://i.imgur.com/Otx8K0g.png)PROC_FORK (0xf012)**
copies the calling process. returns the child pid in the main, 0 in the child process

**![done](http://i.imgur.com/Otx8K0g.png)PROC_KILL (0xf013)**
terminates process with pid

**![done](http://i.imgur.com/Otx8K0g.png)PROC_EXEC (0xf014)**
creates a new process from the memory at A, returns the new pid

**![done](http://i.imgur.com/crFjkxm.png)PROC_SKIP (0xf015)**
skips current process / slice (give other processes more time)
is directly mapped to _threading_next_slice, see handler.dasm
***
### IO (io.dasm)
**![done](http://i.imgur.com/Otx8K0g.png)PUTS (0xf020)**
writes string at A to the console (if connected)
	
**![done](http://i.imgur.com/Otx8K0g.png)GETS (0xf021)**
waits for a string on the console, write to A (if connected)
	
**![done](http://i.imgur.com/Otx8K0g.png)FOPEN (0xf022)**
opens file with name string at A, returns file descriptor or 0 in A
	
**![done](http://i.imgur.com/Otx8K0g.png)FCLOSE (0xf023)**
closes file descriptor A
	
**![done](http://i.imgur.com/Otx8K0g.png)FPUTS (0xf024)**
writes string at B into file A, starting from current cursor

**![done](http://i.imgur.com/Otx8K0g.png)FGETS (0xf025)**
gets zero-teminated string from file A to memory at B

**![done](http://i.imgur.com/Otx8K0g.png)FGETSN (0xf026)**
gets zero-terminated string or C words from file A to memory at B

**![done](http://i.imgur.com/Otx8K0g.png)FSEEK (0xf027)**
seeks forward B words in file A, starting from current cursor

**![done](http://i.imgur.com/Otx8K0g.png)FPOS (0xf028)**
goes to position B words from start of file A
	
**![done](http://i.imgur.com/Otx8K0g.png)FWRITE (0xf029)**
writes C words from B into file A
	
**![done](http://i.imgur.com/Otx8K0g.png)FREAD (0xf02a)**
reads C words from file A into memory at B, starting from current cursor
***
### UTILS (utils.dasm)
**![done](http://i.imgur.com/crFjkxm.png)MEMSET (0xf030)**
sets memory between (including) A and B to C

**![done](http://i.imgur.com/crFjkxm.png)MEMCPY (0xf031)**
copies memory between (including) A and B too memory starting at C

**![done](http://i.imgur.com/crFjkxm.png)STRCMP (0xf032)**
compares two strings, returns 1 on success, B is the last character tested
***
### HARDWARE (hw.dasm)
**![done](http://i.imgur.com/Otx8K0g.png)CLAIM_HARDWARE (0xf040)**
turns off interrupts with message A in all other processes

**![done](http://i.imgur.com/Otx8K0g.png)RELEASE_HARDWARE (0xf041)**
reenables interrupts for message A in other processes

**![done](http://i.imgur.com/Otx8K0g.png)REGISTER_INTERRUPT (0xf042)**
registers the interrupt handler for message A at B

**![done](http://i.imgur.com/Otx8K0g.png)REMOVE_INTERRUPT  (0xf043)**
removes the interrupt handler for message A
***
### MESSAGE (msg.dasm)
**![done](http://i.imgur.com/Otx8K0g.png)MSG_POLL (0xf050)**
polls a message from the queue into memory at A, returns 1 on success, 0 if no new message

**![done](http://i.imgur.com/Otx8K0g.png)MSG_SEND (0xf051)**
sends message B to process with id A
***
### MEMORY MANAGEMENT (mem.dasm)
**![done](http://i.imgur.com/sP5cqwu.png)MEM_ALLOC (0xf060)**
allocates A words of memory for the current process, returns 0 or the address

**![done](http://i.imgur.com/crFjkxm.png)MEM_FREE (0xf061)**
frees the memory at A
***
   
   
![done](http://i.imgur.com/sP5cqwu.png) finished
![done](http://i.imgur.com/crFjkxm.png) not tested
![done](http://i.imgur.com/Otx8K0g.png) not implemented / broken