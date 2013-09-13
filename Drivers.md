_This is the first attempt to settle on a driver specification.
Everything is subject to change_

Driver Processes are special processes that create a layer of abstraction between user applications and the hardware.
The first words resemble two function tables. The first one fixed-size (3w), the second one varying:

| field | size | notes |
| ----- |:----:| ----- |
| init | 1w | called once at bootup / first use of driver<br>parameters: `hardware ID` |
| exit | 1w | called once when driver is about to get shut down |
| interrupt | 1w | called every time a registered interrupt get's sent<br>parameters: `interrupt` |
| export_size | 1w | number of following entries |
| exports | ?w | parameters according to calling convention |

Interrupts can be registered / unregistered with DRIVER_REGISTER/REMOVE_INT.

Below that, there should be a standard routine, that performs regular actions / checks etc.
To save process time, drivers should always do an INT PROC_SKIP instead of idling.

## Export functions
The export table can be acquired by user applications with the DRIVER_GET_EXPORTS syscall.
A driver should provide a header file with matching function prototypes:
```
#define DRIVER_EXAMPLE_FUNC1 [_driver_example_func1]
#define DRIVER_EXAMPLE_FUNC2 [_driver_example_func2]
[...]

:driver_id_table
:_driver_example_func1 dat 0
:_driver_example_func2 dat 0
[...]
```

To call the export functions race-conditonless, a special calling routine should be used:
```
:call_driver
 IAQ 1 ; queueing on
 XOR [SP], [SP+1]
 XOR [SP+1], [SP] ; swap RET and
 XOR [SP], [SP+1] ; exported function
 JSR POP ;jump
 IAQ 0 ; queing off - note that this happens in userspace
 SET PC, POP ; return

; calling:
 SET PUSH, DRIVER_EXAMPLE_FUNC2
 JSR call_driver
```

In order not to completely block multitasking when performing time-expensive operations, exported functions 
**should not take a long time**. It is advised that longer operations are stored somehow and resumed from the driver's main function.
***

## Bypassing the Driver
Sometimes it might be useful for applications to bypass the driver and use the hardware in "real mode".
This cane be done using the DRIVER_BYPASS syscall.
It will only work if no other application has claimed the hardware.
If the message is claimed, all interrupts will be sent to the [interrupt address](Multitasking) of the claiming process.