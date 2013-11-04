_**This entry is deprecated!** whilst most of it will still be right after I am done with [Drivers](Driver), some of it will change. Be advised._

All Applications and drivers that have to be loaded after boot time have to confirm to this standard [or any other binary interface, should they be supported some day].

Header
------

| field | size | notes |
| ----- |:----:| ----- |
| magic number | 1w | **0x4110**. The magic number that makes the file recognizable as an executable.<br/> |
| header version | 1w | MMMMMMMMmmmmmmmm: **M**ajor, **m**inor.<br/>This version is 1.0, represented as 0x0100 |
| header size | 1w | full header size |
| code & data size | 1w | full file size, including all pre-allocated memory |
| flags | 1w | 111111111111IOdl: **I**nput driver, **O**utput driver, **d**river, **l**ibrary |
| relocation table | 1..Nw | see below |
| exports table | 1..Nw | see below |

Relocation Table
----------------
The code relocation table is a list of fixups. Every label you use should be on this list.
Note that short literals are not supported.

| field | size | notes |
| ----- |:----:| ----- |
| num fixups | 1w | number of entries (or 0) |
| fixup address | 0-Nw | the word that should be fixed. Fixing is done by adding the binary's offset from 0x0000 to this word |

Exports table
-------------
Export tables are used by libraries and drivers to give other processess the location of their routines.
Libraries can have any processess they want here, drivers need to start with fixed hooks (see [[Driver]] for more info).
All routines in this table must confirm too the [[Calling Convention]]

| field | size | notes |
| ----- |:----:| ----- |
| num entries| 1w | number of entries (leave at 0 for applications) |
| routine address | 0-Nw | the word that should be jumped too |


