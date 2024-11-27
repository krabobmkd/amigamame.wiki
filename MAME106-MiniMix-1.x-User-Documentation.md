#  MAME106 MiniMix 1.x User Documentation
 A Multiple Arcade Machine Emulator, for 68060 FPU compatible Amiga classic.
This is a fork of Mame106 from 2006, made in 2024.
The licence is GPL. Be advised this application needs roms that are all very strictly copyrighted. You should also refer to the original Mame106 documentation at mamedev.org. Keep in mind this fork is not the original MAME.

 This version try to focus on speed over accuracy, which was not the case of the original 106 sources, and so a lots of modifications were and will be done. "MiniMix" also aim to focus on specific Amiga controllers integration, for up to 4 players.
 MiniMix nitegrates a special sound mixer to have nice sound even if things slow down.

 That said, expect around 80% of the speed on a Rpi3 pistorm. Performance differs heavily from games to games. Yet this is worked on.


## Manual
* [Prerequesite and installation](#prerequesite-and-installation])
* [General use](#general-use)
* [Display configuration Panel](#display-configuration-panel)
* [Audio Configuration Panel](#audio-configuration-panel)
* [Controllers Panel](#controllers-panel)
* [Miscellaneous Configuration](#miscellaneous-configuration)
* [Best Usage and Hints](#best-usage-and-hints)

## Prerequesite and installation
 This need a 68060 with Floating-Point-Unit. In terms of speed this is more likely to need a piStorm accelerator  with a RaspberryPi3 or 4.

 This emulator will make use of RTG Video drivers. Actually, Games with 256 colors or less can use AGA.
 You will need an AHI Audio driver, else no sound (but will work).

 You will need MUI for the interface. If MUI is not found you can still use command lines for help, list known archives, and start a game with the command "mame106 archive".

 To install, just copy the directory. The main executable will search its ressource around him by default. 
** This program will write many configuration files in a "user" directory. If you select the icon and go to information, to the tooltip page you can set USERDIR to any place, by default it will be aside the app.**

***
 
## General use
 This Emulator needs roms in "roms" directory. You can change the roms directory in Miscellaneous panel. 
 You have to use roms from Mame106 romset , or MameAdvance romset. 
**Most rom archives from older MAME version will not work** This is not a good idea to install the whole romsets, as only a selection of MAME106 archives are supported, you may not need bootlegs, etc.... 
 
Each games have a 8 characters name that identify their archive. a lot of games need a "parent rom" archive to run. The interface list indicates the parents.

 When you launch the App the first time, you have the list of all rom archives known. Press "Scan" button to search what you installed.
 Then found games are noted in bold, and the list "Show mode" will switch to "Display only found games".

 Then double click a game, or select it and press "Start". 

The default screen settings will try to open the best screen mode, default controls settings defines arrow key Alt/shit/Amiga keyboard keys and joystick/CD32 pads in port2 for player1. Also if the game use Analog inputs you can use your mouse in mouse port1. 
 ** Coins key are 5/6/7/8 in the upper row, Start button are 1/2/3/4 in the upper row, not in the numeric pad.**

Your panels preferences are saved in file user/main.cfg in xml format. 
 Mame's internal configuration system will write a xml configuration file for each game started, also in user dir. 
Delete these files will bring back default settings.


Once game is launch you can use key P to switch pause,
Tab key will open MAME's internal preference panel. The You can change keys attributions and things there. [Read controllers page about it](#controllers-panel)

Other in-game keys are:
 * Esc Quit game back to game list.
 * F3 reset
 * F4 show palette
 * F7 and Shift-F7 : load save state, then press a numeric pad number for slots.
 * F10 switch Workbench Window / Fullscreen.
 * Help Key display performance.

***
## Display configuration Panel
 The first settings in Display Panel will be applied to all games:
 * Draw Engine
   - **CGX Direct CPU** : 
      The cpu will copy directly pixels in memory when possible. This is the fastest choice for most video drivers, but scaling is slow.
      If your video drivers allow pixel acceleration, this may not be the best choice. 
   - **CPU Remap+ScalePixelArray  ** This will use Cybergraphics ScalePixelArray function, which in theory is GPU accelerated with fast scaling, which apprently is not the case with some implementations.
 * Screen Buffer
   - **Single**  Will draw directly on visible video memory, which does horizontal lines glitches. Yet your fastest option for current drivers.
   - **Triple Buffer CSV** uses the official Amiga way of doing multiple asynchronous, screen synchronized, screen buffer swapping, using the wonderfull function ChangeScreenBuffer() of intuition, which was the pride of AmigaOS. Unfortunately, most modern implementations tested will not support this.
   - **Double Buffer SVP** uses the very old graphics trick for doing double buffers before OS3, by using graphics's ScrollViewPort(). Unfortunately, most modern video driver implementations tested will also not support this.
* On Workbench 
   use a Workbench Windows instead of fullscreen at start. When game is running, you can switch that with F10 key.
* Bad Frameskip
  a Bad option that will actually slow down framerate a lot. Never use this ! Most games uses 75% of the time emulating CPU and 25% emulating screen. If you escape frames, only video emulation is passed, so the gain is ridiculous and most of the CPU emulated "creates no image", frame per second will go from 50 to 15. This is not what you want.

Then there is the preferences applied for games that share a specific resolution:
* **Screen Mode Selection**
  Screen mode is choosen automatically to fit best the game resolution, yet you can explicitly ask any mode here.
  If you have P96 drivers, it is an excellent idea to create resolutions that fits your favorite game with the P96 tool in sys:prefs that does that. Then automatic selction should select it.
 
* Full Screen
  By default the pixels arr

"Single","Triple Buffer CSB (slow if nasty driver)","Double Buffer SVP (Also slow if...)"


 Then the second part in frame will be applied for each games that fit this resolution and color mode.

***
## Audio Configuration Panel

***
## Controllers Panel

***
## Miscellaneous Configuration

***
## Best Usage and Hints

***

