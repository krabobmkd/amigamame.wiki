#  MAME106 MiniMix 1.x User Documentation
 A Multiple Arcade Machine Emulator, for 68060 FPU compatible Amiga classic.
This is a fork of Mame106 from 2006, made in 2024.
The licence is GPL. Be advised this application needs roms that are all very strictly copyrighted.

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

 This emulator will make use of RTG Video drivers, P96 or CyberGfx. Actually, Games with 256 colors or less can use AGA.
 You will need an AHI Audio driver, else no sound (but will work).

 You will need MUI for the interface. If MUI is not found you can still use command lines for help, list known archives, and start a game with the command "mame106 archive".

 To install, just copy the directory. The main executable will search its ressource around him by default. 
** This program will write many configuration files in a "user" directory. If you select the icon and go to information, to the tooltip page you can set USERDIR to any place, by default it will be aside the app.**

***
 
## General use
 This Emulator needs roms in "roms" directory. You can change the roms directory in Miscellaneous panel. 
 You have to use roms from Mame106 romset , or MameAdvance romset. 
**Most rom archives from older MAME version will not work ** This is not idea to install the whole romsets, only a selection of MAME106 archives are supported. 
 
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
 * Esc Quit game.
 * F3 reset
 * F4 show palette
 * F7 and Shift-F7 : load save state, then press a numeric pad number for slots.
 * Help Key display performance

***
## Display configuration Panel
## Audio Configuration Panel
## Controllers Panel
## Miscellaneous Configuration
## Best Usage and Hints

