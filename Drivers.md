_This is the first attempt to settle on a driver specification.
Everything is subject to change_

Driver Processes are special processes that create a layer of abstraction between user applications and the hardware.
The first word of a driver should be 0x9782 (`ADD PC, 4`). This will make a jump past the next four words resembling a function table:

| field | size | notes |
| ----- |:----:| ----- |
| init | 1w | called once at bootup / first use of driver<br>parameters: `hardware ID` |
| exit | 1w | called once when driver is about to get shut down |
| interrupt | 1w | called every time a registered interrupt get's sent<br>parameters: `interrupt` |
| app_call | 1w | called every time an user app wants something<br>parameters: **null**, `action`[, `arg1`[, `arg2`...] |

Below that there has to be a "main" routine that gets called regularily, just like every other process.
In order not to waste time not doing anything, drivers should call "PROC_SKIP" when idling.

User applications interact with drivers via the app_call hook. Note that because of the syscall syntax the parameter in `A` is worthless (the driver id). `B` contains the `action`, if existing, parameters are in the C register and on the stack (beneath the return adress, see [[Calling Convention]]).

## Bypassing the Driver
Sometimes it might be useful for applications to bypass the driver and use the hardware in "real mode".
This cane be done using the CLAIM_HARDWARE syscall.
It will only work if no other application has claimed the hardware.
If the message is claimed, all interrupts will be sent to the [interrupt address](Multitasking) of the claiming process.