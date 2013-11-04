Everything below is deprecated, even though parts of it are still valid. This page must rest until [Drivers](Driver) are fully fleshed out.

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