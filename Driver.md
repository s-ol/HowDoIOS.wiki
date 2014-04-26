_This is the ~~first~~ **second** attempt to settle on a driver specification._
**Everything is subject to change**_

A Driver Processes is a Process implementing at least one [Driver Specification](#Specifications).

## Using Drivers
To use a driver a process must add it's interface(s) to his [Dependencies](Binary Interface#Dependencies).
An Interface should provide a "header file" that allows easy access to the exports via syscalls.
_In the far future there might be an import-relocation table, but that is not planned for now_

## Driver Anatomy
A driver follows, like any other process, the general outline described in the [[Binary Interface]].
To create your driver, you need to check the [list below](#Specifications) for the interfaces to implement.
These interface ids are then placed in the interface list in the binary's header, the exports described in the table below in the exports list.
Should there be no specification for your interface in the list below, [open an Issue](https://github.com/S0lll0s/HowDoIOS/issues/new) or [edit this page on the wiki](/_edit).

Unlike libraries _(?)_ drivers have their own process, meaning that their entry point (first word below header) is indeed run. In order not to waste kernel time drivers should usually issue a [PROC_SKIP](Syscall#proc-procdasm) interrupt.

Hardware drivers are also advised to register interrupt handlers via the [Hardware Syscalls](Syscall#hardware-hwdasm) in order to react to their hardware's interrupts.

Every interface is supposed to export (*init()) and (*exit())

### Specifications
uint = unsigned int, int = signed int.
`(*type)( args )` means the field is a function pointer, `uint` means its a value.
<table>
<tr><th width="200px">field</th><th width="200px">type</th><th>description</th></tr>
<tr><td colspan="3" align="center"><b>HARDWARE</b> - Hardware ID (<i>virtual</i>)<br/>this interface is virtual, it can only be used as an import</td></tr>
<tr><td colspan="3" align="center"><b>BLOCK_IO</b> - Block-based I/O (eg. for M35FD)</td></tr>
<tr>
  <td>init()</td>
  <td>(*void)()</td>
  <td>called once when the driver is loaded</td>
</tr>
<tr>
  <td>exit()</td>
  <td>(*void)()</td>
  <td>called once when the system is going down or the driver is unloaded</td>
</tr>
<tr>
  <td>blocksize</td>
  <td>uint</td>
  <td>size of a single block, in words</td>
</tr>
<tr>
  <td>blocks</td>
  <td>uint</td>
  <td>number of existing blocks</td>
</tr>
<tr>
  <td>load( id, *dest )</td>
  <td>(*void)( uint, *uint )</td>
  <td>load block `#id` into buffer at `dest`</td>
</tr>
<tr>
  <td>store( *src, id )</td>
  <td>(*void)( uint, *uint )</td>
  <td>store buffer at `src` in block `#id`</td>
</tr>
<tr><td colspan="3" align="center"><b>FILESYSTEM</b> - Filesystem to store data organized in files</td></tr>
<tr>
  <td>init()</td>
  <td>(*void)()</td>
  <td>called once when the driver is loaded</td>
</tr>
<tr>
  <td>exit()</td>
  <td>(*void)()</td>
  <td>called once when the system is going down or the driver is unloaded</td>
</tr>
<tr>
  <td>fopen( filename )</td>
  <td>(*uint)( const char[] )</td>
  <td>opens a file for reading and writing, returns intern file descriptor or 0</td>
</tr>
<tr>
  <td>fclose( fd )</td>
  <td>(*void)( uint )</td>
  <td>closes a file</td>
</tr>
<tr>
  <td>freads( fd, *buffer )</td>
  <td>(*uint)( uint, char[] )</td>
  <td>reads from file `fd` until a `\0` character is detected. Returns number of read words. <b>WARNING: Overflows</b></td>
</tr>
<tr>
  <td>freadn( fd, size, *buffer )</td>
  <td>(*uint)( uint, uint, char[] )</td>
  <td>reads from `size` words from file `fd` into buffer at `buffer`. Returns number of read words (EOF)</td>
</tr>
<tr>
  <td>fwrites( fd, *buffer )</td>
  <td>(*uint)( uint, char[] )</td>
  <td>writes from buffer `buffer` to file `fd` until a `\0` character is detected. Returns number of written words</td>
</tr>
<tr>
  <td>fwriten( fd, size, *buffer )</td>
  <td>(*void)( uint, uint, char[] )</td>
  <td>writes `size` words from buffer at `buffer` to file `fd`</td>
</tr>
<tr>
  <td>fseekf( fd, amount )</td>
  <td>(*uint)( uint, uint )</td>
  <td>seeks `amount` words forwards in file `fd`. Returns number of seeked words (EOF)</td>
</tr>
<tr>
  <td>fseekb( fd, amount )</td>
  <td>(*uint)( uint, uint )</td>
  <td>seeks `amount` words backwards in file `fd`. Returns number of seeked words (Start O F)</td>
</tr>
</table>
***
##**Everything below is deprecated**
>Driver Processes are a mix of [libraries](Library) and processess, that create a layer of abstraction >between user applications and the hardware.
>~~Just like with libraries, the first words resemble a function table, although drivers have two more fixed hooks, `setup` and `interrupt`:~~
>**I need to redo the header and general binary interface.**
>
>## Export functions
>The export table can be acquired by user applications with the [LIB_GET_EXPORTS](Syscall#lib-libdasm) >syscall.
>A driver should provide a header file with matching function prototypes:
>```
>#define DRIVER_EXAMPLE_FUNC1 [_driver_example_func1]
>#define DRIVER_EXAMPLE_FUNC2 [_driver_example_func2]
>[...]
>
>:driver_id_table
>:_driver_example_func1 dat 0
>:_driver_example_func2 dat 0
>[...]
>```
>
>## Interacting with the driver
>Program -> Driver interaction is just like with [libraries](Library#program_interaction).
>The driver has no special options to communicate with user programs, he needs to keep a list of handlers >or pid's to talk to ([MSG_*](Syscall#message_msgdasm))
>
>## Bypassing the Driver
>Sometimes it might be useful for applications to bypass the driver and use the hardware in "real mode".
>This cane be done using the [DRIVER_BYPASS](Syscall#driver-driverdasm) syscall.
>It will only work if no other application has claimed the hardware.
