# Lightgun Firmware (ESP32-S3)

This section contains specific documentation for building and programming the main Lightgun module based on the ESP32-S3.

---

## Hardware Requirements

OpenFIRE's flexibility allows you to build a lightgun ranging from the most basic configuration to a complete arcade system with full feedback.

Below is the reference hardware architecture (based on the PICON-AS ecosystem) illustrating the required core components and the optional add-ons supported by the firmware.

<p align="center">
  <img src="assets/lightgun/docs/img/picon_AS_opzioni_refactory.png" alt="Lightgun Hardware Architecture Reference" width="100%">
</p>

### Mandatory Components (Essentials)
For the basic operation of the aiming and shooting system, the following are indispensable:

* **Microcontroller:** An **ESP32-S3** to run the firmware. Recommended and tested boards are:
  * *ESP32-S3-WROOM1-DevKitC-1*
  * *Waveshare ESP32-S3-PICO*
  * *Waveshare ESP32-S3-ZERO (Mini)*
  * **Antenna:** keep a small clear area around the board's antenna (the printed antenna at the end of the ESP32-S3 module). Do not route wires over it or right next to it, and do not cover it with metal parts: wires touching the antenna greatly reduce the wireless range and reliability.
* **Optical Sensor:** Choose **DFRobot SEN0158 / Wii Cam**, **PixArt PAJ7025R2**, or **PixArt PAJ7025R3** (wide-angle lens). All three are supported by the same board firmware. Select the installed model in **Gun Settings → CAMERA Model**, configure its communication pins in **Board Layout**, then save. Recalibrate after changing the camera or lens.
  * DFRobot / Wii Cam uses **I2C (SDA, SCL)**. A bare Wii Cam also needs the appropriate clock signal.
  * PAJ7025R2 / R3 uses **SPI (RX/MISO, TX/MOSI, SCK, CSn)**. These are signal connections, in addition to power and ground; use the correct wiring and supply for your camera module.
  * The R3's wider field of view helps at short distances; it is not a guarantee of better accuracy or greater range.
  * **Which one to choose?** The DFRobot SEN0158 is no longer in production; a Wii Cam can be used in its place, with the same **DFRobot SEN0158 / Wii** setting (the one selected after a clean installation). The PixArt PAJ7025R2 and R3 are the new, high-performance cameras: they need SPI wiring and 850 nm emitters, and also measure the brightness of each IR point (shown in the WebApp IR test); the R3, with its wide-angle lens, suits playing close to the screen. Purchase links and wiring instructions for the supported cameras are on the [PICON-AS site](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/) (currently in Italian).
* **IR Emitters:** 4x infrared LEDs: use **940 nm for DFRobot / Wii Cam** and **850 nm for PixArt PAJ7025R2 / R3**. Wii sensor bars are intended for the DFRobot/Wii option, not as the recommended source for PixArt cameras. Choose suitable current limiting and power for your LEDs; for example, the OSRAM SFH 4547 is a 940 nm LED, suitable for DFRobot/Wii but not for the PixArt cameras.
* **Primary Input:** At least 1 switch to use as a trigger.

### Highly Recommended Components
Although the lightgun can work with just the trigger, to fully enjoy almost all existing retro lightgun games, it is highly recommended to add:
* **A and B Buttons:** 2 additional switches to handle reloads or secondary actions.

### Optional Modules:
Feel free to integrate the components you prefer for your custom build:

**Switches (Buttons):**
The firmware natively manages up to 13 additional switches/buttons (besides the trigger), all fully configurable via the OpenFIRE ESP32 WebApp (refer to the subsequent pinout images for mappings):
* **C Button:** An additional switch alongside A and B.
* **D-Pad Module:** A 5-way directional navigation switch (Up, Down, Left, Right, Center).
* **System Buttons:** 2 additional switches dedicated to *Start* and *Select*.
* **Pump Switch:** A switch to simulate pump action reloading.
* **Pedal Button:** A switch for the main pedal *(n.b. do not configure this if using the wireless pedal)*.
* **Alt Pedal Button:** A switch for the secondary pedal, useful for games that require it *(n.b. do not configure this if using the wireless pedal)*.

**Additional Controls:**
* **Analog Joystick:** A 2-axis analog joystick module.

**Force Feedback, Haptics, and Hardware Switches:**
* **Solenoid (12V-24V):** Any solenoid paired with its respective MOSFET driver board *(requires a separate adjustable 12-24V power supply)*.
  * *Note for Wireless builds:* Alternatively, strictly for 12V solenoids and 100% wireless builds, you can use a high-discharge (minimum 10A) 3.7V Li-ion battery paired with a powerful booster board like the **MP3429** (3.7V -> 12V). Although both 18650 and 21700 formats are supported, the **21700** is highly recommended to ensure acceptable battery life.
  * *Beware of Interference (EMI):* Solenoids can cause USB or radio disconnections if the wiring is too thin. Solenoid power cables should be at least **24AWG**.
* **Temperature Sensor (TMP36):** To be placed in contact with the solenoid to monitor and prevent component overheating during long gaming sessions.
  * *Wiring tip:* give the sensor its own ground (GND) wire straight to a GND pin of the board, not shared with the camera or other modules. Current flowing through a shared ground wire makes the sensor read too high (for example about 90 °C instead of 20 °C). A 0.1 µF capacitor between its VCC and GND pins, close to the sensor, makes the reading more stable.
* **Rumble Motor (5V):** Any gamepad vibration motor with a basic driver board.
* **2-way SPDT Switches:** Very useful for directly adjusting (via hardware on/off) the Rumble, Solenoid, or Rapid Fire state *(note: if you do not install these physical switches, these functions can still be adjusted via software from the menu).*

**Lighting and Display:**
* **NeoPixel:** You can use NeoPixel WS2812B modules for dynamic lighting and real-time in-game reactions.
* **RGB LED:** You can use standard 4-pin RGB LEDs for dynamic lighting and real-time in-game reactions.
* **OLED Display:** A small 128x64 I2C-based (2-wire/4-pin) **SSD1306** screen, extremely useful for providing a visual interface for the menu, connection status, and health/ammo counter feedback. It is disabled by default: enable it in the WebApp (**Gun Settings → I2C Peripherals**), as explained in the [manual](Lightgun_Book_EN#camera-display-and-startup-settings).

### Resources and Assembly Guides
You can find purchase links for the components and detailed assembly instructions within my hardware project **[PICON-AS](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/)**.

I am also attaching some graphic guides for DIY building and component wiring, originally provided by the OpenFIRE project. *Please note: although the images show connections on a Raspberry Pi Pico (RP2040), the wiring logic is identical and applicable to any configured ESP32-S3 pin.*
* **[OpenFIRE Hardware Guide](assets/lightgun/docs/guide/OpenFIRE-Hardware-Guide_1.2.pdf)**

---

## Default Board Pinouts

Refer to the following images for the default pinouts of the boards shown below. 
> **Warning:** Each board supports fully custom layouts. If you decide to solder components to different pins for wiring convenience, you can freely reassign them using the **OpenFIRE ESP32 WebApp**.

| ESP32-S3-DevKitC-1 | Waveshare ESP32-S3-PICO | Waveshare ESP32-S3-ZERO |
| :---: | :---: | :---: |
| <img src="assets/lightgun/docs/board_scheme/LIGHTGUN-ESP32S3-Devkit-C.svg" width="100%" alt="Pinout DevKitC-1"> | <img src="assets/lightgun/docs/board_scheme/LIGHTGUN-esp32-s3-pico.svg" width="100%" alt="Pinout S3-PICO"> | <img src="assets/lightgun/docs/board_scheme/LIGHTGUN-esp32-s3-zero.svg" width="100%" alt="Pinout S3-ZERO"> |

---

## Firmware Installation and Flashing

#### WEB FLASHER (Recommended for all users)
The easiest, fastest, and safest way to install or update the firmware. It does not require installing any drivers or external software: it runs entirely within your browser.
* **Requirements:** PC/Mac with Google Chrome, Microsoft Edge, or Opera.

**[LAUNCH OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=en)**

<a id="board-variant"></a>

> **Which board variant do I have?** Choose the exact board and variant, for example **DevKitC-1 N16R8** or **N8R2**, **Waveshare ZERO N8R8** or **N4R2**. The code is printed on the metal shield of the module or on the chip (for example *ESP32-S3-WROOM-1-N16R8*, or *ESP32-S3FH4R2* on a Waveshare ZERO) and is given in the seller's description: the number after **N** (or **H**) is the flash size in MB, the one after **R** the PSRAM size in MB. If the board does not start, or keeps restarting after the installation, install again choosing the correct variant, using the board's BOOT/RESET procedure if needed.

---

#### *FOR ADVANCED USERS:*
If your browser does not support the Web Flasher, or if you prefer to proceed via command line or external tools, you can download and install the specific files.

Unlike RP2040 microcontrollers (which use `.UF2` file drag-and-drop), the ESP32-S3 requires flashing binary (`.bin`) files via serial communication. 

To make this process as easy as possible, you will find ready-made packages for each supported board on the **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)** page.

### Method 1: Simplified Script Procedure
This is the fastest method and does not require installing additional software. Packages are available for **Windows, Linux, and MacOS**.

1. Go to the **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)** page and download the "Simplified Procedure" ZIP for your board and operating system (e.g., `OpenFIRE-LIGHTGUN-ESP32_S3_WROOM1_DevKitC_1_N16R8-windows-64bit.zip`).
2. Extract the entire content of the ZIP archive into a folder on your PC.
3. Connect the ESP32-S3 board to your computer via USB cable *(make sure it is a data cable, not just for charging)*.
4. Run the `flash_firmware` script (on Windows it will be a `.bat` file).
5. The script will automatically search for the serial port and guide you through the installation.

> **Normal update or clean installation**
> Version 7.0.0 provides **one file per board**, with no separate NoFS/Full or camera-specific variants.
> * **Normal update:** writes the firmware without erasing the saved settings and calibrations. Press **Enter** in the supplied script.
> * **Clean installation:** erases the whole flash, then writes the **same firmware**. Type **1** in the supplied script. **All settings and calibrations are deleted**; defaults are created at first boot.
> For migration from 6.2.1, a clean installation is recommended. Note your settings beforehand, then configure and recalibrate. Select the exact board and flash/PSRAM variant.

### Method 2: Manual Installation
For advanced users who prefer to use GUI tools like **NodeMCU PyFlasher** or the **esptool** command-line utility, individual merged `.bin` files are provided on the Release page for address `0x0`. With the supplied esptool 5.x, a clean write uses `write-flash --erase-all`; omit `--erase-all` for a normal update. This is a local USB flashing procedure, not an update over Wi-Fi or the wireless dongle.

---

### Troubleshooting

* **Entering update mode:** on a lightgun running 7.0.0, hold **Trigger + A at power-on for about 2 seconds**; the OLED, if fitted, shows **Ready for firmware update**. Connect the lightgun's own USB OTG port, not the dongle. If the gun is running normally, the Web Flasher can also restart it into update mode by itself; a software restart makes the port disappear and reappear, so wait, start again and select the new port. For first installation, older firmware or recovery, use the board's physical **BOOT/RESET** procedure. The board's BOOT button is not the lightgun's B button.
* **Antivirus False Positive (Windows):** The script uses the original `esptool.exe` from Espressif. Some antivirus software might block it or flag it as a false positive. The file is 100% safe; you may need to add it to your temporary exceptions.
* **Post-installation configuration:** open the **[OpenFIRE ESP32 WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en)**, or use the integrated offline WebApp described below.

## Configuration with the WebApp

* **Online:** open the [WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en) in a desktop browser with Web Serial support (for example Chrome or Edge), then select the lightgun or its paired dongle.
* **Offline:** hold **B at power-on for about 2 seconds**. Connect to **OpenFIRE_Config** and open **http://192.168.4.1** or **http://openfire.local** in your normal browser after accepting the network without Internet. With a USB OTG data cable, you can instead use **http://192.168.7.1** over USB networking (NCM), if supported by the computer.
* **Save and reboot:** save the configuration, disconnect from the WebApp, then reboot without holding buttons to return to normal mode. In USB WebApp mode the virtual serial port is absent, so serial tools such as MAMEHOOKER are unavailable until that reboot.

See the [operational manual](Lightgun_Book_EN#configuration-with-the-webapp) for the full procedure, camera selection, button combinations and connection limitations.

## Boot Sequence and Connectivity

During a normal boot (without a special button combination), the firmware executes the following initialization sequence. Here is what happens step by step:

### 1. Automatic Joystick Calibration
If you have an analog joystick installed, the system detects its center (zero point) as soon as it receives power.
> [!IMPORTANT]
> The procedure takes about two seconds. During this phase, **DO NOT touch the joystick** to ensure proper calibration.

### 2. Connectivity Management (USB vs Wireless)
The system intelligently determines how to communicate with the PC:
* **Wired Connection:** During normal startup, if the USB cable is already connected to the PC, the lightgun enters wired mode and disables the radio to save power. The special B startup mode instead enables the configuration network.
* **Wireless Connection (ESP-NOW):** If the USB cable is disconnected, the wireless sequence begins:
  1. The **Dongle** (already connected to the PC) scans the environment, selects the Wi-Fi channel with the least interference for optimal transmission, and starts listening.
  2. The **Lightgun** repeatedly advertises its presence on all channels until a free Dongle responds. *(Note: if you decide to plug in the USB cable during this waiting phase, the system interrupts the search and instantly switches to wired mode).*
  3. Once the Dongle is detected, **Pairing** occurs. From this moment on, the PC will handle the peripheral exactly as if it were connected via cable, with no difference in performance.

### 3. Wireless Pedal Search (Optional)
Immediately after pairing with the Dongle (with **Wireless pedal** enabled in Gun Settings and neither pedal input assigned to a wired pin), the gun opens a **10-second** window during which it searches for a free wireless Pedal on the newly agreed radio channel.
* If it finds a Pedal, it pairs it to its profile. The LEDs on the pedal will physically indicate which Player it has been assigned to.
* If you do not use a wireless pedal, disable **Wireless pedal** and save to skip this search.
* The wireless pedal is searched only when the gun connects through the Dongle. When the gun is connected to the computer by USB cable, use a wired pedal instead.
* If no Pedal is found after 10 seconds, the boot process concludes normally, and you are ready to play (the pedal is entirely optional).

### 4. Fast Reconnection
In the event the lightgun alone is powered off and restarted (for example, due to shutdown from a low battery), the system will prioritize searching for the last Dongle and Pedal it was paired with to ensure a near-instant connection. 
* *Note:* This fast reconnection only occurs if the Dongle and Pedal have remained continuously powered on since the initial pairing. If they have been restarted, they will revert to a "new search" state, and the lightgun will need to perform a full channel scan.

### 5. Connection Status (Visual Feedback)
If your lightgun is equipped with an OLED display, the main interface will show an icon at the top to confirm the working status:
* **Wi-Fi Icon:** Connection established via wireless Dongle.
* **USB Icon:** Wired connection active.

---

## Operational Manual and User Instructions

> [!IMPORTANT]
> **Have you finished assembling and flashing the firmware? Great job, but you're not done yet!**
> 
> To properly use your lightgun and fully exploit its potential, it is **crucial** to understand how to interact with the system. The gun features internal menus, button combinations, and specific calibration procedures that you need to know.

In the **Operational Manual**, you will find all the essential information on:

* **Calibration Procedure:** How to perform the on-screen calibration to ensure perfect line-of-sight aiming.
* **Controls and Shortcuts:** What the default button functions are and how to access "Pause Mode".
* **Profile Management:** How to switch between profiles and save your configurations to the gun's internal memory.
* **On-the-Fly Adjustments:** How to turn the Rumble and Solenoid on/off directly from the gun and adjust the IR camera sensitivity.

**[CLICK HERE TO READ THE FULL OPERATIONAL MANUAL](Lightgun_Book_EN)**

---

## Technical Information for Developers

This guide is written for lightgun users. If you want to modify the source code or contribute to the project, the firmware is built with **PlatformIO** using the project configuration included in this repository.
