# MAME106 Minimix Developper notes

## Quick original Mame106 sources presentation.

The Mame engine only use one cpu thread to emulate all the CPU, sound chip, and video. 

 The whole init sequence for a game is in mame.c and is explained at the comment on top of source. Then the main loop is in run_game, but everything happens under calls to cpuexec_timeslice(), in **cpuexec.c**.

 cpuexec_timeslice() would execute the CPU emulations in turns,  for an amount of time, then trigger callback functions for interuptions or anything, if there are. The time slice lengths and interuption callbacks are managed by timer.c . It manages a gant diagram with timed events set by functions like mame_timer_set(). This is used everywhere in the emulator. Some machines would need to have many time slice, some other just a few per frame.


 The sound and video updates are triggered by a "vblank interupt" that actually asks for sound and image rendering, under cpuexec_timeslice(). Some machines need to have more than one video refresh call per frame, so the clipping rectangle passed to video update functions may only ask a vertical part of the screen. The image is then finally rendered to real screen once by frame, calling osd_update_video_and_sound(). All functions with name starting with osd_ are to be implemented for each native machines.
  

 Another big part to understand in MAME source is **memory.c** . All emulated cpu read and write memory calls are managed by a system that allow to have "read" or "write" callback functions, per memory regions. This is the same system for 8,16,32 bit architecture, big or little endian.
 This is an important bottleneck for everything.


 When a machine BUS architecture is 16b, MAME would allocate and manage memory in 2bytes words (short) by value, so an Amiga emulating a 68000 would store in the same way. running on a PC intel (little endian), it inverts bytes "by 2" in memory compared to the original machine order. The same would happen in an Amiga (big endian) would emulate a 16bit intel.
To make it clear "Memory is stored by value according to the bus size".  This is the reason some 8bit read/Write memory functions use a "xor 1" mask, to invert the least bit and get the effective emulated adress. Compilation word LSB_FIRST is true on intel and false on Amiga, to allow testing native machine byte "endianess".
 
##  How is the code organized ?

 Amiga specific sources are in amigamame106, original v106 sources are forked in mame106.
  The descriptions of games and machines are in mame106/drivers/xxxx.c files. At the bottom of each of these files you will find macro GAME() or GAMEB(). those macros creates structures that defines the game names, roms, then init functions and video update function. Then all these struct are pointed in list "Drivers".

  Also in drivers/xxxx.c:  The description between macro MACHINE_DRIVER_START() and MACHINE_DRIVER_END() are determinant to understand machine description. macro ADDRESS_MAP_START() / ADDRESS_MAP_END() is where the memory region callbacks are defined, for each machines.
 
 Some drivers extends some other to factorize code. Parts of drivers code are sometimes also in machine/xxxx.c

 
 The video update function is always in vidhdrw/xxxx.c with same file name as the driver. This is always simple pixel drawing, using a priority buffer or not, in far to near or near to far order. Video emulation is always per machine because they tend to be very machine specific and may or may not use code in drawgfx.c and tilemap.c where are commonly shared draw functions.
  
 all cpu code emulations are under directory cpu/ , all sound chip emulation under sound/ .
 Now you know all you need to know about those old branches of MAME.


