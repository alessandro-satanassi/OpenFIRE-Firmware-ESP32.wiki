# MAMEHOOKER Documentation

> **OpenFIRE ESP32:** these commands work exactly as in the original OpenFIRE. They reach the gun through its serial port: the gun's own USB port, or its dongle's port when it plays wirelessly. Only one program can use the port at a time, so close the WebApp first. Start the gun normally: in the offline WebApp mode (B held at startup) its USB serial port is not available.


*... from the original [OpenFIRE wiki](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware/wiki/MAMEHOOKER-Documentation) project repository:*

### Table of Contents:
 - [MAMEHOOKER Setup Guide](#mamehooker-setup-guide)
 - [How does MAMEHOOKER work?](#how-does-mamehooker-work)
 - [How do configuration files work?](#how-do-configuration-files-work)
 - [Opening, Writing to, and Closing COM Ports](#opening-writing-to-and-closing-com-ports)
 - [Light Gun Serial Commands](#light-gun-serial-commands)
 - [MAMEHOOKER's Pipe & State Modifiers](#mamehookers-pipe--state-modifiers)

## MAMEHOOKER Setup Guide

[MAMEHOOKER](http://dragonking.arcadecontrols.com/static.php?page=aboutmamehooker) uses .ini configuration files in `MAMEHOOKER/ini/MAME` to connect game events to force feedback effects. This guide explains how to set them up for OpenFIRE. Much of it also applies to other compatible lightgun systems; differences are noted where needed.

###### ([Direct DL link for MameHooker 5.1 in case of issues](http://dragonking.arcadecontrols.com/files/mamehooker5.1.rar))

### Setup:
* On Windows, MAMEHOOKER requires running with Administrative privileges - otherwise, you'll have an abstract error regarding a DLL file.
* On Linux, run MAMEHOOKER through Wine with `vbrun6` (Visual Basic 6 Runtime) installed using winetricks. The Windows game must run in the same Wine prefix. For native Linux emulators, see the QMamehook alternative below and the operating manual.

To use MAMEHOOKER, assign the gun's COM port to its player number: COM1 for Player 1, COM2 for Player 2, and so on. MAMEHOOKER supports COM1 through COM4, so each gun needs the corresponding port.

* **To set a COM port on Windows:**
  * With the gun connected, open Device Manager and expand *"Ports (COM & LPT)"*. Right-click the gun's port and select **Properties**.
![Win1](assets/docs/img/mamehooker/1543d0b2fe.png)
  * Navigate to the **Port Settings** tab on the window that pops up, and click on **Advanced...** 
![Win2](assets/docs/img/mamehooker/73de58f681.png)
  * Finally, click on the **COM Port Number** dropdown list, and set it to the player port you'd like your gun to be.
![Win3](assets/docs/img/mamehooker/22c9ddf96c.png)
  * When finished, click **OK** on the Advanced settings window, and **OK** on the driver properties window.

* **To set a COM port on Linux:**
  * In the registry of the Wine prefix used by MAMEHOOKER, set the port mappings shown below under `HKEY_LOCAL_MACHINE\Software\Wine\Ports`. `ttyACM#` is the board's serial device; `ttyS0` normally occupies COM1, so that mapping needs to be changed.
![WineReg](assets/docs/img/mamehooker/133f88b9ed.png)

If you use DemulShooter outputs, enable *Outputs* in `DemulShooter_GUI.exe`. Start MAMEHOOKER first and wait for its system tray icon, then start DemulShooter and finally the game.

If you only need force feedback for lightguns, consider @SeongGino's [QMamehook](https://github.com/SeongGino/QMamehook), a lightweight, modern, cross-platform background utility. The MAMEHOOKER setup steps above do not apply to QMH, but the rest of this guide does.
___
## How does MAMEHOOKER work?

Each game uses an .ini file named after its MAME ROM or the name supplied to DemulShooter's `-rom` parameter. For *Terminator 2 - Judgement Day* in MAME, the file is `term2.ini` in `MAMEHOOKER/ini/MAME`. For *Sega Golden Gun* running in JConfig with DemulShooter, it is `sgg.ini`, matching the command `demulshooter.exe -target=ringwide -rom=sgg`.

 * MAME provides outputs that MAMEHOOKER routes to your devices. Enable them in `mame.ini`:
```
#
# OSD OUTPUT OPTIONS
#
output                    windows
```
 * DemulShooter is needed to provide outputs for PC/Windows-based arcade games and other compatible things. Games in DemulShooter will usually provide a `PX_CtmRecoil` & `PX_Damaged` (PX = player number, i.e. P1 or P2); the former intended for solenoid, the latter intended for rumble.
 * Supermodel and native Flycast provide outputs, but only for lamp control, without other significant peripheral functions.

## How do configuration files work?

The example below lists common outputs in a MAMEHOOKER-compatible ini file. Each game supports a different set, so you may only need some of them:

```
[General]
MameStart=
MameStop=
StateChange=
OnRotate=
OnPause=
[Output]
P1_LmpStart=
P2_LmpStart=
P1_LmpPanel=
P2_LmpPanel=
P1_GunRecoil=
P2_GunRecoil=
P1_GunMotor=
P2_GunMotor=
P1_Ammo=
P2_Ammo=
P1_Clip=
P2_Clip=
P1_CtmRecoil=
P2_CtmRecoil=
P1_Life=
P2_Life=
P1_Damaged=
P2_Damaged=
```

## `[General]`
We only care about two pieces here:
### `MameStart`
The commands sent when the program is initially hooked and the game is started, and where we establish com ports used, open them, and send the codes to signal that the gun is in serial handoff mode - in that order.

### `MameStop`
These commands run when the program closes. They end serial communication with the gun, then close the COM port, in that order.

The others in this section don't matter, for Lightguns at least.

## `[Output]`
This section associates commands with the game's output channels.
### `PX_LmpStart/LmpPanel`, `LmpBillboard`
These correlate to the lamps/LEDs of the respective Start Buttons or the Panel of the original arcade cabinet corresponding to the player side, and the marquee lighting. For guns, you'll probably like to set the *LmpStart* for the LEDs.

### `PX_GunRecoil`
Correlates to the respective player's gun's **recoil feedback,** (usually) in the form of a solenoid, *provided natively by the game.* Note that for some games with DemulShooter-provided feedback, this output channel might not have the effect you'll anticipate (*Operation G.H.O.S.T.* being an example where this doesn't work well).

### `PX_GunMotor`
Correlates to the respective player's gun's **rumble motor,** *provided natively by the game.* This can either be the primary form of force feedback in some games (like *Kidou Senshi Gundam: Spirits of Zeon*), or used more conventionally as a subtle feedback during certain game events (as is the case in the *Haunted Museum* games).

### `PX_CtmRecoil`
Correlates to the respective player's gun's ***custom solenoid feedback***, *provided by DemulShooter.* This is the feedback channel for solenoids you'll want to be using if you're playing a native Windows game/arcade dump.

### `PX_Damaged`
Correlates to the respective player's gun's **vibration feedback when they're damaged,** *provided by DemulShooter.* If your game uses `GunMotor` already, you'll probably want to pick either one or the other, or else you won't be able to tell the difference!

### `PX_Ammo/Life`
These outputs, *provided by DemulShooter*, report the player's **ammo and life values**. Ammo is the remaining ammunition; Life is either a life count (0-9+) or a percentage (0-100), depending on the game. They are mainly used to show these values on an OLED display, if fitted.

## Opening, Writing to, and Closing COM Ports

Commands are sent through the gun's serial port.

To send one-off commands *without* a dedicated utility, use `echo x > y`: `x` is the command and `y` is the device path. On Windows, use `COM#`, where `#` is the gun's port number in Device Manager. On Linux, the path is normally `/dev/ttyACM#`, where `#` is assigned by the kernel in the order devices are connected.

In MAMEHOOKER, each command specifies a COM port and an operation: **OPEN** (`cmo #`), **WRITE** (`cmw #`) or **CLOSE** (`cmc #`). The # symbol is the port number. Separate commands with `,` (a comma) to run them in sequence.

COM port **OPEN** commands start with `cmo`, followed by the port number, then followed by a string that initializes the com port environment. For simplicity sake,
```
cmo 1 baud=9600_parity=N_data=8_stop=1, cmo 2 baud=9600_parity=N_data=8_stop=1,
```
...is what you'll be using in `MameStart` to open COM1 and COM2. But this won't do anything on its own - we need to actually be able to send commands.

COM port **WRITE** commands start with `cmw`, followed by the port number, then followed by the "message" you'll be sending for the gun to process. The gun needs to be signaled that the PC wants to let it hand control over, so after the `cmo` COM open commands, we write:
```
cmw 1 S, cmw 2 S,
```
...this sends a basic start command to the gun, which signals it to enter serial handoff mode. We do the same, only with a different command, for the `MameStop` line for when we're *ending* communication...

To **CLOSE** a COM port, use `cmc` followed by the port number. For `MameStop`, send the end command before closing the port:
```
cmw 1 E, cmw 2 E, cmc 1, cmc 2
```
This sends the serial END command, returns control of force feedback to the gun and then closes the port.

## Light Gun Serial Commands

OpenFIRE uses the command syntax shared by other lightgun systems and adds a few commands of its own. The list below includes the common commands and notes specific to OpenFIRE.

### `S` - Start Commands
Starts serial mode (`serialMode`) and lets the program control force feedback. The board's built-in LED and/or external LED, if fitted, turns a mid-intensity gray to indicate the change. The START command defines these modes:
 * `S0` - Start with solenoid enabled
 * `S1` - Start with rumble enabled
 * `S2` - Start with the RED LED enabled
 * `S3` - Start with the GREEN LED enabled
 * `S4` - Start with the BLUE LED enabled
 * `S6` - Start with everything enabled

OpenFIRE only checks for `S`; the following mode number is ignored. The configuration determines which feedback devices are used.

### `E` - End Command
Ends serial mode and returns control of force feedback to the gun. Any effect in progress stops, and the LED turns off. There is one END command:
 * `E` - Ends serial communication

### `M` - Mode Commands
These set different parameters on the gun to tell it how it should behave in the game. The different "modes" are:
 * `M0` - Device Output Mode
   * `x0` - Mouse & Keyboard (on OpenFIRE ESP32 an analog stick used as a gamepad stick also goes back to the left stick, as at startup)
   * `x1` - Gamepad, w/ Camera mapped to Right Stick
     * `L` - Maps Camera to Left Stick instead (**OpenFIRE exclusive**)
   * `x2` - 'Hybrid'
 * `M1` - Offscreen Firing Mode
   * `x0` - Disabled (*not used in OpenFIRE*)
   * `x1` - Fire in bottom-left corner (*not used in OpenFIRE*)
   * `x2` - Offscreen Button Mode enabled (i.e. offscreen trigger pulls generates a Right Click instead of a Left Click)
   * `x3` - Normal shot (*always on when Offscreen Button Mode isn't set in OpenFIRE*)
 * `M2` - Pedal Mapping
   * `x0` - Separate Button (as mapped)
   * `x1` - As Right Mouse
   * `x2` - As Middle Mouse (**OpenFIRE exclusive**)
 * `M3` - Aspect Ratio correction
   * `x0` - Fullscreen
   * `x1` - 4:3 Correction
 * `M4` - Temp Sensor Control (*not used in OpenFIRE*)
   * `x0` - Disabled
   * `x1` - Enabled
 * `M5` - Auto Reload (*not used in OpenFIRE*)
   * `x0` - Disabled
   * `x1` - Enabled
 * `M6` - Rumble Only Mode
   * `x0` - Disabled (Solenoid allowed)
   * `x1` - Enabled (Solenoid disabled, Rumble enabled)
 * `M8` - Autofire Mode
   * `x0` - Disabled (*sustained fire is kept enabled in OpenFIRE*) 
   * `x1` - Auto fire on (*enables Burst Fire in OpenFIRE*)
   * `x2` - Auto fire always on rapid fire
 * `MD` - Display Mode (**OpenFIRE exclusive**)
   * `x1` - Life Only
   * `x2` - Ammo Only
   * `x3` - Life & Ammo Splitscreen
     * `B` - Life Bar (Life Glyphs otherwise)

OpenFIRE detects all of these commands except for Auto Reload and any Offscreen mode other than `M1x2` (Offscreen Button Mode). The `B` in `MDx#` is for determining whether the Life element is a Life Bar (a filled display element from 0-100%) or Life Glyphs (icons that display, from 0-10)

The settings changed with `M6`, `M8` and `XI` during a game last until the `E` command: then the ones you chose on the gun come back.

### `R` - Pulse Override Commands
These commands set custom timings for force feedback pulses during the current serial session. Pulse mode is described in the next section:
 * `R0` - Solenoid
 * `R1` - Rumble Motor
 * `R2` - RGB Red LED
 * `R3` - RGB Green LED
 * `R4` - RGB Blue LED
   * (For ANY of the above devices:) 
   * `x0x#` - Pulse "ON" length, where # is the amount of time (in ms) the FFB device is engaged ON (draws power) in a pulse event.
   * `x1x#` - Pulse "OFF" length, where # is the amount of time (in ms) the FFB device is engaged OFF (doesn't draw power) between pulses.
   * `x2x#` - "Analog" output, which seems to go unused as far as anyone can tell.

### `F` - Force Feedback Commands
These are the commands that will directly activate/deactivate the gun's peripherals. They are as follows:
 * `F0` - Solenoid
   * `x0` - Off
   * `x1` - On
   * `x2x#` - Pulse (gun handles on/off), where # is the number of pulses to queue (from 0-255). NOTE: a count of 0 is the same as requesting a count of 1, so long as no pulses are currently queued.
 * `F1` - Rumble
   * `x0` - Off
   * `x1` - On
   * `x2x#` - Pulse (gun handles on/off), where # is the number of pulses to queue (from 0-255). NOTE: a count of 0 is the same as requesting a count of 1, so long as no pulses are currently queued.
 * `F2` - RGB Red Channel
 * `F3` - RGB Green Channel
 * `F4` - RGB Blue Channel
   * (For ALL RGB commands:)
   * `x0` - Off
   * `x1x#` - On, where # determines the strength of the color (from 0=off to 255=max)
   * `x2x#` - Pulse (gun handles on/off), where # is the number of pulses to queue (from 0-255). NOTE: a count of 0 is the same as requesting a count of 1, so long as no pulses are currently queued.
 * `FD` - Display Event (**OpenFIRE exclusive**)
   * `Ax#` - New Ammo Count
   * `Lx#` - New Life Count

The peripheral on/off signals are straightforward (keeping in mind that Solenoids will forcefully shut off after a set time of being enabled), but the pulses bit is the amount that the gun itself is supposed to "pulse" the specific peripheral for on its own - or an automated ramping/descending action of each bit, where appropriate. OpenFIRE supports all of these commands, with LED events being reflected in 4-pin LEDs, onboard NeoPixels, and external NeoPixels *that aren't marked as static*.

You can combine commands. For example, to activate the solenoid and motor together:
```
cmw # F0x1xF1x1
```

The examples above set fixed states. To vary the effects according to the state reported by the game, use the modifiers below.

## MAMEHOOKER's Pipe & State Modifiers

For example, `P1_CtmRecoil` should turn the solenoid on during a shot and off afterwards. Both states can be handled on the same configuration line.

The `%s%` modifier represents the channel state: MAMEHOOKER replaces `%s%` with the on/off value received from the game. For the solenoid:
```
cmw 1 F0x%s%
```
This will essentially act as *both* `F0x0` (solenoid disable) *and* `F0x1` (solenoid enable), determined by the state it should be in as determined by the game.

To pulse an LED, the game does not need to send state `2`. You can associate a different command with each received state instead of using its value directly.

The vertical bar `|` (pipe) separates the commands for the channel's different states. To pulse the green LED when the Start button lamp turns on:
```
cmw 1 F3x0|cmw 1 F3x2x1
```
The left side in this case corresponds to "off", the right side to "on". So when the Start button lamp would turn on, it sends a pulse signal to the green RGB emitter channel - otherwise, sends a green RGB off command. Or, if you want the LED to be used to correspond to the player's health, like for DemulShooter's `P1_Health` output channel, you would do:
```
cmw 1 F2x1x255|cmw 1 F2x1x150|cmw 1 F2x1x50|cmw 1 F3x1x100|cmw 1 F3x1x255
```
This means, from left to right, set the Red LED all the way on, semi-on, dimly lit, then the Green LED goes semi-on, then all the way on to correspond to the player having 1 to 5 hitpoints left in that order.

How do you find out what feedback channels are available? DemulShooter will expose all of these when it initially hooks into a compatible game, and MAMEHOOKER/QMamehook will autofill these lines in the configuration file for that game. Failing this, for MAME, feedback channels will be exposed as the game is played, and any new channels found will be recorded into the configuration file.
