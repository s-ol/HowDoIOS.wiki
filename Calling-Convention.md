Every function should match the RFC X1000 (Registercall) convention, ~~as seen on [0x10cwiki][1]:~~ (offline)
* the called function may change contents of the A, B and C registers and return a single-word value in A, it may also have usable info in the B and C registers, **although these won't be usable from within C and therefore can't be the main purpose of the function.**
* additional parameters and the return address are to be pushed on the stack before jumping to the function
* on return, the calling ( **not the calling** ) code has to remove additional parameters from the stack

[1]: http://0x10cwiki.com/wiki/Calling_convention#A_suggested_calling_convention:_RFC_X1000_-_Registercall