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
**![done][done] OS_VERSION (0xf000)**
returns the OS' Version in A. MMMMMMMMmmmmmmmm M=Major m=minor
	
**![untested][untested]OS_SHUTDOWN (0xf001)**
shuts the system down (kills all processes and halts)
***
### PROC (proc.dasm)
**![untested][untested]PROC_EXIT (0xf010)**
terminates the current (calling) process

**![done][done]PROC_GETID (0xf011)**
returns pid of the calling process

**![broken][broken]PROC_FORK (0xf012)**
copies the calling process. returns the child pid in the main, 0 in the child process

**![untested][untested]PROC_KILL (0xf013)**
terminates process with pid

**![untested][untested]PROC_EXEC (0xf014)**
creates a new process from the memory at A, returns the new pid

**![untested][untested]PROC_SKIP (0xf015)**
skips current process / slice (give other processes more time)
is directly mapped to _threading_next_slice, see handler.dasm
***
### IO (io.dasm)
**![broken][broken]PUTS (0xf020)**
writes string at A to the console (if connected)
	
**![broken][broken]GETS (0xf021)**
waits for a string on the console, write to A (if connected)
	
**![broken][broken]FOPEN (0xf022)**
opens file with name string at A, returns file descriptor or 0 in A
	
**![broken][broken]FCLOSE (0xf023)**
closes file descriptor A
	
**![broken][broken]FPUTS (0xf024)**
writes string at B into file A, starting from current cursor

**![broken][broken]FGETS (0xf025)**
gets zero-teminated string from file A to memory at B

**![broken][broken]FGETSN (0xf026)**
gets zero-terminated string or C words from file A to memory at B

**![broken][broken]FSEEK (0xf027)**
seeks forward B words in file A, starting from current cursor

**![broken][broken]FPOS (0xf028)**
goes to position B words from start of file A
	
**![broken][broken]FWRITE (0xf029)**
writes C words from B into file A
	
**![broken][broken]FREAD (0xf02a)**
reads C words from file A into memory at B, starting from current cursor
***
### UTILS (utils.dasm)
**![untested][untested]MEMSET (0xf030)**
sets memory between (including) A and B to C

**![untested][untested]MEMCPY (0xf031)**
copies memory between (including) A and B too memory starting at C

**![untested][untested]STRCMP (0xf032)**
compares two strings, returns 1 on success, B is the last character tested
***
### HARDWARE (hw.dasm)
**![broken][broken]CLAIM_HARDWARE (0xf040)**
turns off interrupts with message A in all other processes

**![broken][broken]RELEASE_HARDWARE (0xf041)**
reenables interrupts for message A in other processes

**![broken][broken]REGISTER_INTERRUPT (0xf042)**
registers the interrupt handler for message A at B

**![broken][broken]REMOVE_INTERRUPT  (0xf043)**
removes the interrupt handler for message A
***
### MESSAGE (msg.dasm)
**![broken][broken]MSG_POLL (0xf050)**
polls a message from the queue into memory at A, returns 1 on success, 0 if no new message

**![broken][broken]MSG_SEND (0xf051)**
sends message B to process with id A
***
### MEMORY MANAGEMENT (mem.dasm)
**![done][done]MEM_ALLOC (0xf060)**
allocates A words of memory for the current process, returns 0 or the address

**![untested][untested]MEM_FREE (0xf061)**
frees the memory at A
***
   
   
![done][done] finished
![untested][untested] not tested
![broken][broken] not implemented / broken

[done]: http://i.imgur.com/sP5cqwu.png "done icon"
[untested]: http://i.imgur.com/crFjkxm.png "untested icon"
[broken]: http://i.imgur.com/Otx8K0g.png "broken icon"