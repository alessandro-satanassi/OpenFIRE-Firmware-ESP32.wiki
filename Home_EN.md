# OpenFIRE Firmware for ESP32

<p align="center">
  <b>WATCH THE VIDEO SHOWCASE & GAMEPLAY:</b><br><br>
  <a href="https://youtu.be/dccmurhZ-y4"><img src="https://img.youtube.com/vi/dccmurhZ-y4/maxresdefault.jpg" alt="OpenFIRE ESP32 Video Showcase 1" width="260"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://youtu.be/D_I9fdZGsl4"><img src="https://img.youtube.com/vi/D_I9fdZGsl4/maxresdefault.jpg" alt="OpenFIRE ESP32 Video Showcase 2" width="260"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://youtu.be/Lfmg6ow8PW4"><img src="https://img.youtube.com/vi/Lfmg6ow8PW4/maxresdefault.jpg" alt="OpenFIRE ESP32 Video Showcase 3" width="260"></a>
  <br><br>
  <a href="https://youtu.be/knk8naJV2zQ"><img src="https://img.youtube.com/vi/knk8naJV2zQ/maxresdefault.jpg" alt="OpenFIRE ESP32 Video Showcase 4" width="260"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://youtu.be/WzNxs4hhthE"><img src="https://img.youtube.com/vi/WzNxs4hhthE/maxresdefault.jpg" alt="OpenFIRE ESP32 Video Showcase 5" width="260"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://youtu.be/iUZgzfO9I_s"><img src="https://img.youtube.com/vi/iUZgzfO9I_s/maxresdefault.jpg" alt="OpenFIRE ESP32 Video Showcase 6" width="260"></a>
  <br><br>
  <a href="https://youtu.be/bdQbaTVNmfU"><img src="https://img.youtube.com/vi/bdQbaTVNmfU/maxresdefault.jpg" alt="OpenFIRE ESP32 Video Showcase 7" width="260"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://youtu.be/eRIPmMzM6B4"><img src="https://img.youtube.com/vi/eRIPmMzM6B4/maxresdefault.jpg" alt="OpenFIRE ESP32 Video Showcase 8" width="260"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://youtu.be/YSaIMwNO9v8"><img src="https://img.youtube.com/vi/YSaIMwNO9v8/maxresdefault.jpg" alt="OpenFIRE ESP32 Video Showcase 9" width="260"></a>
</p>

## At a Glance

OpenFIRE ESP32 turns an ESP32-S3 board into a complete lightgun for modern TVs and monitors, to play with a cable or without.

- **Accurate aiming:** four IR emitters around the screen and a camera in the gun, with tracking refined for the Square layout, even close to the screen and near its edges.
- **Wireless play:** a small USB dongle receives the data from the gun. The computer sees standard mouse, keyboard and gamepad devices, updated 209 times per second exactly as with the USB cable, with no drivers to install. Up to four guns can play together, each with its own dongle.
- **Nothing to install:** the firmware is installed from the browser with the [Web Flasher](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=en), and the gun is configured and tested with the [WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en), online or, without Internet and even from a phone, through the WebApp stored in the gun.
- **Guided calibration:** the WebApp shows at every target whether the camera sees the four emitters well, and refuses the shot when one is missing, so every calibration starts from a good view. When you cannot step back far enough, the tolerant calibration accepts fewer emitters at the edges and corners.
- **One firmware, three cameras:** Wii Cam / DFRobot SEN0158, PixArt PAJ7025R2 and the wide-angle PixArt PAJ7025R3.
- **Complete feedback:** solenoid, rumble motor, NeoPixel LEDs and an OLED display for menus, life and ammo, with game-driven force feedback through MAMEHOOKER and similar programs.
- **Optional wireless pedal** for cover shooters such as the *Time Crisis* series.
- **Optional video scope:** a small round display on the gun shows a magnified view of the game around where you aim, like a real rifle scope. The video comes from the PC without cables, through a **Scope Dongle** and the free **[OpenFIRE Scope Daemon](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon)** program. Up to four scopes, one per player.
- **Compatible with the original OpenFIRE firmware** in everyday use: same features, same outputs to games and same serial commands. It works with emulators such as MAME and RetroArch, with TeknoParrot and with MiSTer FPGA, and it is free and open source like the original project.

To build and set up your first gun, follow [Getting Started](#getting-started).

## Introduction - what is OpenFIRE-firmware *(The Open Four Infra-Red Emitter Light Gun System)*

<details>
<summary>About the original OpenFIRE project</summary>

*... from the [OpenFIRE](https://openfirelightgun.org/) project homepage:*
>OpenFIRE Lightgun is a feature-rich open-source firmware to allow lightgun enthusiasts to build their own lightgun that will work on modern flat screen displays. OpenFIRE uses small infrared LEDs mounted to the perimeter of your display arranged in a rectangle pattern with two on top and two on bottom (dual sensor bar) or a diamond pattern (one at the middle of each side). An infrared detecting camera mounted inside the lightgun is used to track the position of the infrared LEDs to aim your lightgun.
>The OpenFIRE firmware is software that is programmed onto a microcontroller circuit board inside your lightgun. When the trigger is pulled or a button pressed, the firmware sends the appropriate command to your emulator via USB or Bluetooth. The firmware also controls feedbacks such as a solenoid, rumble motor or RGB LEDs to enhance your gaming experience.
>The [OpenFIRE App/GUI](https://github.com/TeamOpenFIRE/OpenFIRE-App) is software that runs on your Windows or Linux computer and is used to configure and test your OpenFIRE lightgun.

</details>

## What is the OpenFIRE-firmware port for ESP32

This repository is a port of the [OpenFIRE firmware](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware) by TeamOpenFIRE to the **ESP32-S3** microcontroller. It keeps the original project's features, with these main differences:

- **Wireless play through a dongle:** instead of Bluetooth, the gun talks to a small dongle plugged into the computer over **ESP-NOW**, the ESP32's own radio protocol. The gun keeps the same responsiveness and behaviour as when it is connected by cable.
- **Refined tracking for the Square and Diamond layouts:** less jitter, better handling of a tilted gun and more tolerance when an emitter briefly disappears from view, for a steadier pointer, accurate up to the screen edges and over a wider range of distances.
- **Configuration in the browser:** the gun is configured with the **[WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en)** instead of the original App.
- **Video scope:** an optional round display mounted on the gun as a sight, which shows the game magnified around the aim point ([scope guide](Scope_EN)). A ready-to-print enclosure is available: [OpenFIRE-Scope-3D](https://github.com/alessandro-satanassi/OpenFIRE-Scope-3D#-english).

<a id="getting-started"></a>

## Getting Started

New to OpenFIRE? Here is what you need and the steps to follow; each step links to the detailed instructions.

**What you need:** a lightgun built around an ESP32-S3 board, with an IR camera, four IR emitters and buttons. To play without cables you also need a [dongle](Dongle_EN) plugged into the computer and a battery in the gun; the [wireless pedal](Pedal_EN) and the [video scope](Scope_EN) are optional.

**How much work is it?** You can follow the complete [PICON-AS project](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/) (currently in Italian), with a 3D-printable shell, wiring diagrams and a rechargeable battery, or build your own gun around an ESP32-S3 development board: basic soldering and wiring skills are enough. For the dongle, a ready-made USB stick such as the LILYGO T-Dongle-S3 only needs the firmware, with no soldering ([dongle guide](Dongle_EN)).

**Two web tools, two jobs:** the Web Flasher installs or updates the firmware on each device, while the WebApp configures and tests the lightgun. Use the Web Flasher first, then the WebApp; both are also linked from the [project hub](https://alessandro-satanassi.github.io/OpenFIRE-ESP32/?lang=en).

1. **Build the lightgun:** an ESP32-S3 board, an IR camera, a trigger and, ideally, the A and B buttons ([hardware requirements](Lightgun_EN)). Components and purchase links are on the [PICON-AS site](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/). Note the exact [board variant](Lightgun_EN#board-variant), for example N16R8.
2. **Install the firmware** with the [Web Flasher](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=en) in Chrome, Edge or Opera: choose the device, the board and its variant. For a new board, or to start again from the default settings, choose **Clean Install**: it erases all settings and calibrations.
3. **Open the [WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en)** and connect the lightgun with a USB data cable ([how to connect](Lightgun_Book_EN#configuration-with-the-webapp)).
4. **Set pins and camera:** assign the buttons and the camera pins in **Board Layout**, select your camera in **Gun Settings → CAMERA Model** (after a clean installation it is DFRobot/Wii) and, if fitted, enable the OLED display; then save ([details](Lightgun_Book_EN#camera-display-and-startup-settings)).
5. **Mount the four IR emitters** around the screen ([IR emitter setup](Lightgun_Book_EN#ir-emitter-setup)).
6. **Calibrate** each profile you use, then save ([how to calibrate](Lightgun_Book_EN#how-to-calibrate)).
7. **Test** the buttons in **Gun Tests**, the camera with **Open IR Camera Tester...** and the aim with **Open Aim Test...** ([test mode](Lightgun_Book_EN#test-mode)).
8. **Play** with the USB cable, or wirelessly: plug in the [dongle](Dongle_EN) and wait about 20 seconds, switch on the [wireless pedal](Pedal_EN) if you use one, then switch on the gun. [Your First Game](Lightgun_Book_EN#your-first-game) explains how to leave configuration and set up the game's inputs. For two to four players, see [several guns](Lightgun_Book_EN#multiple-guns-and-multiplayer).
9. **Add the video scope (optional):** build the [Scope](Scope_EN) and connect it to the gun, plug a [Scope Dongle](Scope_Dongle_EN) into the computer, then download and run the **OpenFIRE Scope Daemon** from **[https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon/releases/latest](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon/releases/latest)**. Switch on the gun: the scope pairs by itself and shows the game around your aim. On Windows, to see a game that does not send its video to the daemon, tick **Screen capture on** in the menu of the daemon's icon, or let the capture start by itself in **Settings > Screen capture**; until then the scope shows `NO SIGNAL`. On Linux and macOS the scope shows only games that send their video to the daemon. What to do the first time and every time you play, step by step: [Quick Start of the scope](Scope_EN#quick-start).

For a first test after calibration, try [OpenFIRE ShootingGallery](https://alessandro-satanassi.itch.io/openfire-shootinggallery), a mini-game created for testing your lightgun, playable online or available to download for Windows, Linux and macOS.

If something does not work, see [Common Problems](Lightgun_Book_EN#common-problems). The [operational manual](Lightgun_Book_EN) explains buttons, pause mode and profiles.

## Try the Video Scope

| [<img src="assets/docs/img/sniper_protocol_en.jpg" width="420" alt="OpenFIRE – Sniper Protocol, title screen">](https://github.com/alessandro-satanassi/OpenFIRE-SniperProtocol#english) | [<img src="assets/docs/img/scope_3d.jpg" width="420" alt="Photo of the 3D-printed OpenFIRE scope">](https://github.com/alessandro-satanassi/OpenFIRE-Scope-3D#-english) |
| :---: | :---: |
| **Play: OpenFIRE – Sniper Protocol** | **Build: OpenFIRE-Scope-3D** |
| A free arcade shooter made to enjoy the video scope to the full. Find the right window on the screen, then look through the scope to tell the attacker from the hostage. | The body of the scope, ready to print in 3D. It goes together without glue and clamps onto a Picatinny rail. A step-by-step guide takes you from the printer to the finished scope. |
| **[Download the game](https://github.com/alessandro-satanassi/OpenFIRE-SniperProtocol/releases/latest)** · [Discover the game](https://github.com/alessandro-satanassi/OpenFIRE-SniperProtocol#english) | **[Print and build the scope](https://github.com/alessandro-satanassi/OpenFIRE-Scope-3D#-english)** · [Wiring and firmware](Scope_EN) |

**No scope yet? You can play right now.** The game also works with the gun alone, or with just a mouse: the scope then appears on the monitor. It is for Windows, Linux and macOS. With an OpenFIRE gun, recoil, rumble, LEDs and the ammo display follow the game without installing MAMEHOOKER. To play with the scope on the gun, see the [three steps](Scope_EN#try-it-with-sniper-protocol).

## Main Features and Capabilities
The firmware turns the microcontroller into a complete lightgun controller, with the features of the original project:

* **Advanced IR tracking:** four infrared points with real-time perspective correction, so aiming stays accurate even when you do not stand exactly in front of the screen. Double lightbar (Square, recommended) and Diamond layouts are supported.
* **Complete peripheral support:** recoil and vibration (solenoid and rumble motor), solenoid temperature monitoring with a TMP36 sensor, and NeoPixel WS2812B or RGB lighting.
* **Flexible inputs and mapping:** keyboard, 5-button absolute-positioning mouse and dual-stick gamepad with D-pad, all at the same time, with every button freely remappable.
* **WebApp and internal memory:** configure and test the lightgun with the online or built-in **[OpenFIRE ESP32 WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en)**. Calibration profiles and settings are stored in the gun; save before disconnecting or switching it off.
* **OLED display:** an SSD1306 I2C display for the pause menu, the calibration guide, the connection status and the life and ammo counters.
* **Broad compatibility:** works with PC force feedback programs (such as MAMEHOOKER, The Hook Of The Reaper and QMamehook) and with MiSTer FPGA.

On top of these, the ESP32 port offers:

<p align="center">
  <img src="assets/lightgun/docs/img/webapp_board_layout.png" alt="OpenFIRE ESP32 WebApp, Board Layout tab" width="80%">
</p>

* **Configuration in the browser:** the **[OpenFIRE ESP32 WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en)** maps pins and buttons, chooses the camera, calibrates the profiles and tests the lightgun, with nothing to install. Use it online through the USB cable or the paired dongle, or hold **B while switching on for about 2 seconds** to start the WebApp stored in the gun, reachable over Wi-Fi or USB networking, phones included.
* **Firmware update without opening the gun:** hold **Trigger + A while switching on for about 2 seconds**, then connect the gun's USB OTG port to the computer and use the Web Flasher. Normal updates keep settings and calibrations; a clean installation erases them. Use lightgun, dongle, pedal, scope and scope dongle firmware from the same release.
* **Three camera models in one firmware:** DFRobot SEN0158 / Wii Cam, PixArt PAJ7025R2 and the wide-angle PAJ7025R3, chosen in the WebApp. The firmware corrects the distortion of the wide-angle lens, and **Gun Settings → CAMERA Model → Refine lens...** measures the lens of your own camera by sweeping the gun over the screen (do it before calibrating).
* **Calibration with the four corners:** ten targets, including the corners of the screen, so the aim stays on target across the whole screen. In the WebApp the crosshair is green when the camera sees all four emitters well, orange when one is weak and red when one is missing, and a shot is refused while an emitter is not seen or the gun is rotated too much. From the gun, the cursor traces a small circle on each target and the OLED display shows where the target is.
* **Tolerant calibration:** when you cannot step back far enough, the **Tolerant calibration** option accepts fewer emitters at the edges and corners ([how it works](Lightgun_Book_EN#tolerant-calibration)). The standard calibration stays the default and the most precise.
* **Emitter placement:** besides the recommended vertical rectangle, the Square layout also works with the LEDs at the screen corners. The alignment assistant places the LEDs for the best precision at your playing distance, and the IR camera test shows the size and brightness of each light spot.
* **Parallax correction:** for guns with the camera below the sight, the aim stays on target when you play closer to or farther from the screen than where you calibrated.
* **Tests:** **Open Aim Test...** checks aim, buttons and recoil together on a fullscreen grid, and **Measure Polling Rate** shows how often the gun sends its aim to the computer, by cable or through the dongle (about 209 times per second).
* **Wireless power saving:** on battery the gun goes into standby after 15 minutes without use (or 5, 30, 60 minutes, or never), and the scope goes to sleep with it; pull the trigger to resume, still paired. The pedal switches off its radio after 15 minutes without presses and wakes up with a press.
* **Wireless transmit power:** from 2 to 20 dBm, in **Gun Settings → Input / Output** (shown with **View > Show Unsafe Settings**).
* **Output mode from the pause menu:** switch between absolute mouse and gamepad (aim on the right or the left stick) while you play, from the Simple Pause Menu or with Select + Up / Select + Down in Hotkey pause mode.
* **Normally closed (NC) inputs:** buttons, pedals and switches with a normally closed contact, such as the Blamcon Vyper loader, work by ticking **NC** next to their pin in **Board Layout**.
* **Video scope:** a round display on the gun shows the game magnified around the aim, up to 60 frames per second, with the image kept upright when you tilt the gun ([scope guide](Scope_EN)).

[Open the ecosystem hub](https://alessandro-satanassi.github.io/OpenFIRE-ESP32/?lang=en) for configuration, firmware installation and downloads.

## Project Philosophy and Porting

<details>
<summary>Background and development of the ESP32 port</summary>

This port brings a complete open-source lightgun to a board that can also work without cables. It is built with PlatformIO and, apart from the wireless part, stays very close to the original TeamOpenFIRE code:

* **Transparent wireless:** the gun and its dongle talk directly over ESP-NOW, and the computer sees a standard USB device, with no perceptible latency and no extra drivers or software.
* **Refined tracking:** the Square and Diamond layout calculations were reworked for a very steady pointer even close to the screen and with the gun tilted on its axis. When these improvements have proven themselves, I intend to offer them to the original project through a Pull Request, so the whole OpenFIRE community can benefit.
* **Faithful to the original:** apart from the ESP32 adaptations and the radio link, the control logic follows the official version, so improvements and fixes from TeamOpenFIRE can keep flowing into this port.

Special thanks to TeamOpenFIRE for their excellent work on the original firmware: the core architecture is theirs, and so is our gratitude for making such an advanced system available to everyone.

</details>

## Supported Microcontrollers
The project is built and tested for the **ESP32-S3**, which supports every feature, including the ESP-NOW wireless link and the USB OTG port that presents the gun to the computer *(for example ESP32-S3-WROOM1-DevKitC-1, Waveshare ESP32-S3-PICO, Waveshare ESP32-S3-ZERO, LILYGO T-Dongle-S3, ESP32-S3 Pocket Dongle S3)*. The video scope and its Scope Dongle use the **ESP32-C5**, for its 5 GHz Wi-Fi 6 radio *(Waveshare ESP32-C5-ZERO, LILYGO T-Dongle-C5)*.

For the easiest build, these boards are recommended:

| Device | Recommended Boards | Usage |
| :--- | :---: | :--- |
| **Lightgun** | <img src="assets/docs/board_scheme/ESP32S3-Devkit-C.svg" width="44%"> <img src="assets/docs/board_scheme/esp32-s3-pico.svg" width="40%"> | **ESP32-S3-DevKitC-1 / Waveshare S3-PICO**<br>Ideal inside the gun shell, with plenty of pins for all the buttons, the camera and the feedback devices. |
| **Dongle** | <img src="assets/docs/board_scheme/LILYGO-T-Dongle-S3-ESP32-S3.svg" width="45%"> <img src="assets/docs/board_scheme/esp32-s3-pocket-dongle-s3.svg" width="45%"> | **LILYGO T-Dongle-S3 / Pocket Dongle S3**<br>Ready-made sticks with a built-in USB connector: plug them straight into the computer, no cables or soldering. |
| **Pedal** | <img src="assets/docs/board_scheme/esp32-s3-zero.svg" width="45%"> | **Waveshare ESP32-S3-ZERO**<br>Tiny, so it fits inside a pedal, where space is tight and only a few pins are needed. |
| **Scope** | <img src="assets/docs/board_scheme/esp32-c5-zero.svg" width="45%"> | **Waveshare ESP32-C5-ZERO**<br>Tiny, so it fits on the gun behind the round display of the scope. |
| **Scope Dongle** | <img src="assets/docs/board_scheme/LILYGO-T-Dongle-C5.svg" width="45%"> <img src="assets/docs/board_scheme/esp32-c5-zero.svg" width="40%"> | **LILYGO T-Dongle-C5 / Waveshare ESP32-C5-ZERO**<br>The LILYGO stick plugs straight into the computer with its own display; the Waveshare board connects with a USB-C cable. |

**Any standard ESP32-S3 board, any role:** apart from the USB sticks (LILYGO T-Dongle-S3, Pocket Dongle S3), which are made to be plugged into the computer as receivers, an ESP32-S3 DevKitC-1, S3-PICO or S3-ZERO can be used for the lightgun, the pedal or even a home-made dongle with a USB cable. The Scope and the Scope Dongle need an ESP32-C5 board instead (Waveshare ESP32-C5-ZERO, or the LILYGO T-Dongle-C5 for the Scope Dongle). Each module's guide shows the wiring.

> *RP2040 boards: the code still builds for the original RP2040 boards, but only for wired USB play. Development and all the wireless features are focused on the ESP32-S3.*

## System Architecture
The project has five parts, each with its own guide:

<p align="center">
  <img src="assets/docs/img/architecture_en.png" alt="System architecture: the wireless pedal (optional) connects to the lightgun via ESP-NOW, the lightgun connects via ESP-NOW to the dongle, which is plugged into the PC by USB; for wired play the lightgun is connected to the PC directly by USB cable; the video scope (optional) is wired to the lightgun and receives the video over 5 GHz Wi-Fi from the Scope Dongle, plugged into the PC by USB, where the Scope Daemon runs" width="100%">
</p>

For wireless play the pedal talks to the lightgun, and the lightgun to the dongle plugged into the PC. For wired play the lightgun is connected to the PC directly by USB cable. The video scope works the same way with both: it has its own Scope Dongle and its own radio link.

1. ***Lightgun Firmware***
   The heart of the system: camera, buttons and feedback devices (solenoid, rumble, LEDs), wired or wireless.
   Guide: **[Lightgun](Lightgun_EN)**

2. ***Receiver Dongle***
   The invisible bridge between the lightgun and the PC: it receives the gun's data over ESP-NOW and presents it to the computer as standard USB devices.
   Guide: **[Dongle](Dongle_EN)**

3. ***Wireless Pedal***
   Optional, but essential for cover shooters such as Time Crisis. It talks directly to the gun with very low latency, with no cable across the floor.
   Guide: **[Pedal](Pedal_EN)**

4. ***Video Scope***
   Optional: a round display on the gun that shows the game magnified around the aim, connected to the gun with four wires (power and data).
   Guide: **[Scope](Scope_EN)**

5. ***Scope Dongle and OpenFIRE Scope Daemon***
   The Scope Dongle, plugged into the computer, sends the video to the scope over 5 GHz Wi-Fi. The video comes from the **[OpenFIRE Scope Daemon](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon)**, a free program that runs on the PC (Windows, Linux and macOS): it takes the image around the aim point from the screen (on Windows) or receives it from games that support the scope.
   Guide: **[Scope Dongle](Scope_Dongle_EN)** · Download: **[https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon/releases/latest](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon/releases/latest)**

## Quick Installation (Web Flasher)

The recommended way to install or update the firmware of any module (Lightgun, Dongle, Pedal, Scope or Scope Dongle) is the Web Flasher. No drivers and no programs: everything runs in your browser.

* **Requirements:** a computer with Google Chrome, Microsoft Edge or Opera.

**[LAUNCH OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=en)**

> **For advanced users:** if your browser does not support the Web Flasher, or you prefer the command line, each module's guide explains how to install the `.bin` files yourself.

## Connectivity Management
The gun chooses the connection by itself:

* **USB cable:** if the gun is connected to the computer by a USB data cable when you switch it on, it plays wired and switches the radio off.
* **Wireless:** without the cable, the gun looks for its dongle and pairs with it automatically; the dongle has already chosen the radio channel with the least interference. If **Wireless pedal** is enabled, the gun then looks for the pedal for 10 seconds. From then on the computer sees the gun exactly as if it were connected by cable.
* **Fast reconnection:** if you switch only the gun off and on again, it reconnects almost instantly to the dongle and pedal it was paired with, as long as they stayed on. After restarting the dongle, restart the wireless pedal too, if used, and then the gun: the dongle may have selected a different radio channel. If you restart only the pedal, restart the gun too.
* **Status at a glance:** the gun and dongle displays show icons for the connection type and status; the pedal uses its 4 LEDs.
* **Video scope:** the scope gets its player number from the gun and pairs by itself with a free Scope Dongle on a 5 GHz channel, separate from the gun's link. It stays paired with it until both are restarted ([scope guide](Scope_EN)).

The [lightgun guide](Lightgun_EN) describes the startup sequence step by step.

## PICON-AS Hardware Project
To build a fully wireless, battery-powered lightgun for this firmware, there is the **PICON-AS** reference project: a lightgun derived from PICON-OG, designed around a rechargeable 21700 Li-ion battery and the wireless ecosystem. It includes detailed assembly instructions, STL files for 3D printing and wiring diagrams.

Hardware manual: **[PICON-AS Documentation Site](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/)**

> [!NOTE]
> The site is already usable and its technical content is correct; a few instruction sections are still being written. It is currently in Italian only and will be translated into English once complete.

## Further Reading

- [Operational manual](Lightgun_Book_EN): buttons, pause mode, calibration, profiles, common problems and known limitations.
- [MAMEHOOKER documentation](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/wiki/MAMEHOOKER_Documentation_EN): setting up game-driven force feedback.
- [OpenFIRE serial commands](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/wiki/Serial_Commands_OpenFIRE_EN): the commands the gun accepts from force-feedback programs.
- [Video scope](Scope_EN) and [Scope Dongle](Scope_Dongle_EN): building, installing and using the scope.
- [OpenFIRE Scope Daemon](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon): the PC program that sends the video to the scopes; for game developers, it also explains how to send the video from a game.
- [Build guide](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/lightgun/docs/COMPILING.md): for developers who want to build the firmware themselves.
