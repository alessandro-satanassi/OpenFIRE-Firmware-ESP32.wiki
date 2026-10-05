# OpenFIRE Firmware for ESP32

<p align="center">
  <b>WATCH THE VIDEO SHOWCASE & GAMEPLAY:</b><br><br>
  <a href="https://youtu.be/dccmurhZ-y4"><img src="https://img.youtube.com/vi/dccmurhZ-y4/maxresdefault.jpg" alt="OpenFIRE ESP32 Video Showcase 1" width="260"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://youtu.be/D_I9fdZGsl4"><img src="https://img.youtube.com/vi/D_I9fdZGsl4/maxresdefault.jpg" alt="OpenFIRE ESP32 Video Showcase 2" width="260"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://youtu.be/Lfmg6ow8PW4"><img src="https://img.youtube.com/vi/Lfmg6ow8PW4/maxresdefault.jpg" alt="OpenFIRE ESP32 Video Showcase 3" width="260"></a>
</p>

## At a Glance

OpenFIRE ESP32 turns an ESP32-S3 board into a complete lightgun for modern TVs and monitors, for wired or wireless play.

- **Accurate aiming:** four IR emitters around the screen and a camera in the gun, with tracking refined for the Square layout, also close to the screen and towards the edges.
- **Wireless play:** a small USB dongle receives the data from the gun. The computer sees standard mouse, keyboard and gamepad devices, with the same 209 Hz update rate as the USB cable and no drivers to install. Up to four guns can play together, each with its own dongle.
- **Nothing to install:** the firmware is installed from the browser with the [Web Flasher](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=en), and the gun is configured and tested with the [WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en), online or, without Internet and even from a phone, through the WebApp stored in the gun.
- **One firmware, three cameras:** Wii Cam / DFRobot SEN0158, PixArt PAJ7025R2 and the wide-angle PixArt PAJ7025R3.
- **Complete feedback:** solenoid, rumble motor, NeoPixel LEDs and an OLED display for menus, life and ammo, with game-driven force feedback through MAMEHOOKER and similar programs.
- **Optional wireless pedal** for cover shooters such as the *Time Crisis* series.
- **Compatible with the original OpenFIRE firmware** in everyday use: same features, same outputs to games and same serial commands. It works with emulators such as MAME and RetroArch, with TeknoParrot and with MiSTer FPGA, and it is free and open source like the original project.

To build and set up your first gun, follow [Getting Started](#getting-started).

## Introduction - what is OpenFIRE-firmware *(The Open Four Infra-Red Emitter Light Gun System)*
*... from the [OpenFIRE](https://openfirelightgun.org/) project homepage:*
>OpenFIRE Lightgun is a feature-rich open-source firmware to allow lightgun enthusiasts to build their own lightgun that will work on modern flat screen displays. OpenFIRE uses small infrared LEDs mounted to the perimeter of your display arranged in a rectangle pattern with two on top and two on bottom (dual sensor bar) or a diamond pattern (one at the middle of each side). An infrared detecting camera mounted inside the lightgun is used to track the position of the infrared LEDs to aim your lightgun.
>The OpenFIRE firmware is software that is programmed onto a microcontroller circuit board inside your lightgun. When the trigger is pulled or a button pressed, the firmware sends the appropriate command to your emulator via USB or Bluetooth. The firmware also controls feedbacks such as a solenoid, rumble motor or RGB LEDs to enhance your gaming experience.
>The [OpenFIRE App/GUI](https://github.com/TeamOpenFIRE/OpenFIRE-App) is software that runs on your Windows or Linux computer and is used to configure and test your OpenFIRE lightgun.

**In this ESP32 port** the description above still applies, with two differences: wireless play uses a dedicated dongle connected to the PC (ESP-NOW protocol) instead of Bluetooth, and the gun is configured with the **[WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en)** instead of the original App.

## What is the OpenFIRE-firmware port for ESP32

This repository hosts an advanced port of the [OpenFIRE-firmware](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware) project, developed by TeamOpenFIRE, adapted and optimized for the **ESP32-S3** microcontroller architecture.

The main goal of this work is to introduce native support for **wireless gameplay via ESP-NOW**. The aim is to enable completely cable-free operation while simultaneously maintaining real-time responsiveness and behavior aligned with a directly connected PC system under typical usage conditions.

Furthermore, the **tracking system has been refined** specifically for the "square" IR LED configuration. The integration of anti-jitter techniques, better rotation handling, and increased tolerance to the temporary loss of IR emitter visibility contribute to a more stable and fluid cursor behavior. The result is more consistent tracking across different usage scenarios, with good precision even near the edges of the screen and greater flexibility in the operating distance from the monitor. ***(Note: the "diamond" configuration retains the original standard tracking).***

<a id="getting-started"></a>

## Getting Started

New to OpenFIRE? Here is what you need and the steps to follow; each step links to the detailed instructions.

**What you need:** a lightgun built around an ESP32-S3 board, with an IR camera, four IR emitters and buttons. To play without cables you also need a [dongle](Dongle_EN) plugged into the computer and a battery in the gun; the [wireless pedal](Pedal_EN) is optional.

**How much work is it?** You can follow the complete [PICON-AS project](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/) (currently in Italian), with a 3D-printable shell, wiring diagrams and a rechargeable battery, or build your own gun around an ESP32-S3 development board: basic soldering and wiring skills are enough. For the dongle, a ready-made USB stick such as the LILYGO T-Dongle-S3 only needs the firmware, with no soldering ([dongle guide](Dongle_EN)).

**Two web tools, two jobs:** the Web Flasher installs or updates the firmware on each device, while the WebApp configures and tests the lightgun. Use the Web Flasher first, then the WebApp; both are also linked from the [project hub](https://alessandro-satanassi.github.io/OpenFIRE-ESP32/?lang=en).

1. **Build the lightgun:** an ESP32-S3 board, an IR camera, a trigger and, ideally, the A and B buttons ([hardware requirements](Lightgun_EN)). Components and purchase links are on the [PICON-AS site](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/) (currently in Italian). Note the exact [board variant](Lightgun_EN#board-variant), for example N16R8.
2. **Install the firmware** with the [Web Flasher](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=en) in Chrome or Edge: choose the device, the board and its variant. For a new board, or when coming from 6.2.1, choose **Clean Install**.
3. **Open the [WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en)** and connect the lightgun with a USB data cable ([how to connect](Lightgun_Book_EN#configuration-with-the-webapp)).
4. **Set pins and camera:** assign the buttons and the camera pins in **Board Layout**, select your camera in **Gun Settings → CAMERA Model** (after a clean installation it is DFRobot/Wii) and, if fitted, enable the OLED display; then save ([details](Lightgun_Book_EN#camera-display-and-startup-settings)).
5. **Mount the four IR emitters** around the screen ([IR emitter setup](Lightgun_Book_EN#ir-emitter-setup)).
6. **Calibrate** each profile you use, then save ([how to calibrate](Lightgun_Book_EN#how-to-calibrate)).
7. **Test** the buttons in **Gun Tests** and the camera with **Open IR Camera Tester...** ([test mode](Lightgun_Book_EN#test-mode)).
8. **Play** with the USB cable, or wirelessly: plug in the [dongle](Dongle_EN) and wait about 15 seconds, switch on the [wireless pedal](Pedal_EN) if you use one, then switch on the gun. For two to four players, see [several guns](Lightgun_Book_EN#multiple-guns-and-multiplayer).

If something does not work, see [Common Problems](Lightgun_Book_EN#common-problems). The [operational manual](Lightgun_Book_EN) explains buttons, pause mode and profiles.

## What's New in 7.0.0

Version 7.0.0 introduces the **[OpenFIRE ESP32 WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en)** as the main configuration tool: configure pins and buttons, select your camera, calibrate profiles and test the lightgun without installing a desktop application.

<p align="center">
  <img src="assets/lightgun/docs/img/webapp_board_layout.png" alt="OpenFIRE ESP32 WebApp, Board Layout tab" width="80%">
</p>

* **Three camera models in one firmware:** DFRobot SEN0158 / Wii Cam, PixArt PAJ7025R2 and wide-angle PAJ7025R3. Select the installed model in the WebApp; you do not need a different firmware for each camera. The firmware also corrects the distortion of the R3's wide-angle lens.
* **Online or offline configuration:** use the online WebApp through USB or a paired dongle, or hold **B while powering on for about 2 seconds** to start the WebApp stored in the lightgun, accessible over Wi-Fi or USB networking.
* **Firmware update without opening the gun:** on a lightgun already running 7.0.0, hold **Trigger + A while powering on for about 2 seconds**, then connect its own USB OTG port to the computer and use the Web Flasher.
* **One firmware file per board:** normal updates and clean installations use the same file; a clean installation erases all settings and calibrations.
* **Square layout with LEDs at the screen corners:** besides the recommended vertical rectangle, a wider rectangle with the LEDs at the screen corners is now supported. Recalibrate after changing the emitter layout.
* **Clearer IR camera test:** each emitter circle shows the size and brightness of the light spot seen by the camera, and emitters that are not seen are marked with a red X, so LED placement and camera sensitivity are easier to check.
* **Calibration that checks the emitters:** in the WebApp and the desktop App, the crosshair turns green when the camera sees all four emitters well and orange when one of them is weak, a small panel shows each of them, and the target shots are refused while an emitter is not seen, so every calibration is taken with all four emitters in view. Six progress dots and a brief white ring show which target was acquired; the emitters panel is square, rounded and text-free.

For migration from 6.2.1, a **clean installation is recommended**. Note your current settings first, then configure the camera and pins and recalibrate. Use lightgun, dongle and pedal firmware from the same release. Configuration Apps for earlier firmware are not compatible with the new configuration protocol.

[Open the ecosystem hub](https://alessandro-satanassi.github.io/OpenFIRE-ESP32/?lang=en) for configuration, firmware installation and downloads. The [lightgun guide](Lightgun_EN) explains the connections and boot modes.

## Main Features and Capabilities
The firmware transforms the microcontroller into a highly advanced lightgun controller, offering the following core features (inherited from the original project):

* **Advanced IR Tracking:** Utilizes a four-point infrared system with real-time perspective correction. Supports multiple emitter configurations, including double lightbar (recommended) or diamond layouts, ensuring absolute precision regardless of the player's angle to the screen.
* **Complete Peripheral Support:** Native management of tactile and force feedback (Solenoid and Rumble motor), temperature monitoring via TMP36 sensor, and dynamic lighting via WS2812B NeoPixel LEDs.
* **Flexible Inputs and Mapping:** The system provides simultaneous outputs such as Keyboard, 5-button Absolute Positioning Mouse (ABS), and dual-stick Gamepad (with D-pad support). It offers a robust button mapping system configurable for any need.
* **WebApp and Internal Memory:** Configure and test the lightgun with the online or integrated **[OpenFIRE ESP32 WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en)**. Calibration profiles and settings are stored in the lightgun. Save changes before disconnecting or switching it off.
* **OLED Visual Feedback:** Support for I2C SSD1306 displays, used for menu navigation and providing visual indicators for in-game elements (e.g., life count, ammo).
* **Advanced Compatibility:** Fully compatible with PC Force Feedback handlers (such as Mame Hooker, The Hook Of The Reaper, and QMamehook) and the MiSTer FPGA ecosystem.
* **Dual-Core Optimization:** Leverages the microcontroller's dual-core capabilities to simultaneously manage input polling, camera processing, and peripheral management without any slowdowns.

## Project Philosophy and Porting
The OpenFIRE-Firmware-ESP32 firmware stems from the need to bring the features of a professional open-source lightgun to an architecture that allows maximum freedom of movement. The code was developed using the PlatformIO ecosystem and, while introducing structural innovations for wireless management, maintains extremely high logical and functional fidelity to the original TeamOpenFIRE code.

The distinctive features of this port include:

* **Transparent Wireless Integration**: The implementation of the ESP-NOW protocol allows direct communication between the peripheral and a dedicated dongle connected to the PC. This solution is designed to be totally transparent: the operating system detects the lightgun as a standard USB peripheral, with no perceivable latency and no need for third-party drivers or software.

* **Enhanced Tracking Algorithms:** This port introduces deep refinements to the spatial calculation algorithms, specifically for the "square" IR LED configuration. The system now offers exceptional cursor stability even at very close distances and correctly calculates tracking even during wide rotations of the lightgun on its axis (tilt). ***(Note: the "diamond" configuration retains the original standard tracking).*** At the end of the testing phase, if these implementations prove solid and superior, it is my intention to propose a Pull Request (PR) to the original project so that the entire OpenFIRE community can benefit from them.

* **Fidelity to the Original Code**: Excluding the necessary adaptations for the ESP32 architecture and radio transmission management, the core control logic remains consistent with the official version. This ensures that improvements and fixes made by TeamOpenFIRE can be cyclically integrated into this repository.

* **Hardware Versatility**: Although the project is focused on the wireless capabilities of the ESP32-S3, the code maintains compatibility with the RP2040 microcontroller. In the latter case, operation is limited to a wired USB connection, while still maintaining firmware uniformity within the OpenFIRE ecosystem.

Special thanks to TeamOpenFIRE for their excellent work in creating the original firmware; they deserve credit for the core architecture and our gratitude for making such an advanced system available to the community.

## Supported Microcontrollers
The firmware has been tested and optimized for the **ESP32-S3** architecture, which is the reference microcontroller for this project. The system relies entirely on the dual-core power and connectivity of the **ESP32-S3**, which supports all features, including wireless communication via ESP-NOW and HID management via USB OTG. *(e.g., ESP32-S3-WROOM1-DevKitC-1, Waveshare ESP32-S3-PICO, Waveshare ESP32-S3-ZERO, LILYGO T-Dongle-S3, ESP32-S3 Pocket Dongle S3)*.

For best results and maximum ease of assembly, the following form factors are recommended:

| Device | Recommended Boards | Usage |
| :--- | :---: | :--- |
| **Lightgun** | <img src="assets/docs/board_scheme/ESP32S3-Devkit-C.svg" width="44%"> <img src="assets/docs/board_scheme/esp32-s3-pico.svg" width="40%"> | **ESP32-S3-DevKitC-1 / Waveshare S3-PICO**<br>Ideal for integration within the gun shell due to the high number of GPIO pins, necessary to easily manage all buttons, the sensor, and actuators. |
| **Dongle** | <img src="assets/docs/board_scheme/LILYGO-T-Dongle-S3-ESP32-S3.svg" width="45%"> <img src="assets/docs/board_scheme/esp32-s3-pocket-dongle-s3.svg" width="45%"> | **LILYGO T-Dongle-S3 / Pocket Dongle S3**<br>"Turnkey" solutions with integrated USB connector. Perfect as compact receivers to connect directly to the PC or console, without the need for cables or soldering. |
| **Pedal** | <img src="assets/docs/board_scheme/esp32-s3-zero.svg" width="45%"> | **Waveshare ESP32-S3-ZERO**<br>Thanks to its ultra-compact dimensions, it is the perfect choice to be placed inside a wireless pedal structure, where space is limited and very few pins are needed. |

**Hardware Versatility and Interchangeability**
Except for the "USB Sticks" (like the LILYGO T-Dongle or Pocket Dongle), which by their physical nature are designed exclusively for PC use as receivers, **all other standard boards are universal**. 
A board like the DevKitC-1, PICO, or ZERO can be programmed and used interchangeably for the Lightgun, the Pedal, or even to build a "DIY" Dongle by wiring a USB plug. Specific hardware configuration details are illustrated in their respective folders.

> *Compatibility Note: Although the code maintains basic compatibility with the original RP2040 architecture, its use remains strictly limited to wired USB connections. Active development, optimization, and all advanced wireless features are focused exclusively on the ESP32-S3 platform.*

## System Architecture
The project is divided into three modular components, each with specific technical documentation within their respective folders:

<p align="center">
  <img src="assets/docs/img/architecture_en.png" alt="System architecture: the wireless pedal (optional) connects to the lightgun via ESP-NOW, the lightgun connects via ESP-NOW to the dongle, which is plugged into the PC by USB; for wired play the lightgun is connected to the PC directly by USB cable" width="100%">
</p>

For wireless play the pedal talks to the lightgun, and the lightgun to the dongle plugged into the PC. For wired play the lightgun is connected to the PC directly by USB cable.

1. ***Lightgun Firmware***
   The main firmware that manages the IR sensor, button logic, and feedback peripherals (solenoid, rumble, LEDs). It can operate in both wireless and wired modes.
   Technical documentation: **[Lightgun Folder](Lightgun_EN)**

2. ***Receiver Dongle***
   The Dongle acts as an invisible bridge between the lightgun and the PC. It handles the reception of ESP-NOW packets and translates the data into standard HID protocols.
   Technical documentation: **[Dongle Folder](Dongle_EN)**

3. ***Wireless Pedal***
   An optional but essential accessory for certain cover shooter titles (e.g., Time Crisis). It communicates directly with the lightgun to send ultra-low latency input signals, eliminating the need for bulky wiring on the floor.
   Technical documentation: **[Pedal Folder](Pedal_EN)**

## Quick Installation (Web Flasher)

The easiest, fastest, and safest way to install or update the firmware for any module (Lightgun, Dongle, or Pedal) is using our unified Web Flasher. It requires no external drivers or software: everything runs directly within your browser.

* **Requirements:** PC/Mac with Google Chrome, Microsoft Edge, or Opera.

**[LAUNCH OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=en)**

> **Note for advanced users:** If your browser does not support the Web Flasher, or if you prefer to proceed via command line or external tools, you can find the manual `.bin` flashing instructions in the technical documentation of each specific module (Lightgun, Dongle, or Pedal).

## Connectivity Management
The firmware intelligently manages connection priorities:

* **Wired Connection**: In normal operating mode, a USB data connection to the PC takes priority over the wireless dongle connection. The special WebApp boot mode also enables the configuration network.

* **Wireless Connection**: In the absence of a USB connection, the lightgun activates ESP-NOW mode. The pairing process is completely automatic and requires no user intervention: the dongle connected to the PC handles scanning the environment to select the radio channel with the least interference. The lightgun then searches for an available dongle and pairs with it. Immediately after, if **Wireless pedal** is enabled in the WebApp and neither pedal input has a wired pin assigned, the lightgun starts a 10-second search to locate and pair an available wireless pedal (the use of which is entirely optional; the system works perfectly without it). Once the connection is established, the PC will manage the peripheral exactly as if it were connected via cable, with no operational difference.
In the event of a power-off and subsequent restart of the lightgun, the system will prioritize searching for the last paired dongle and pedal to ensure instant reconnection; if it does not detect them, it will automatically start a new search. *(Note: this instant reconnection is only possible if the dongle and pedal have remained continuously powered on since the first pairing; if they are rebooted, they will reset and listen for new connections, requiring a new scan from the lightgun)*.

* **Visual Feedback**: If the system is equipped with a display, the interface will show dedicated icons to distinguish the connection state (USB or Wireless) and monitor the link status (on the lightgun and dongle displays, or via 4 dedicated LEDs on the pedal).

## PICON-AS Hardware Project
For those who wish to build a fully battery-operated wireless lightgun based on this firmware, the **PICON-AS** reference hardware project is available. This is a lightgun derived from the PICON-OG project, optimized to integrate a rechargeable 21700 Li-ion battery and support the cable-free wireless ecosystem.
This project provides detailed assembly instructions, complete with STL files for 3D printing and wiring diagrams.

Hardware manual: **[PICON-AS Documentation Site](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/)**

> [!NOTE]
> The site is already usable and the technical content is correct; we are just finalizing the drafting of some instruction sections. Currently, the site is only available in Italian, but it will be translated into English once completed.

## Further Reading

- [Operational manual](Lightgun_Book_EN): buttons, pause mode, calibration, profiles, common problems and known limitations.
- [MAMEHOOKER documentation](MAMEHOOKER_Documentation_EN): setting up game-driven force feedback.
- [OpenFIRE serial commands](Serial_Commands_OpenFIRE_EN): the commands the gun accepts from force-feedback programs.
- [Changelog](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/CHANGELOG.md): what changed in each release.
