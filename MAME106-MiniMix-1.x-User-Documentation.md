#  MAME106 MiniMix 1.x User Documentation
 A Multiple Arcade Machine Emulator, for 68060 FPU compatible Amiga classic.
This is a fork of Mame106 from 2006, made in 2024.
The licence is GPL. Be advised this application needs roms that are all very strictly copyrighted.

## Manual
* [Prerequesite and installation](#prerequesite-and-installation])
* [General use](#general-use)
* [Display configuration Panel](#display-configuration-panel)
* [Audio Configuration Panel](#audio-configuration-panel)
* [Controllers Panel](#Controllers-panel)
* [Miscellaneous Configuration](#miscellaneous-configuration)
* [Best Usage and Hints](#best-usage-and-hints)

## Prerequesite and installation
 This need a 68060 with FPU or equivalent. In terms of speed this is more likely to need a piStorm accelerator  with a RaspberryPi3 or 4.
the FPU has to manage the "double" format, which is not the case of the 68040 FPU. Yet, even if emu68 tells it is a 68040, double float are managed.
(For the story, this is only because of mame's internal cycle timer which is in 10^-18 precision.)

 This emulator will make use of RTG Video drivers, P96 or CyberGfx. Actually, most games need more than 256 colors, so you will need this in most case. Games will 256 colors or less can use AGA screens.

 You will need a working AHI Audio driver installed, else no sound (but will work).

 You will need MUI for the interface. Yet if MUI is not found you can use command lines for help, list known archives, and start a game with the command "mame106 archive".

 To install, just copy the directory. The main executable will search its ressource around him by default. 
 This program will write many configuration files in a "user" directory. If you select the icon and go to information, to the tooltip page you can set USERDIR to any place, else it will be aside the app.
 
## General use
 This Emulator needs rom in "roms" directory. You can change the rom directory in Miscellaneous panel. 

Note anything you set in the configuration panel is saved to user/main.cfg in xml format.
 Then mame's internal 

## Display configuration Panel
## Audio Configuration Panel
## Controllers Panel
## Miscellaneous Configuration
## Best Usage and Hints

