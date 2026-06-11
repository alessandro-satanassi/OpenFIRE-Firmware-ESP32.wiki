# Lightgun Firmware (ESP32-S3)

This section contains specific documentation for building and programming the main Lightgun module based on the ESP32-S3.

---

## 🛠️ Hardware Requirements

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
  * *Waveshare ESP32-S3-ZERO (Mini)* *(not yet tested)*
* **Optical Sensor:** **DFRobot SEN0158** IR positioning camera. *(Alternatively, for experts, an original **Wii CAM** can be used, desoldered from a Wii controller, configuring a specific microcontroller pin to generate the clock signal required for its operation).*
* **IR Emitters:** 4x Infrared LEDs. Although standard Wii sensor bars might work at very close distances, using OSRAM SFH 4547 LEDs with 5.6Ω resistors is **HIGHLY recommended**.
* **Primary Input:** At least 1 switch to use as a trigger.

### Highly Recommended Components
Although the lightgun can work with just the trigger, to fully enjoy almost all existing retro lightgun games, it is highly recommended to add:
* **A and B Buttons:** 2 additional switches to handle reloads or secondary actions.

### Optional Modules:
Feel free to integrate the components you prefer for your custom build:

**🔘 Switches (Buttons):**
The firmware natively manages up to 13 additional switches/buttons (besides the trigger), all fully configurable via the OpenFIRE Desktop App (refer to the subsequent pinout images for mappings):
* **C Button:** An additional switch alongside A and B.
* **D-Pad Module:** A 5-way directional navigation switch (Up, Down, Left, Right, Center).
* **System Buttons:** 2 additional switches dedicated to *Start* and *Select*.
* **Pump Switch:** A switch to simulate pump action reloading.
* **Pedal Button:** A switch for the main pedal *(n.b. do not configure this if using the wireless pedal)*.
* **Alt Pedal Button:** A switch for the secondary pedal, useful for games that require it *(n.b. do not configure this if using the wireless pedal)*.

**🕹️ Additional Controls:**
* **Analog Joystick:** A 2-axis analog joystick module.

**💥 Force Feedback, Haptics, and Hardware Switches:**
* **Solenoid (12V-24V):** Any solenoid paired with its respective MOSFET driver board *(requires a separate adjustable 12-24V power supply)*.
  * *Note for Wireless builds:* Alternatively, strictly for 12V solenoids and 100% wireless builds, you can use a high-discharge (minimum 10A) 3.7V Li-ion battery paired with a powerful booster board like the **MP3429** (3.7V -> 12V). Although both 18650 and 21700 formats are supported, the **21700** is highly recommended to ensure acceptable battery life.
  * *Beware of Interference (EMI):* Solenoids can cause USB or radio disconnections if the wiring is too thin. Solenoid power cables should be at least **24AWG**.
* **Temperature Sensor (TMP36):** To be placed in contact with the solenoid to monitor and prevent component overheating during long gaming sessions.
* **Rumble Motor (5V):** Any gamepad vibration motor with a basic driver board.
* **2-way SPDT Switches:** Very useful for directly adjusting (via hardware on/off) the Rumble, Solenoid, or Rapid Fire state *(note: if you do not install these physical switches, these functions can still be adjusted via software from the menu).*

**💡 Lighting and Display:**
* **NeoPixel:** You can use NeoPixel WS2812B modules for dynamic lighting and real-time in-game reactions.
* **RGB LED:** You can use standard 4-pin RGB LEDs for dynamic lighting and real-time in-game reactions.
* **OLED Display:** A small 128x64 I2C-based (2-wire/4-pin) **SSD1306** screen, extremely useful for providing a visual interface for the menu, connection status, and health/ammo counter feedback.

### Resources and Assembly Guides
You can find purchase links for the components and detailed assembly instructions within my hardware project **[PICON-AS](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/)**.

I am also attaching some graphic guides for DIY building and component wiring, originally provided by the OpenFIRE project. *Please note: although the images show connections on a Raspberry Pi Pico (RP2040), the wiring logic is identical and applicable to any configured ESP32-S3 pin.*
* **[OpenFIRE Hardware Guide](assets/lightgun/docs/guide/OpenFIRE-Hardware-Guide_1.2.pdf)**

---

## 📌 Default Board Pinouts

Refer to the following images for the default pinouts of the two recommended boards. 
> **Warning:** Each board supports fully custom layouts. If you decide to solder components to different pins for wiring convenience, you can freely reassign them using the **OpenFIRE Desktop App**.

| ESP32-S3-DevKitC-1 | Waveshare ESP32-S3-PICO | Waveshare ESP32-S3-ZERO |
| :---: | :---: | :---: |
| <img src="assets/lightgun/docs/board_scheme/LIGHTGUN-ESP32S3-Devkit-C.svg" width="100%" alt="Pinout DevKitC-1"> | <img src="assets/lightgun/docs/board_scheme/LIGHTGUN-esp32-s3-pico.svg" width="100%" alt="Pinout S3-PICO"> | <img src="assets/lightgun/docs/board_scheme/LIGHTGUN-esp32-s3-zero.svg" width="100%" alt="Pinout S3-ZERO"> |

---

## 💻 Firmware Installation and Flashing

#### WEB FLASHER (Recommended for all users)
The easiest, fastest, and safest way to install or update the firmware. It does not require installing any drivers or external software: it runs entirely within your browser.
* **Requirements:** PC/Mac with Google Chrome, Microsoft Edge, or Opera.

👉 **[LAUNCH OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=en)**

---

#### *FOR ADVANCED USERS:*
If your browser does not support the Web Flasher, or if you prefer to proceed via command line or external tools, you can download and install the specific files.

Unlike RP2040 microcontrollers (which use `.UF2` file drag-and-drop), the ESP32-S3 requires flashing binary (`.bin`) files via serial communication. 

To make this process as easy as possible, you will find ready-made packages for each supported board on the **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)** page.

### Method 1: Simplified Script Procedure
This is the fastest method and does not require installing additional software. Packages are available for **Windows, Linux, and MacOS**.

1. Go to the **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)** page and download the "Simplified Procedure" ZIP for your board (e.g., `DevKitC-1` or `PICO`).
2. Extract the entire content of the ZIP archive into a folder on your PC.
3. Connect the ESP32-S3 board to your computer via USB cable *(make sure it is a data cable, not just for charging)*.
4. Run the `flash_firmware` script (on Windows it will be a `.bat` file).
5. The script will automatically search for the serial port and guide you through the installation.

> **ℹ️ Update vs. Clean Install (NoFS vs. Full)**
> During the guided procedure for the Lightgun, you will be asked which version to install:
> * **Base Version (NoFS):** Ideal for updates. It only updates the application code, **keeping your calibrations and button mappings intact**.
> * **Complete Version (Full):** To be used for first-time installation. Formats the microcontroller and installs the factory filesystem, **erasing** any previous settings.

### Method 2: Manual Installation
For advanced users who prefer to use GUI tools like **NodeMCU PyFlasher** or the **esptool** command-line utility, individual "merged" `.bin` files ready to be flashed directly to base address `0x0` are also provided on the Release page.

---

### ⚠️ Troubleshooting

* **Flashing won't start (Connecting...):** Some ESP32-S3 boards can be "stubborn" about automatically entering download mode. If you see `Connecting...` repeating during the script without progressing, hold down the small physical **BOOT** (or `B`) button on your ESP32 board until the installation begins.
* **Antivirus False Positive (Windows):** The script uses the original `esptool.exe` from Espressif. Some antivirus software might block it or flag it as a false positive. The file is 100% safe; you may need to add it to your temporary exceptions.
* **Post-Installation Configuration:** Remember that these scripts are *only* for installing the firmware. To configure the lightgun (map pins, buttons, perform IR calibration) you must use the original **[OpenFIRE App](https://github.com/TeamOpenFIRE/OpenFIRE-App)**. You can easily download the most recent version of the App from the **[OpenFIRE ESP32 Tools](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-Tools/?lang=en)** portal.

## 👨‍💻 Technical Information for Developers

If you want to modify the source code, customize low-level mapping, or contribute to the project, the reference development environment for this ESP32 port is **PlatformIO**.

* **Configuration Manual:** We are preparing a technical file dedicated to using and configuring PlatformIO specifically for this project. *(Documentation coming soon)*
* **Compiling the Firmware:** For detailed instructions on how to set up the environment, install the necessary libraries, and compile the firmware from scratch, refer to the developer guide. *(Documentation coming soon)*

## 🚀 Boot Sequence and Connectivity

Upon powering on the lightgun, the firmware executes a precise initialization sequence. Here is what happens step by step:

### 1. Automatic Joystick Calibration
If you have an analog joystick installed, the system detects its center (zero point) as soon as it receives power.
> [!IMPORTANT]
> The procedure takes about two seconds. During this phase, **DO NOT touch the joystick** to ensure proper calibration.

### 2. Connectivity Management (USB vs Wireless)
The system intelligently determines how to communicate with the PC:
* **Wired Connection:** If the USB cable is already connected to the PC at startup, the lightgun immediately enters wired mode, disabling the radio to save power.
* **Wireless Connection (ESP-NOW):** If the USB cable is disconnected, the wireless sequence begins:
  1. The **Dongle** (already connected to the PC) scans the environment, selects the Wi-Fi channel with the least interference for optimal transmission, and starts listening.
  2. The **Lightgun** repeatedly advertises its presence on all channels until a free Dongle responds. *(Note: if you decide to plug in the USB cable during this waiting phase, the system interrupts the search and instantly switches to wired mode).*
  3. Once the Dongle is detected, **Pairing** occurs. From this moment on, the PC will handle the peripheral exactly as if it were connected via cable, with no difference in performance.

### 3. Wireless Pedal Search (Optional)
Immediately after pairing with the Dongle (and provided a *wired* pedal is not already configured directly to the lightgun), the gun opens a **10-second** window during which it searches for a free wireless Pedal on the newly agreed radio channel.
* If it finds a Pedal, it pairs it to its profile. The LEDs on the pedal will physically indicate which Player it has been assigned to.
* If no Pedal is found after 10 seconds, the boot process concludes normally, and you are ready to play (the pedal is entirely optional).

### 4. Fast Reconnection
In the event the lightgun alone is powered off and restarted (for example, due to shutdown from a low battery), the system will prioritize searching for the last Dongle and Pedal it was paired with to ensure a near-instant connection. 
* *Note:* This fast reconnection only occurs if the Dongle and Pedal have remained continuously powered on since the initial pairing. If they have been restarted, they will revert to a "new search" state, and the lightgun will need to perform a full channel scan.

### 5. Connection Status (Visual Feedback)
If your lightgun is equipped with an OLED display, the main interface will show an icon at the top to confirm the working status:
* 🛜 **Wi-Fi Icon:** Connection established via wireless Dongle.
* 🔌 **USB Icon:** Wired connection active.

---

## 📖 Operational Manual and User Instructions

> [!IMPORTANT]
> **Have you finished assembling and flashing the firmware? Great job, but you're not done yet!**
> 
> To properly use your lightgun and fully exploit its potential, it is **crucial** to understand how to interact with the system. The gun features internal menus, button combinations, and specific calibration procedures that you need to know.

In the **Operational Manual**, you will find all the essential information on:

* 🎯 **Calibration Procedure:** How to perform the on-screen calibration to ensure perfect line-of-sight aiming.
* 🎮 **Controls and Shortcuts:** What the default button functions are and how to access "Pause Mode".
* 💾 **Profile Management:** How to switch between profiles and save your configurations to the gun's internal memory.
* ⚙️ **On-the-Fly Adjustments:** How to turn the Rumble and Solenoid on/off directly from the gun and adjust the IR camera sensitivity.

👉 **[CLICK HERE TO READ THE FULL OPERATIONAL MANUAL](Lightgun_Book_EN)**
