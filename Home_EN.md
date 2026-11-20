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

This repository is a port of the [OpenFIRE firmware](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware) by TeamOpenFIRE to the **ESP32-S3** microcontroller. It keeps the original project's features, with three main differences:

- **Wireless play through a dongle:** instead of Bluetooth, the gun talks to a small dongle plugged into the computer over **ESP-NOW**, the ESP32's own radio protocol. The gun keeps the same responsiveness and behaviour as when it is connected by cable.
- **Refined tracking for the Square and Diamond layouts:** less jitter, better handling of a tilted gun and more tolerance when an emitter briefly disappears from view, for a steadier pointer, accurate up to the screen edges and over a wider range of distances.
- **Configuration in the browser:** the gun is configured with the **[WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en)** instead of the original App.

<a id="getting-started"></a>

## Getting Started

New to OpenFIRE? Here is what you need and the steps to follow; each step links to the detailed instructions.

**What you need:** a lightgun built around an ESP32-S3 board, with an IR camera, four IR emitters and buttons. To play without cables you also need a [dongle](Dongle_EN) plugged into the computer and a battery in the gun; the [wireless pedal](Pedal_EN) is optional.

**How much work is it?** You can follow the complete [PICON-AS project](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/) (currently in Italian), with a 3D-printable shell, wiring diagrams and a rechargeable battery, or build your own gun around an ESP32-S3 development board: basic soldering and wiring skills are enough. For the dongle, a ready-made USB stick such as the LILYGO T-Dongle-S3 only needs the firmware, with no soldering ([dongle guide](Dongle_EN)).

**Two web tools, two jobs:** the Web Flasher installs or updates the firmware on each device, while the WebApp configures and tests the lightgun. Use the Web Flasher first, then the WebApp; both are also linked from the [project hub](https://alessandro-satanassi.github.io/OpenFIRE-ESP32/?lang=en).

1. **Build the lightgun:** an ESP32-S3 board, an IR camera, a trigger and, ideally, the A and B buttons ([hardware requirements](Lightgun_EN)). Components and purchase links are on the [PICON-AS site](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/). Note the exact [board variant](Lightgun_EN#board-variant), for example N16R8.
2. **Install the firmware** with the [Web Flasher](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=en) in Chrome, Edge or Opera: choose the device, the board and its variant. For a new board, or when coming from 6.2.1, choose **Clean Install**.
3. **Open the [WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en)** and connect the lightgun with a USB data cable ([how to connect](Lightgun_Book_EN#configuration-with-the-webapp)).
4. **Set pins and camera:** assign the buttons and the camera pins in **Board Layout**, select your camera in **Gun Settings → CAMERA Model** (after a clean installation it is DFRobot/Wii) and, if fitted, enable the OLED display; then save ([details](Lightgun_Book_EN#camera-display-and-startup-settings)).
5. **Mount the four IR emitters** around the screen ([IR emitter setup](Lightgun_Book_EN#ir-emitter-setup)).
6. **Calibrate** each profile you use, then save ([how to calibrate](Lightgun_Book_EN#how-to-calibrate)).
7. **Test** the buttons in **Gun Tests**, the camera with **Open IR Camera Tester...** and the aim with **Open Aim Test...** ([test mode](Lightgun_Book_EN#test-mode)).
8. **Play** with the USB cable, or wirelessly: plug in the [dongle](Dongle_EN) and wait about 20 seconds, switch on the [wireless pedal](Pedal_EN) if you use one, then switch on the gun. [Your First Game](Lightgun_Book_EN#your-first-game) explains how to leave configuration and set up the game's inputs. For two to four players, see [several guns](Lightgun_Book_EN#multiple-guns-and-multiplayer).

For a first test after calibration, try [OpenFIRE ShootingGallery](https://alessandro-satanassi.itch.io/openfire-shootinggallery), a mini-game created for testing your lightgun, playable online or available to download for Windows, Linux and macOS.

If something does not work, see [Common Problems](Lightgun_Book_EN#common-problems). The [operational manual](Lightgun_Book_EN) explains buttons, pause mode and profiles.

## What's New in 7.1.2

* **Aim test:** in **Gun Tests**, **Open Aim Test...** opens a fullscreen grid with nine targets to check the aim, the buttons and the recoil together, in the WebApp and in the desktop App ([test mode](Lightgun_Book_EN#test-mode)).
* **Polling rate test:** measures how often the gun really sends its aim to the computer, with the USB cable or through the dongle: **Measure Polling Rate** in the WebApp menu bar, or the button next to the COM port in the desktop App. The expected value is about 209 Hz.
* **Wireless transmit power:** choose the power with which the gun transmits to the dongle and the pedal, from 2 to 20 dBm, in **Gun Settings → Input / Output** (shown with **View > Show Unsafe Settings**). The default, 16.5 dBm, is the power used so far ([operations manual](Lightgun_Book_EN#camera-display-and-startup-settings)).
* **More reliable wireless link:** data from the desktop App or MAMEHooker no longer stays waiting when the radio queue is full, and damaged packets are discarded.
* **Better channel choice on the dongle:** at start-up the dongle picks the radio channel with the least interference more reliably, and can now also use channels 12 and 13. Wait about 20 seconds after plugging it in before switching on the pedal and the gun.

**Updating from 7.1.1:** a normal update keeps settings and calibrations, and there is no need to calibrate again. Update the lightgun, the dongle and the pedal together: all three firmware change. On a Waveshare ESP32-S3 Zero dongle with display, first move the display wires to the [new pins](Dongle_EN#zero-display-pins).

### Introduced in 7.1.1

* **Tolerant calibration:** for those who cannot step back far enough to calibrate, the WebApp offers the **Tolerant calibration** option in the *Calibration Profiles* tab. At the edges two emitters in view are enough and at the corners even fewer, while a shot is still refused when the gun is rotated too much or the aim is still far from the target. The result is usually very close to the standard calibration, which stays the default and the most precise ([how it works](Lightgun_Book_EN#tolerant-calibration)).
* **More precise aim with the PAJ7025R3 camera:** when only two or three emitters are in view, the hidden ones are rebuilt taking the wide-angle lens into account, so the pointer stays on target near the edges of the screen.

**Updating from 7.1.0:** a normal update keeps settings and calibrations, and there is no need to calibrate again.

### Introduced in 7.1.0

* **More accurate calibration with the four corners:** the WebApp, the desktop App and the gun now calibrate with ten targets, adding the four corners of the screen. The corners correct small differences in how the emitters are placed, and every shot is used to refine the result, for an aim that stays on target across the whole screen.
* **Wireless power saving for the lightgun:** on battery, playing through the dongle, the gun goes into standby after 15 minutes without use (or 5, 30, 60 minutes, or never, as set in the WebApp). Pull the trigger to resume, still paired to the same dongle.
* **Wireless power saving for the pedal:** the pedal switches off its radio after 15 minutes without presses and wakes up with a press.
* **Parallax correction:** for guns with the camera mounted below the sight, it keeps the aim on target when you play closer to or farther from the screen than where you calibrated.
* **Camera lens refinement:** sweeping the gun over the screen, the WebApp computes the lens values of your own camera and shows them next to the current ones, so you choose whether to apply them; useful above all with the wide-angle PAJ7025R3 (**Gun Settings → CAMERA Model → Refine lens...**). Do it before calibrating, then calibrate each profile again.
* **Steadier tracking:** hidden emitters are rebuilt more accurately when only two or three are in view, and the Diamond layout now uses the refined tracking too.
* **Calibration help:** a shot is refused while the gun is rotated too much around the barrel, and the manual lists the minimum calibration distance for each camera and screen size.
* **IR emitter alignment assistant by distance:** set your playing distance and the assistant places the Square LEDs for the best precision at that distance, with green, orange or red showing how much room you have to move. **Force legacy placement** keeps the fixed 0.711 ratio.
* **Switches in Gun Tests:** the WebApp shows whether the Rumble, Solenoid and Autofire switches are on, taking the **NC** setting into account.

**Updating from 7.0.0:** a normal update keeps settings and calibrations; calibrate each profile again to benefit from the corners. Use lightgun, dongle and pedal firmware from the same release. On a 4 MB lightgun (Waveshare ESP32-S3 Zero N4R2) do a clean installation instead: this version changes the flash partitions, so settings and calibrations go back to their defaults.

### Introduced in 7.0.0

Version 7.0.0 introduces the **[OpenFIRE ESP32 WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en)** as the main configuration tool: map pins and buttons, choose your camera, calibrate profiles and test the lightgun without installing anything.

<p align="center">
  <img src="assets/lightgun/docs/img/webapp_board_layout.png" alt="OpenFIRE ESP32 WebApp, Board Layout tab" width="80%">
</p>

* **Three camera models in one firmware:** DFRobot SEN0158 / Wii Cam, PixArt PAJ7025R2 and the wide-angle PAJ7025R3. Select yours in the WebApp: no separate firmware per camera. The firmware also corrects the distortion of the R3's wide-angle lens.
* **Online or offline configuration:** use the online WebApp through the USB cable or the paired dongle, or hold **B while switching on for about 2 seconds** to start the WebApp stored in the lightgun, reachable over Wi-Fi or USB networking, phones included.
* **Firmware update without opening the gun:** on a lightgun already running 7.0.0 or later, hold **Trigger + A while switching on for about 2 seconds**, then connect its USB OTG port to the computer and use the Web Flasher.
* **One firmware file per board:** normal updates and clean installations use the same file; a clean installation erases all settings and calibrations.
* **Square layout with LEDs at the screen corners:** besides the recommended vertical rectangle, a wider rectangle with the LEDs at the screen corners is now supported. Calibrate again after changing the emitter layout.
* **Clearer IR camera test:** each emitter circle shows the size and brightness of the light spot seen by the camera, emitters that are not seen are marked with a red X, and a legend explains every symbol. LED placement and camera sensitivity are much easier to check.
* **Calibration that checks the emitters:** in the WebApp and the desktop App the crosshair is green when the camera sees all four emitters well, orange when one is weak and red when one is missing; a panel shows each emitter, and target shots are refused while an emitter is not seen. Progress dots mark the targets, and a brief white flash on the crosshair confirms each accepted shot.
* **Easier calibration from the gun:** the cursor traces a small circle on each target, and an OLED display shows where the target is and how far along you are.
* **Output mode from the pause menu:** switch between absolute mouse and gamepad (aim on the right or the left stick) while you play, without serial commands: **Output Mode** in the Simple Pause Menu, or Select + Up / Select + Down in Hotkey pause mode. The change lasts until the gun is switched off; the startup mode is set in the WebApp.
* **Normally closed (NC) inputs:** buttons, pedals and switches with a normally closed contact, such as the Blamcon Vyper loader, work by ticking **NC** next to their pin in **Board Layout** (custom pins only, with **View > Show Unsafe Settings** on).

For migration from 6.2.1, a **clean installation is recommended**. Note your current settings first, then configure the camera and pins and calibrate again. Use lightgun, dongle and pedal firmware from the same release. Configuration Apps for earlier firmware do not work with the new configuration protocol. Pin layout files exported with 6.2.1 cannot be imported: set the pins again and export a new file.

[Open the ecosystem hub](https://alessandro-satanassi.github.io/OpenFIRE-ESP32/?lang=en) for configuration, firmware installation and downloads. The [lightgun guide](Lightgun_EN) explains the connections and boot modes. The [changelog](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/CHANGELOG.md) lists every change.

## Main Features and Capabilities
The firmware turns the microcontroller into a complete lightgun controller, with the features of the original project:

* **Advanced IR tracking:** four infrared points with real-time perspective correction, so aiming stays accurate even when you do not stand exactly in front of the screen. Double lightbar (Square, recommended) and Diamond layouts are supported.
* **Complete peripheral support:** recoil and vibration (solenoid and rumble motor), solenoid temperature monitoring with a TMP36 sensor, and NeoPixel WS2812B or RGB lighting.
* **Flexible inputs and mapping:** keyboard, 5-button absolute-positioning mouse and dual-stick gamepad with D-pad, all at the same time, with every button freely remappable.
* **WebApp and internal memory:** configure and test the lightgun with the online or built-in **[OpenFIRE ESP32 WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en)**. Calibration profiles and settings are stored in the gun; save before disconnecting or switching it off.
* **OLED display:** an SSD1306 I2C display for the pause menu, the calibration guide, the connection status and the life and ammo counters.
* **Broad compatibility:** works with PC force feedback programs (such as MAMEHOOKER, The Hook Of The Reaper and QMamehook) and with MiSTer FPGA.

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
The project is built and tested for the **ESP32-S3**, which supports every feature, including the ESP-NOW wireless link and the USB OTG port that presents the gun to the computer *(for example ESP32-S3-WROOM1-DevKitC-1, Waveshare ESP32-S3-PICO, Waveshare ESP32-S3-ZERO, LILYGO T-Dongle-S3, ESP32-S3 Pocket Dongle S3)*.

For the easiest build, these boards are recommended:

| Device | Recommended Boards | Usage |
| :--- | :---: | :--- |
| **Lightgun** | <img src="assets/docs/board_scheme/ESP32S3-Devkit-C.svg" width="44%"> <img src="assets/docs/board_scheme/esp32-s3-pico.svg" width="40%"> | **ESP32-S3-DevKitC-1 / Waveshare S3-PICO**<br>Ideal inside the gun shell, with plenty of pins for all the buttons, the camera and the feedback devices. |
| **Dongle** | <img src="assets/docs/board_scheme/LILYGO-T-Dongle-S3-ESP32-S3.svg" width="45%"> <img src="assets/docs/board_scheme/esp32-s3-pocket-dongle-s3.svg" width="45%"> | **LILYGO T-Dongle-S3 / Pocket Dongle S3**<br>Ready-made sticks with a built-in USB connector: plug them straight into the computer, no cables or soldering. |
| **Pedal** | <img src="assets/docs/board_scheme/esp32-s3-zero.svg" width="45%"> | **Waveshare ESP32-S3-ZERO**<br>Tiny, so it fits inside a pedal, where space is tight and only a few pins are needed. |

**Any standard board, any role:** apart from the USB sticks (LILYGO T-Dongle, Pocket Dongle), which are made to be plugged into the computer as receivers, a DevKitC-1, PICO or ZERO can be used for the lightgun, the pedal or even a home-made dongle with a USB cable. Each module's guide shows the wiring.

> *RP2040 boards: the code still builds for the original RP2040 boards, but only for wired USB play. Development and all the wireless features are focused on the ESP32-S3.*

## System Architecture
The project has three parts, each with its own guide:

<p align="center">
  <img src="assets/docs/img/architecture_en.png" alt="System architecture: the wireless pedal (optional) connects to the lightgun via ESP-NOW, the lightgun connects via ESP-NOW to the dongle, which is plugged into the PC by USB; for wired play the lightgun is connected to the PC directly by USB cable" width="100%">
</p>

For wireless play the pedal talks to the lightgun, and the lightgun to the dongle plugged into the PC. For wired play the lightgun is connected to the PC directly by USB cable.

1. ***Lightgun Firmware***
   The heart of the system: camera, buttons and feedback devices (solenoid, rumble, LEDs), wired or wireless.
   Guide: **[Lightgun Folder](Lightgun_EN)**

2. ***Receiver Dongle***
   The invisible bridge between the lightgun and the PC: it receives the gun's data over ESP-NOW and presents it to the computer as standard USB devices.
   Guide: **[Dongle Folder](Dongle_EN)**

3. ***Wireless Pedal***
   Optional, but essential for cover shooters such as Time Crisis. It talks directly to the gun with very low latency, with no cable across the floor.
   Guide: **[Pedal Folder](Pedal_EN)**

## Quick Installation (Web Flasher)

The recommended way to install or update the firmware of any module (Lightgun, Dongle or Pedal) is the Web Flasher. No drivers and no programs: everything runs in your browser.

* **Requirements:** a computer with Google Chrome, Microsoft Edge or Opera.

**[LAUNCH OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=en)**

> **For advanced users:** if your browser does not support the Web Flasher, or you prefer the command line, each module's guide explains how to install the `.bin` files yourself.

## Connectivity Management
The gun chooses the connection by itself:

* **USB cable:** if the gun is connected to the computer by a USB data cable when you switch it on, it plays wired and switches the radio off.
* **Wireless:** without the cable, the gun looks for its dongle and pairs with it automatically; the dongle has already chosen the radio channel with the least interference. If **Wireless pedal** is enabled, the gun then looks for the pedal for 10 seconds. From then on the computer sees the gun exactly as if it were connected by cable.
* **Fast reconnection:** if you switch only the gun off and on again, it reconnects almost instantly to the dongle and pedal it was paired with, as long as they stayed on. After restarting the dongle, restart the wireless pedal too, if used, and then the gun: the dongle may have selected a different radio channel. If you restart only the pedal, restart the gun too.
* **Status at a glance:** the gun and dongle displays show icons for the connection type and status; the pedal uses its 4 LEDs.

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
- [Changelog](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/CHANGELOG.md): what changed in each release.
- [Build guide](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/lightgun/docs/COMPILING.md): for developers who want to build the firmware themselves.
