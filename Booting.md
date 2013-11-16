During the boot process a lot of different things happen. This is an attempt to structure my ideas in order to prepare for implementation of drivers-2.0.

1. The Hardware is enumerated and a list of hardware is kept. The first found LEM and keyboard are used as primary display IO systems during bootup, the first M35FD id is stored for later use.
2. The floppy is checked for a driver segment. If it doesn't exist or if the user presses the delete key during bootup, the driver selection is done interactively. The user is asked to save the data on the floppy.
3. The OS launches the driver processes. Each driver is then copied to memory, relocated. The exports are stored and the imports are sent too it. The standard drivers for each interface are set according to the driver configuration data.
4. A shell process is spawned.