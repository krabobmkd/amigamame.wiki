#  MAME106 MiniMix 1.x User Documentation
 This is a fork of the Multiple Arcade Machine Emulator v106, for 68060 FPU compatible Amiga, started in 2024.
The licence is GPL, sources at https://github.com/krabobmkd/amigamame. 
**This application needs roms that are all strictly copyrighted. **

 This version tries to focus on speed over accuracy to target a Pistorm rPi3 speed (or slower) and the integration of specific Amiga functions and controllers for up to 4 players.

 Manual:
* [Prerequesite and installation](#prerequesite-and-installation)
* [General use](#general-use)
* [Display Configuration Panel](#display-configuration-panel)
* [Display Configuration for Vector Games](#display-configuration-for-vector-games)
* [Audio Configuration Panel](#audio-configuration-panel)
* [Controllers Panel](#controllers-panel)
* [More buttons on parallel port joystick extension](#more-buttons-on-parallel-port-joystick-extension)
* [Amiga proportional Joysticks and analog controllers](#amiga-proportional-joysticks-and-analog-controllers)
* [Using MIDI IN instruments and devices as game controllers](#using-midi-in-instruments-and-devices-as-game-controllers)
* [Controllers Panel Examples](#controllers-panel-examples)
* [Miscellaneous Configuration](#miscellaneous-configuration)

Best Usage and Hints:
* [Create adapted Screen Modes](#create-adapted-screen-modes)
* [Using a rotated screen for Vertical Shooters](#using-a-rotated-screen-for-vertical-shooters)
* [Finetuning audio with AHIPrefs](#finetuning-audio-with-ahiprefs)
* [AGA and OCS Amiga native display](#aga-and-ocs-amiga-native-display)
* [Running 68060 version on Amiga OS4 PPC](#running-68060-version-on-amiga-os4-ppc)
* [Installing free Demoscene Demo ROMs](#installing-free-demoscene-demo-roms)


## Prerequesite and installation

- This needs a 68060 compatible CPU with Floating-Point-Unit.
- You need a RTG driver (old P96 or CGX) for better display. Yet on AGA we can remap any color mode to 256c 8bit screens.
- You will need an AHI Audio driver, else games will be mute. (Amiga Hardware Interface is free and very useful.)
- You will need MUI for the interface. If MUI is not found you can still use command line with  "Mame106 archivename". Also this App takes the best advantages of MUI5, you can download it at: https://github.com/amiga-mui/muidev/releases

 To install, just copy the directory. The main executable will search its resources around itself by default. 
 This program will write and read many configuration files in a "user" directory. 
 The App's icon tooltips can handle some options, select the icon and go to information, move to the tooltip page:
 You can set USERDIR=mypath to any place, else by default it will be aside the App (PROGDIR:user).

***
 
## General use
 This emulator needs zipped roms in "roms" directory. You can change the roms directory in Miscellaneous panel.

 ** You have to use roms from Mame106 romset , or MameAdvance romset. Most rom archives from other MAME version will not work**

 ![Game driver list interface](guideimg/mmdriverlist.gif)

Each game has an 8 character name that identifies their archive. A lot of games need a "parent rom" archive to run. The interface list indicates the parents.

 When you launch the App the first time, you have the list of all rom archives known. Press "Scan" button to search what you installed:
 then found games are noted in bold, and the list "Show mode" will switch to "Display only found games".

 Then double click a game, or select it and press "Start", to launch it. 

The default screen settings will try to open the best screen mode, default input control settings defines arrow key Alt/shift keyboard keys and joystick/CD32 pads in port2 for player1. Also if the game uses analog inputs you can use your mouse in mouse port1. 
 ** Coins key are 5/6/7/8 in the upper row, Start button are 1/2/3/4 in the upper row, not in the numeric pad.**

Your panels preferences are saved in file user/main.cfg in xml format. 
 Mame's internal configuration system will write a xml configuration file for each game started, also in user dir. 
Delete these files will bring back default settings.

Once game is launch you can use key P to switch pause,
**Tab key** will open MAME's internal preference panel. Then You can change keys attributions and things there. [Read controllers page about it](#controllers-panel) . We recommand you to be familiar with the internal config panel and keyboard shortcuts.
**Tilde key** upon the tab key, open and close a tuning menu during game that you manipulate with arrows. You can change brightness, but also can boost the sound volume per sound chip, which can be useful.
![MAME internal preference panel with Tab key](guideimg/internal.gif)

Other in-game keys are:
 * Esc Quit game back to game list. Also Quit internal tab config panel to game.
 * F3 reset
 * F4 show palette (use arrows to see the tilemaps base on some games)
 * F7 and Shift-F7 : load save state, then press a numeric pad number for slots.
 * F10 switch Workbench Window / Fullscreen.
 * Help Key displays performance.

***
## Display configuration Panel
 First of all:
**Don't use a "Screen Mode Promotion tool": Each game needs a specific resolution and color depth.**
Screen mode is choosen automatically at game start, else you can choose it explicitly here, each games sharing the same resolution and depth will use that mode.

![The display settings panel](guideimg/mmdisplay.gif)

 The first settings in Display Panel will be applied to all games:
 * Draw Engine
   - **CGX Direct CPU** Direct CPU pixel copy. This is the fastest choice for most video drivers when no scale is needed.
   - **CPU Remap+ScalePixelArray  ** This will use Cybergraphics ScalePixelArray function, which in theory is GPU accelerated with fast scaling, (it's not the case in the current piStorm VCore driver, but it may evolve)
 * Screen Buffer
   - **Single** Will draw on visible video memory, which can do horizontal lines glitches when fast. Yet your fastest option for current drivers.
   - **Triple Buffer CSB** The official Amiga way of doing multiple asynchronous, synched, screen buffer swapping, using ChangeScreenBuffer() of intuition. Unfortunately, current pistorm video driver implementation occurs huge cpu slowdown (it may evolve, I hope seriously.) If you use only AGA this is your best choice.
   - **Double Buffer SVP** uses the very old graphics trick for doing double buffers before OS3, by using graphics's ScrollViewPort(). Unfortunately, most modern video driver implementations tested will also not support this.
* **On Workbench ** Use a Workbench Windows instead of full screen at start. When game is running, you can switch that with F10 key.
* **Bad Frameskip** Do not emulate video chip one frame on two. Can only accelerate games in which slowings are due to Video emulation. Can only gain a few percentage of the emulated speed, and divide the frame rate by 2. CPU emulation can't be bypassed and does 80% of the job on most games.

Then there is the preferences applied for games that share a specific resolution:
* **Screen Mode Selection** Specify explicitly Screen mode instead of using automatic choice. Sometimes there is "no good" resolution available and if you have RTG drivers, it is an excellent idea to **create resolutions that fits your favorite game with the tool in sys:prefs.** Then automatic selection should select it. Look at: [Create adapted Screen Modes](#create-adapted-screen-modes)
 
...

***
## Display Configuration for Vector Games

 Since release 1.5, vector games are implemented. Of course they have no defined screen mode or resolution. These games have just "vector" as resolution string in the game list,and you can sort them by sorting with the resolution column. If you select a vector game, the Vector screen configuration will be enabled in the Display panel. There you can choose the applied rendering resolution, amongst other things (antialias, glow effect). Then if you let "Find Best" Screen Mode, it will choose a mode according to the applied screen vector resolution. By default rendering use 15bit RGB, you can select 32b RGB with option "HighColor", which will also be used by "Find Best" screen mode.

***
## Audio Configuration Panel

 You can enable or disable Audio, and change frequency.
 You need to install AHI, the "Audio Hardware Interface" on your AmigaOS.
 22Khz gives a very good quality, but it is important that your default AHI mode is also at least configured for 22Khz.
 If you have sound problems, use AHI configuration tool in Sys:Prefs/AHI .

Sound volume is most often low, but mixing is done per game according to measured data on real arcade machines. You may turn up your volume, but you can also use **Tilde key** menu during game, and with arrows you can reach and boost volume per Sound chip. This preference is saved in user/game.cfg, per game.

** Allow Extra Sample**
A few early games sound emulation can use a base of sound samples (basically QBert , dkong,...). If you want QBert to talk you need to enable that, and install a qbert.zip containing wav file in a samples directory. Watch out: roms/qbert.zip and samples/qbert.zip are two different files, and you can **NOT** use the same directory for roms and samples.
 You can change the samples path in Misc panel.

***
## Controllers Panel

 **Bad news: Most "Mitsumi" keyboards on Amiga classics (A1200,A500, ...) have most keys "interblocking" other keys on the keyboard**. This is a hardware limitation. It is said that Amigas with other keyboard models could have many more keys tested at the same time, but it is rare. If you keep a letter key pressed on A1200, all other keys on the same rows will not be seen. That's why you can only use Keyboard for one player using arrows and alt+shift. Mame MiniMix is preconfigured for this, and a second player on keys SDFE, but it would only be for rare hardware configurations. We recommand you to use primarily a CD32 7Button pad, greatly supported. 

Some compatible CD32 pads are currently produced:

 - there is something called "Boomerang B432" in stores. 
 - Amigakit used to produce their own CD32 pad model.
 - You can build one by using a SNES-like Usb pad and change the PCB like described here: https://www.daemonbite.com/ktrl/ktrl-cd32.html
 - adapter "Amega 32" (Mega Drive Gamepad to AmigaCD32 adapter) allows to use Sega Megadrive/Genesis 3 or 6 buttons pads, not mentioning it works with the dreaded "Sega Arcade Power Sticks (I&II)". (edited note: For having the chance to test some Megadrive 6bt controllers with Amega32, it is clearly my favorite now.)
 - monsterjoysticks.com, that build Arcade-cabinet like 7-button-joysticks, now sells a module to make them compatible with CD32 https://monsterjoysticks.com/cd32-retro-joystick-interface

MAME MiniMix support 2 CD32 pads plugged in the 2 first ports.

Additionally, Sega Master System pads with 2 buttons will also be OK on Port1 and 2, and Sega Megadrive/Genesis should also support 2 buttons without adapter: Sega used to wire the second button the same way as amiga mouses and CD32 pads, But be warned: **Never use an Amstrad+ or MSX2 2 button pads: the second button is wired to the 5v pin of the Amiga.** On Amiga 500 this is known to short circuit your CIA timer and kill things. Inform yourself and know what you do when you plug things, there were **no** Joystick standard and controllers are not necessarily "Plug and play". Particularly, Do not unplug a CD32 pad when the game is running.
 
![Controls by default for one player](guideimg/mmcontrolsdef.gif)

Mame106 MiniMix allows 1 to 4 simultaneous players and makes a point to adapts a variety of Amiga controllers to specifics arcade controllers. 
A very configurable matrix can decide to which player and with which hardware a port will be used: 
 - If a game allow 3 players, you can just select Player1, Player2, Player3 for 3 joysticks, it should be pre-configured.
 - *New for r1.7c:* If you select "Abstract Keys" instead, that joystick buttons and directions will need to be configured explicitly during game with tab key menu "General Input"/"This Game Input". That way you can configure additional buttons to a player, or for coins/start, or anything.

That configuration matrix allow pre-configured joysticks and mouses, but it then can be modified during game with tab key menu General Input/This Game Input. In all cases, current key settings are saved in user/main.cfg for the general inputs, and user/thatrom.cfg for configuration per game. If any input configuration is stuck, deleting one one these files may help.
     
 **Note:** The default configuration works well with both mouse and joystick for Player1 because Mame see the mouse as the Analog Controller which is different than joyticks or pads. Declaring more than one joystick to the same player will not work and one port will "steal" the controls of the other port in that case. Just redirect one hardware port to a player, and consider mouses can then be added. (This is true for the current version, it may evolve so many joyticks stands for the same player).


### Some Games need special controls	  
 Most arcade machines would need 8 directions joysticks per players, paired with 1 to 8 buttons according to games, but you must realize
  some MAME games need Analog controllers:
 * Wheel for car games uses "Analog X 1". In such case, acceleration and brakes pedals also ask other Analogs inputs.
 * Rotative pads for breakouts, (like arkanoid) uses  "Analog X"
 * Lightguns games (opwolf/thunderbold) use  "Analog X" and "Analog Y"
 * Some folkloric games have strange inputs:
   - forgotten world is a very special 2 player game where each players have a joystick paired with an analog rotative pad. You may use both joystick and mouse for one player, or use internal per game configuration (Tab) to use Analog Dec X Analog Inc X as button 2 and 3 (this is what the console ports was doing.)
	
  When Analog input is needed , MAME will offer the possibility to use both a real analog device (Analog X) or just 2 keys noted (Analog Dec X, Analog Inc X)  in the internal preference. For example in car games the wheel can be moved both by mouse and joystick and keyboard arrows. 

### Mapping multiple keys or Mouse or Pad Buttons to a single emulated input
  In a general way, the internal "inputs for this games" configuration with tab key during game allows using multiple keys, joystick or mouse, to simulate a single machine button.
  To change which "OR" list of input is used to manage a simulated input, select an entry and press enter, then type your key or joy button or any-what, then press enter again, choose another key, it will be added with a "OR", displaying things like : "R or H or Joypad Left". To erase all keys for an entry , press enter 3 times fast, the entry will be empty: then you can remake your list.

** The default configuration**

The input configuration can look complex, but in most cases you don't have to change anything for just one player:
 On MAME106 MiniMix, By default, player1 joystick directions are redirected both to keyboard arrows and CD32 pads or joystick plugged in joyport. The 3 first buttons are redirected both to CD32 buttons red blue yellow, to keyboard Right Alt/Shift, and to mouse buttons Left&Right.** Player1 Analog X and Analog Y are redirected to mouse in mouse port.**

 This way, without modifying any configuration, you can directly profit most games, using joyticks in joyport or mouse in mouse port.
You can use mouse for Arkanoid, and use the left mouse button to shot when you get laser mode, without configuring anything.
		
  One or two Amiga mouse or trackballs can be used for Analog X and Analog Y.  ( So a stock Amiga classic have potentially 4 analog inputs.) You can also play "Operation Thunderblot" with 2 players using 2 mouses , to mimic 2 lightguns.

###  The 6 Amiga classic Hardware ports and possible other extensions
  
  Mame106 MiniMix uses the lowlevel.library to get controller states. "Lowlevel" was introduced with AmigaOS3.1 and Amiga CD32 consoles, 
 with the aim of helping game developpers create modern games on Amiga with modern controllers. Thus, this allows reading the 7 buttons
 of 2 CD32 pads plugged in the DB9 mouse and joy port, known as lowlevel port 1 and 2, like it would be for a CD32.

**The elusive Lowlevel Port 3 and 4, and USB extension.**
   Whereas CD32 and all Amiga have only 2 DB9 controllers inputs, the lowlevel documentation and SDK defines 4 ports, which is some kind of a mystery. "Lowlevel Port 3 and 4" are not the "parallel ports joysticks 3 & 4".
 ( commodore may have prepared some CD32 joystick doubler, but it doesn't exist.)

That said, Poseidon USB stack for Amiga classic patches lowlevel to redirect standard USB pads as CD32 lowlevel pads. It is untested, but connecting 4 USB pads with Poseidon may use the 4 lowlevel ports. In a general way, Anything that patch Lowlevel to send port3 and port4 rawkeys will be be able to be used by MAME Minimix as CD32 pads with 7 buttons. 
   
**The official parallel Port 3 and 4 extension.**
 Commodore used to support a common format for an adapter that allows 2 additionnals Joystick in the parallel port.
You can use them with port noted "Pr Port3" and "Pr Port4".
Such devices are always produced and can be found at your favorite Amiga store. But it allows only one button joysticks in that case.
 Remember You can always use MAME's internal configuration to eventually redirect both port buttons for the same player.

###  More buttons on parallel port joystick extension

 As said, commodore officially supported joystick 3 & 4, and defined which joystick pin would correspond to which parallel port pin,
so all produced parallel port extensions you'll find support only 1 button per joystick. 

1 button is ok with such 4 players game sas "bomberman" and "gauntlet", but for "Simpsons", "tmnt1&2", and "cadillac", you absolutely need 2 buttons to jump and attack. So, as the second button is just one more wire in the adapter, since version r1.6 Minimix propose you to just weld 2 more wires to your adapter. For port 3 "Bt2" it was easy because there was one signal left at parallel port pin 12 (signal PE or POUT). This was validated.
 For port4 Bt2, only the ACK signal is left (pin 10), so there is an experimental code to try to have the value with an interupt, for the moment (r1.6) it doesn't work jor joy4/bt2.
 They have each to be soldered with pin 9 of each DB9 ports output , which is the pin for second button".
 ![Image of Parallel Port Pins to Solder](guideimg/parportBt2.gif)

###  Amiga proportional Joysticks and analog controllers

 Since version r1.6, Amiga analog controllers are supported, on joystick DB9 port 2 only (for the moment, port1 is also possible). You have to select "Proportional Joystick", or "C64/Atari Paddles" in the controller type list, for port2, in the MUI control panel. The difference between the 2 is just the X and Y axis are inverted. So you may try one or another for a given device. Also, some devices need to have their axis direction inverted, there are checkboxes for this in the control panel.


 * Important note: The Analog port initialisation fights with the system libraries to acquire and reconfigure the port. If you just plugged something else before, the initialisation could silently fail. The best rule is to switch off the Amiga, plug your analog controller, and switch on, to make sure nothing would acquire the ports. *

 Supported analog devices are:
- a few legit Flight simulator looking joysticks were produced, using potentiometers, around 1988. So rare a few photo exists.
- The Excellent Atari 8Bit version of the Beeshu "Zoomer" yoke in analog mode will work perfectly with 2 axis, has 2 buttons, and is not rare.
- C64 Paddles (the thing with 2 big separated rotating knobs) and Atari 8Bits Paddles (same thing), and actually any Atari 8Bit potentiometer based controller are supported and ultra common and easy to find.
- 1990 era PC Gaming flight simulator joystick, or other controller using "DB15 PC gameport" with analog pins can be supported with a simple adapter cable like described here (french page): http://obligement.free.fr/articles/utiliser_manette_pc_amiga.php . These contollers are also ultra common, cheap, and easy to find.

Here is the DB25 DB9 Analog adapter. Watch out, digital adapter is something else:


 ![Image of PC gameport to Amiga Analog adapter](guideimg/pcgameport2amigaanalog.gif)

 When game is launch, **such devices needs recalibration** . This is done easily by going far in all directions, for all axis, at the begining of the game. Some popup will tell you that.

Important note: in MAME you can use a digital joystick for an emulated analog input, but you can't use an analog joystick for an emulated digital input. If you launch a game that needs no analog input, your device will not be used. You check if game needs analog in tab key menu during game, then entry "Input (This Games)". For Any driving game with wheels, cabinet simulators and arkanoids: Analog input is needed, and will be automatically selected.

 ![Analog Absolute device used a wheel](guideimg/absoluteanalog.gif)

 Note: An anlog wheel looking device is perfect to mimic steering wheel in car games. Mouses and trackballs movements had to be "recentered" each time, so this is the first time we can use actual "Absolute analog" real steering wheel controller for a car game, and it's way better in that case.

 To finish, note "Amiga Analog controllers" have no pins in common with classic joysticks, ports are reconfigured with different circuitry when used. 

###  Using MIDI IN instruments and devices as game controllers


 Since version r1.7, it is possible to use any MIDI device, intended for music, as game controller.
On Amiga classic you usually use a serial port adapter to have MIDI IN/OUT ports. You will also need to install some version of camd.library.
Then any MIDI device with 5-pin DIN "MIDI OUT" can be plugged to the "MIDI IN" port of the Amiga. Keyboards, Button matrix pads, or anything that sends "NoteOn/NoteOff" signals, can be mapped as game controller button. If a device has slider controls or digital potentiometers, it will be mapped to MAME "Abstract Analog controls".


Then there's a big difference with CD32 pads or mouses: buttons and sliders will not be mapped as default controller for a given player,
the mapping has to be done explicitly during game the usual way: press P for pause, then TAB to reach ingame menu, then use the "Input For This Game" or "General Inputs", to map your keys as buttons, and sliders as analog inputs. press esc and P to return to game. These settings are saved in user dir.


A menu in control panel allow you to decide if something keys looking like a keyboard (chan0-1-2) will be used as buttons, or mapped as if the whole keyboard notes were a single analog input. I personnaly use this with a Theremin and a sonuus G2M guitar-to-MIDI converter, so the notes of the theremin gives the X axis.


## Controllers Panel Examples

### Best configuration for Street Fighters
 Street Fighters are games for 1 or 2 players with 6 buttons each.
2 CD32 pads are perfect for this and control panel should look like this:

![Image of controls for sf2](guideimg/inputsforsf2.gif)

### Best configuration for Operation Thunderbolt.
Operation Thunderbolt was a cooperative 2 players game with 2 lightguns with 2 buttons each.
2 Amiga mouse or trackballs are perfect for this, your second buttons will launch bomb.

 Control panel should look like this:

![Image of controls for opthunder](guideimg/inputsforopthnder.gif)

### Suggestion of controls for Bomberman
Bomberman arcade is a 4 players game which just need 4 joystick with one button each.
This is the perfect time to use your Parallel port joystick expander and plug 4 joysticks !
(note the neogeo version is just for 2 players)
Watch out, control panel must look like this:

![Image of controls for bomberman](guideimg/inputsforbbman.gif)

### Suggestion of controls for Forgotten Worlds
Excellent case this one: it's a 2 players game with very particular inputs, as each player have a joystick, but the button is also a rotative pad, that decide the direction of the shoot.
This time you can either use CD32pads and configure inc/dec buttons to mimic the rotation, or...
with a parallel port extension, use the joystick from the extension, and the 2 first ports as analog inputs to micmic the rotation.
in which case the control panel must look like this:

![Image of controls for fgworld](guideimg/inputsforfgworld.gif)

### How to play Silkworm alone with the Jeep ?

 Silkworm is an excellent ShootEmUp with 2 cooperative players, Player 1 being always an helicopter, and Player 2 being always a Jeep.
If you are a single player with a joystick in port 2, you just have to select "Player 2" instead of player 1 in the control panel for this port, then in game press "start 2" (key 2 on upper line) ...and you will control the Jeep in single player mode. Yes, that's how powerfull is the Control panel.

***
## Miscellaneous Configuration

* **Roms Dir** you can change the directory where roms are read here. If you change this, press Scan again.
* You can activate a **cheat file**, which is a text file with a list of hacks per games. If you select a 13Mb long file, be warned it will be completely read each times you load a game, to just search a few lines in it. This can double the loading time. You should create a short file adapted to your needs. Cheats are then activated in MAME internal menu, in the game (Tab key).
* **Skip disclaimer**: boot directly to game at end of load. Informations are still availables in Tab key Menu. You are totally meant to read disclaimers.
* ** Speed limit**: Allow to slow down or accelerate regarding to the speed of the original machine. Used for debug.
* **NeoGeo Bios**: Choose roms from neogeo.zip for neogeo games. Different versions of the NeoGeo Hardware had different ROMS.
 The third party unibios doesnt work. No idea why.

***
## Create adapted Screen Modes

Some arcade games have non-standard resolution, and none of your Screen Mode would really fit. Intuition will choose a larger resolution that will make your game appear little. You can either configure streight-to-border scaling, but that will slow down. The best solution is to create an adapted screen mode with the tool installed by your Retargetable graphics library.
Mame will then be able to choose those new modes after reboot.

 Games that usually have unadapted screens and modes OK for a 16x9 screen:

 Capcom CPS1 machines (street fighterII,strider,3wonders,shoulsnghost,...) is almost 16/9. it will need **mode "384x224 HiColor".**

 midTUnit (Mortal Kombat,NBA Jam) will need ** mode "456x256 HiColor"**.

 Gauntlet and lots of atari games  will need  **mode "426x240 HiColor"**.

(For a 5/4 screen or other screen ratio, consider a missing resolution should have same height as emulated screen, then compute the width with a rule of 3, and round it to the next 16 multiple. Hey, easy math ! ask your AI if you can't do that.)

About the retargetable library version:
We don't recommend that you install the last supported version, as numberous new bugs appeared on recent ones, with no corrections of the bugs we reported. Anyway, it doesn't matter much as you may be using either cafeineOS or amikit, your version is probably already the best possible, and workarounds has been found for most problems.

![Image of P96 screen mode tool](guideimg/p96prefs.png)

 * 1. Create a new resolution: In the “Resolutions” section, create a new entry by dragging the “New Item” icon to the “Resolutions” area.
 * 2. Configure the resolution: Fill in the resolution details, such as width, height,.
 * 3. Add color modes: For each resolution, you must add color modes also by dragging New button on the right list, then select color mode in cycle menu. Note 256 colors correspond to 8bit Mame screens, HiColor to 15 or 16Bit, TrueColor to 32 bits.You should create the 3 color Modes.
 * 4. Test the resolution: Once you’ve created and configured the new resolution, press the “Test” button to see the result on your HDMI output.
 * 5. You May have to unselect "doubleScan" if pixels are too narrow.

 Save your settings, reboot, and you should have excellent fast fullscreen display for most games.

***
## Using a rotated screen for Vertical Shooters
A lot of arcade games had vertical screens, which were actually rotated CRT screens, with the Beam going left to right instead of Up to Down. This was the case for Vertical Shooters. Mame MiniMix allows you to choose any rotation in the Display Panel. With a monitor that allows rotation (like iiYama Xub), you can play Vertical shooters with a vertical screen.
![Using an Amiga1200 with a vertical shooter and vertical screen](guideimg/vertical.gif)

***
## Finetuning audio with AHIPrefs
MAME106Minimix uses the default AHI Mode for audio output.

With tool Sys:prefs/AHI you can choose this default mixing mode, and configure it.

An audio mixer can use the Amiga native Paula sound chip, or another chip using a sound card if you own that.
If your AHI installation is well configured, you can achieve an excellent sound even with Paula, and you will also be able to launch several apps using AHI at the same times and listen all of them, which is impossible without AHI.

This is a very well known thing amongst Amiga users:

AHI provide a 14Bits mixer that theorically push ups the classic 8Bit rendering to 14Bit precision using hardware trick.
MAME106Minimix sends 16bit precision audio Data to AHI, so the 14Bit mixer may benefit from that. You should also at least ask for 22050 Khz of frequency, which gives actually good quality. Paula can't reach the modern CD-like 44Khz, its limit is 27Khz (or 33Khz if...).
You may also choose the number of Channels available. This is said that choosing more channels lower the volume down on some drivers and AHI implementations (untested).

![Image of AHIPrefs screen mode tool](guideimg/ahiprefs.gif)

## AGA and OCS Amiga native display

 From version 1.3 if you don't have any P96 or CGX video driver installed, MAME Minimix will be able to choose a 256,32 or 16 color screen mode. Now color remap is more precise, and original screen size will be adapted.
You can choose explicitly a PAL or NTSC video mode, now the color depth is selectable (8b,7b,6b,5b,4b,...).
 With PiStorm, video memory writing is all the more slow that the sound thread is also using the bus to write audio.

Finetune your AHI to use short audio buffers. You should install patch "BlazeWCP" (WCP for WriteChunkyPixels() ) from aminet.net, that will accelerate native rendering by 15 or 20% and accelerate all your OS. Do not install obsolete patch NewWPA8.
 You can also use Frameskip option. 


***
## Running 68060 version on Amiga OS4 PPC

The executable is compiled for 68060 with FPU with double float support, and the OS4 68k emulation stack called Petunia does not support it in JIT mode. Disabling JIT with tool SYS/Prefs/Compatibility has been reported to make it work ( This should be a bug report at Hyperion, remember anything can be corrected if correctly reported. ).
Also Minimix r1.4 has a nasty bitmap copy optimization that doesn't work on OS4, this code should be now automatically disabled since r1.5 if layers.library version is (>=50).  else disable optimisation in Misc Panel. A better idea would be to port Minimix on OS4, it just wouldn't benefit the 68k specific optimisations. Note there are many other MAME ports on Amiga OS4 available at os4depot.


***
## Installing free Demoscene Demo ROMs

Demoscene productions are third party homebrew ROMS you can install without any legal issues, they are usually not games but nice visual effects with music, and art. *MAME106Minimix* is the only version of MAME with (currently) 3 demos internally registered as known roms in its internal database:

 - arkcrsn5.zip is provided in directory roms with the official MAME106Minimix package, it could be done because it weight a few kilobytes. This "Cruisin 5 roms by Abyss (2024)" demo uses the 8Bit hardware emulation of original Taito "Arkanoid" machine from 1985. This demo was originaly made because the coder actually own such hardware, and created this by replacing the 5 roms.

 - Demo "Vaporous" by TTE was made in 2025, won a competition at Revision party, and is an extra neogeo romset. It is quite big, so unlike "cruisin'5" you have to download it at: https://files.scene.org/view/parties/2025/revision25/oldskool-demo/tte25-vaporous.zip . To install the demo:  unzip tte25-vaporous, rename file mame/mslug2.zip as vaporous.zip and copy it to roms: it uses same rom mapping as mslug2, but we do have a slot name as "vaporous" with correct rom hash and information in list, so you can have both vaporous and mslug2 in the same roms directory, that way.

 - We also officialy support Oxygene's neogeo3D demo from 2012 (sound not working at the moment, but still impressive). Download it at https://www.pouet.net/prod.php?which=59253 , rename puzzledp.zip as neogeo3d.zip (so you can enjoy both and have correct name display) and copy it to roms/ .

 And that's it, you have demos on your arcade emulator.

***

...