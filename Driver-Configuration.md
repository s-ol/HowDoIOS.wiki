The Driver Configuration describes the relations between the [Drivers](Driver) that are loaded on startup.
It consists of a list of drivers to load followed by a list of defaults, each preceded by the number of their entries respectively:

|         field | size  | notes     |
| ------------:|:-----:|:--------- |
|  num_drivers | 1w    | -         |
| l_driver_ids | 0..Nw | see below |
| num_defaults | 1w    | -         |
|   l_defaults | 0..Nw | see below |

## Driver Info
|       field | size  | notes                                                                  |
| -----------:|:-----:|:---------------------------------------------------------------------- |
| num_entries |    1w | -                                                                      |
|         ids | 0..Nw | ids of imported drivers, counted from the beginning of the driver list |

## Defaults
The defaults are used when spawning new processes after bootup. The default defaults to the first known driver implementing the interface if not specified here.

|    field  | size | notes                                                                    |
| ---------:|:----:|:------------------------------------------------------------------------ |
| interface |  1w  | the interface id                                                         |
|        id |  1w  | id of the exportin driver, counted from the beginning of the driver list |


## Everything below is deprecated
>The driver floppy is required to boot. It stores all available drivers that might be dynamically assigned >to the available hardware.
>
>## Format
>### Header Sector
>The 0-sector is used as a header.
>
>| field | size | notes |
>| ----- |:----:| ----- |
>| num_drivers | 1w | - |
>| driver_info_list | [num_drivers]w | linking to each drivers info |
>
>After this basic information it contains all driver infos, storing their name and code size:
>
>| field | size | notes |
>| ----- |:----:| ----- |
>| size | 1w | - |
>| packed_name | 1-9w | packed readable name. Max 0x12 chars long |
>***
>
>### Driver Sectors
>Every driver has it's own sector. The sector id doubles as the driver_info_list entry offset from the >start of the header.
>The driver will  be copied and run directly, and should confirm to the [Driver Standard](Driver).
>***
>
>An example floppy ready to assemble can be found in utils/driver_floppy.dasm.
