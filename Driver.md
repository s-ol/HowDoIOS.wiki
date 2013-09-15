_This is the first attempt to settle on a driver specification.
Everything is subject to change_

Driver Processes are special [libraries](Library) that create a layer of abstraction between user applications and the hardware.
Just like woth libraries, the first words resemble a function table, although drivers have two more fixed hooks, `setup` and `interrupt`:

| field | size | notes |
| ----- |:----:| ----- |
| num_exports| 1w | number of exports, including the fixed hooks |
| init | 1w | called once at first use of driver |
| exit | 1w | called once when driver is about to get shut down |
| setup| 1w | called once at first use of driver<br>parameters: `hardware ID` |
| interrupt | 1w | called every time a registered interrupt get's sent<br>parameters: `interrupt` |
| other_exports | ?w | parameters according to calling convention |

`interrupt` captures the interrupts registered with [DRIVER_REGISTER_INT](Syscall#driver-driverdasm).

Below that, there should be a standard routine, that performs regular actions / checks etc.
To save process time, drivers should always do an INT [PROC_SKIP](Syscall#proc-procdasm) instead of idling.

## Export functions
The export table can be acquired by user applications with the [LIB_GET_EXPORTS](Syscall#lib-libdasm) syscall.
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

## Interating with the driver
Program -> Driver interaction is just like with [libraries](Library#program_interaction).
The driver has no special options to communicate with user programs, he needs to keep a list of handlers or pid's to talk to ([MSG_*](Syscall#message_msgdasm))

## Bypassing the Driver
Sometimes it might be useful for applications to bypass the driver and use the hardware in "real mode".
This cane be done using the [DRIVER_BYPASS](Syscall#driver-driverdasm) syscall.
It will only work if no other application has claimed the hardware.