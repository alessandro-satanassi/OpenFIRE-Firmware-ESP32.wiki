# Lightgun Firmware (ESP32-S3)

Everything you need to build the lightgun and install its firmware: the parts, how to wire them, which board to choose and what happens when you switch it on. Once it is built, the [operational manual](Lightgun_Book_EN) takes you through configuration, calibration and play.

---

## Hardware Requirements

A working gun needs very little: a board, a camera, four IR emitters and a trigger. From there you can add buttons, recoil, rumble, lights and a display, up to a complete arcade gun.

The picture below shows the reference build (from the PICON-AS project), with the essential parts and the optional modules supported by the firmware.

<p align="center">
  <img src="assets/lightgun/docs/img/picon_AS_opzioni_refactory.png" alt="Lightgun Hardware Architecture Reference" width="100%">
</p>

### Mandatory Components (Essentials)
To aim and shoot you need:

* **Microcontroller:** an **ESP32-S3** board. Recommended and tested boards:
  * *ESP32-S3-WROOM1-DevKitC-1*
  * *Waveshare ESP32-S3-PICO*
  * *Waveshare ESP32-S3-ZERO (Mini)*
  * **Antenna:** keep a small clear area around the board's antenna (the printed antenna at the end of the ESP32-S3 module). Do not route wires over it or right next to it, and do not cover it with metal: wires touching the antenna greatly reduce the wireless range and reliability.
* **Optical Sensor:** a **DFRobot SEN0158 / Wii Cam**, a **PixArt PAJ7025R2** or a **PixArt PAJ7025R3** (wide-angle lens). The same firmware works with all three: select yours in **Gun Settings → CAMERA Model** (after enabling **Unlock CAMERA Modification**), assign its pins in **Board Layout**, then save. Calibrate again after changing the camera or lens.
  * DFRobot / Wii Cam connects over **I2C** (**Camera SDA**, **Camera SCL**). A bare Wii camera, without the DFRobot board, also needs a clock signal: the gun generates it on the pin you assign to **Wii Cam Clock**.
  * PAJ7025R2 / R3 connect over **SPI** (**Camera SPI MISO**, **MOSI**, **SCK** and **CS**), besides power and ground; follow the wiring and supply of your camera module.
  * **Which one to choose?** The DFRobot SEN0158 is no longer made; a Wii camera can take its place, with the same **DFRobot SEN0158 / WiiCam** setting (the default after a clean installation). The PixArt PAJ7025R2 and R3 are the newer, high-performance cameras: they need SPI wiring and 850 nm emitters, and they also measure the brightness of each IR point, shown in the WebApp IR test. The R3's wide-angle lens suits playing close to the screen, though by itself it does not give more accuracy or range. Purchase links and wiring for the supported cameras are on the [PICON-AS site](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/) (currently in Italian).
* **IR Emitters:** 4 infrared LEDs, **940 nm for DFRobot / Wii Cam** and **850 nm for PixArt PAJ7025R2 / R3**. Wii sensor bars suit the DFRobot/Wii camera only. Give your LEDs a suitable supply and current limiting. Example: the OSRAM SFH 4547 (940 nm) suits DFRobot/Wii, not the PixArt cameras.
* **Primary Input:** at least 1 switch, used as the trigger.

### Highly Recommended Components
The gun works with the trigger alone, but most lightgun games also need:
* **A and B Buttons:** 2 more switches, for reloading and secondary actions.

### Optional Modules:
Add whatever your build needs:

**Switches (Buttons):**
Besides the trigger, the firmware handles up to 13 buttons, all assignable in the OpenFIRE ESP32 WebApp (see the pinout pictures below for the defaults); normally closed (**NC**) buttons and pedals work too:
* **C Button:** one more button alongside A and B.
* **D-Pad Module:** a 5-way navigation switch (Up, Down, Left, Right, and Centre, used as the Home button that enters pause mode).
* **System Buttons:** 2 buttons for *Start* and *Select*.
* **Pump Switch:** a switch for pump-action reloading.
* **Pedal Button:** a switch for the main pedal *(do not map it if you use the wireless pedal)*.
* **Alt Pedal Button:** a switch for a second pedal, for games that use one *(do not map it if you use the wireless pedal)*.

**Additional Controls:**
* **Analog Joystick:** a 2-axis analog joystick module.

**Force Feedback, Haptics, and Hardware Switches:**
* **Solenoid (12V-24V):** any solenoid with its MOSFET driver board *(needs a separate, adjustable 12-24V power supply)*.
  * *For fully wireless builds:* with 12V solenoids only, you can use a high-discharge (at least 10A) 3.7V Li-ion battery with a powerful booster board such as the **MP3429** (3.7V -> 12V). Both 18650 and 21700 cells work, but a **21700** is strongly recommended for a reasonable battery life.
  * *Beware of interference (EMI):* solenoids can cause USB or radio disconnections if the wiring is too thin. Use solenoid power wires of at least **24 AWG**.
* **Temperature Sensor (TMP36):** placed against the solenoid, it protects it from overheating during long sessions.
  * *Wiring tip:* give the sensor its own ground (GND) wire straight to a GND pin of the board, not shared with the camera or other modules. Current flowing through a shared ground wire makes the sensor read too high (for example about 90 °C instead of 20 °C). A 0.1 µF capacitor between its VCC and GND pins, close to the sensor, makes the reading steadier.
* **Rumble Motor (5V):** any gamepad vibration motor with a basic driver board.
* **2-way SPDT Switches:** to turn Rumble, Solenoid or Rapid Fire on and off with a physical switch. Wire each switch between its pin and GND, then assign the pin (**Rumble Switch**, **Solenoid Switch** or **Autofire Switch**) in **Board Layout**: closed is on, open is off, and the switch has priority over the pause menu. Without switches, rumble and solenoid are controlled from the pause menu. A normally closed switch can be used too: tick **NC** next to its pin (see [Normally closed (NC) inputs](Lightgun_Book_EN#normally-closed-nc-inputs)). The WebApp's **Gun Tests** tab shows whether each switch is on.

**Lighting and Display:**
* **NeoPixel:** WS2812B NeoPixel modules for lighting that reacts to the game in real time.
* **RGB LED:** standard 4-pin RGB LEDs, for the same purpose.
* **OLED Display:** a small 128x64 **SSD1306** I2C screen (4 pins) for the menus, the connection status and the life/ammo counters, and to guide you through calibration. It is disabled by default: enable it in the WebApp (**Gun Settings → I2C Peripherals**), as explained in the [manual](Lightgun_Book_EN#camera-display-and-startup-settings).

**Video Scope:**
* **OpenFIRE Scope:** a round display mounted on the gun as a sight, which shows the game magnified around where you aim, with video sent from the PC through a Scope Dongle and the OpenFIRE Scope Daemon. It needs **4 wires**: 5V, GND and two free pins of the gun for the data. Assign the two pins to **Scope UART TX** and **Scope UART RX** in **Board Layout** ([how to set it up](Lightgun_Book_EN#video-scope), [scope guide](Scope_EN)).

### Resources and Assembly Guides
Purchase links for the components and step-by-step assembly instructions are in my hardware project **[PICON-AS](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/)**.

The OpenFIRE project's illustrated guide to wiring the components is also included. *The pictures show a Raspberry Pi Pico (RP2040), but the wiring is the same on any ESP32-S3 pin you assign.*
* **[OpenFIRE Hardware Guide](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/lightgun/docs/guide/OpenFIRE-Hardware-Guide_1.3.pdf)**

---

## Default Board Pinouts

The pictures below show the default pin assignment of each board.
> **Note:** the functions of the available pins can be reassigned. If it is easier to solder a component to another suitable pin, change it in the **Board Layout** tab of the **OpenFIRE ESP32 WebApp**; leave pins reserved for USB, startup or other board functions alone.
> * **SPI Cameras and OLED on compact boards:** the ESP32-S3-DevKitC-1 includes default pins for both I2C and SPI cameras (PAJ7025 R2/R3). On the Waveshare ESP32-S3-PICO and Waveshare ESP32-S3-ZERO, only the I2C camera pins are mapped by default; if you use a PixArt PAJ7025 R2/R3 SPI camera—or an OLED display on the ZERO—tick **Use Custom Pins** in **Board Layout** and assign them to free pins.
> * You can also save your layout to a file and load it again later (see [Saving the pin layout to a file](Lightgun_Book_EN#saving-the-pin-layout-to-a-file)).

| ESP32-S3-DevKitC-1 | Waveshare ESP32-S3-PICO | Waveshare ESP32-S3-ZERO |
| :---: | :---: | :---: |
| <img src="assets/lightgun/docs/board_scheme/LIGHTGUN-ESP32S3-Devkit-C.svg" width="100%" alt="Pinout DevKitC-1"> | <img src="assets/lightgun/docs/board_scheme/LIGHTGUN-esp32-s3-pico.svg" width="100%" alt="Pinout S3-PICO"> | <img src="assets/lightgun/docs/board_scheme/LIGHTGUN-esp32-s3-zero.svg" width="100%" alt="Pinout S3-ZERO"> |

---

## Firmware Installation and Flashing

#### WEB FLASHER (Recommended for all users)
The recommended way to install or update the firmware. Nothing to install: it runs in your browser.
* **Requirements:** a computer with Google Chrome, Microsoft Edge or Opera. On boards with two USB ports (such as the *ESP32-S3-DevKitC-1*), connect to the **USB OTG** port (labelled **USB**, in front of the RGB LED) using a USB data cable.

**[LAUNCH OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=en)**

Choose **Lightgun**, your board and its exact variant, then **Base Update** to keep your settings or **Clean Install** to erase everything (recommended for a new board, or when the board ran other firmware before).

<a id="board-variant"></a>

> **Which board variant do I have?** Choose the exact board and variant, for example **DevKitC-1 N16R8** or **N8R2**, **Waveshare ZERO N8R8** or **N4R2**. The code is printed on the metal shield of the module or on the chip (for example *ESP32-S3-WROOM-1-N16R8*, or *ESP32-S3FH4R2* on a Waveshare ZERO) and is given in the seller's description: the number after **N** (or **H**) is the flash size in MB, the one after **R** the PSRAM size in MB. If the board does not start, or keeps restarting after the installation, install again choosing the correct variant, using the board's BOOT/RESET buttons if needed.

---

#### *FOR ADVANCED USERS:*
If your browser does not support the Web Flasher, or you prefer the command line, you can install the firmware files yourself. The ESP32-S3 is programmed with binary (`.bin`) files over its USB port; ready-made packages for every supported board are on the **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)** page.

### Method 1: Simplified Script Procedure
The fastest way, with nothing else to install. Packages are available for **Windows, Linux and macOS**.

1. On the **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)** page, download the "Simplified Procedure" ZIP for your board and operating system (e.g. `OpenFIRE-LIGHTGUN-ESP32_S3_WROOM1_DevKitC_1_N16R8-windows-64bit.zip`).
2. Extract the whole ZIP into a folder on your computer.
3. Connect the board with a USB cable *(a data cable, not a charge-only one; on dual-port boards such as DevKitC-1, use the **USB OTG** port labelled **USB**)*.
4. Run the `flash_firmware` script (`.bat` on Windows, `.sh` on Linux and macOS).
5. The script finds the serial port by itself and guides you through the installation.

> **Normal update or clean installation**
>
> There is **one file per board**, whatever the camera.
> * **Normal update:** writes the firmware and keeps the saved settings and calibrations. Press **Enter** in the script.
> * **Clean installation:** erases the whole flash, then writes the **same firmware**. Type **1** in the script. **All settings and calibrations are deleted**; defaults are created at the first start.
>
> Before a clean installation, note your settings: afterwards, configure and calibrate the gun again.

### Method 2: Manual Installation
With **esptool** or a graphical tool such as **NodeMCU PyFlasher**, write the single `.bin` file from the Releases page at address `0x0`. For a clean installation with esptool 5.x add `--erase-all` to `write-flash`; leave it out for a normal update. Installation always goes through the board's USB port, not over Wi-Fi or the wireless dongle.

---

### Troubleshooting

* **Entering update mode:** on a gun that already runs this firmware, hold **Trigger + A while switching on, for about 2 seconds**; the OLED, if fitted, shows **Ready for firmware update**. Connect the gun's own USB OTG port, not the dongle. If the gun is running normally, the Web Flasher can also restart it into update mode by itself: the port disappears and comes back, so wait, start again and select the new port. For a first installation, older firmware or a recovery, use the board's **BOOT/RESET** buttons. The board's BOOT button is not the gun's B button.
* **Antivirus false positive (Windows):** the script uses Espressif's original `esptool.exe`, which some antivirus programs may block or flag. Download the package from the official Releases page and check its origin before allowing it to run; do not disable your antivirus globally.
* **After the installation:** open the **[OpenFIRE ESP32 WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en)**, or use the offline WebApp described below.

<a id="manual-update-mode"></a>

**BOOT/RESET, for a first installation or recovery:** on an ESP32-S3 board fitted with both buttons, hold **BOOT**, press and release **RESET** (sometimes labelled **EN**), then release **BOOT**. Choose the port that appears and install the firmware. This is the [manual download-mode procedure](https://docs.espressif.com/projects/esptool/en/latest/esp32s3/advanced-topics/boot-mode-selection.html#manual-bootloader) described by Espressif; if your board has different buttons, follow its own instructions. After installation, reset or switch the board off and on again without holding BOOT.

## Configuration with the WebApp

* **Online:** open the [WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en) in Chrome or Edge on a computer, then select the lightgun or its paired dongle.
* **Offline:** switch on the gun holding **B** for about 2 seconds. Join **OpenFIRE_Config**, accept the network without Internet, then open **http://openfire.local** or **http://192.168.4.1** in your normal browser. With a USB data cable you can instead open **http://192.168.7.1**, if the computer supports USB networking (NCM).
* **Save and restart:** save, close the WebApp, then restart the gun without holding any buttons to return to normal play. While the offline WebApp is running, serial programs such as MAMEHOOKER cannot use the gun's USB port.

The [operational manual](Lightgun_Book_EN#configuration-with-the-webapp) explains every step, the camera choice, the startup buttons and the limits of each connection.

## Boot Sequence and Connectivity

Here is what the gun does at a normal start, without any button combination:

### 1. Automatic Joystick Calibration
If an analog joystick is fitted, the gun reads its centre position as soon as it is powered.
> [!IMPORTANT]
> This takes about two seconds: **do not touch the joystick** meanwhile.

### 2. Connectivity Management (USB vs Wireless)
The gun chooses how to talk to the computer by itself:
* **USB cable:** if the cable is connected to the computer at startup, the gun plays wired and switches the radio off to save power. (The B startup mode turns on the configuration network instead.)
* **Wireless (ESP-NOW):** without the cable, the wireless sequence starts:
  1. The **dongle**, already plugged into the computer, picks the radio channel with the least interference and waits.
  2. The **gun** announces itself on every channel until a free dongle answers. *(If you plug in the USB cable meanwhile, the gun stops searching and plays wired.)*
  3. The two **pair**. From now on the computer sees the gun exactly as if it were connected by cable, with the same performance.

### 3. Wireless Pedal Search (Optional)
Right after pairing with the dongle (with **Wireless pedal** enabled in Gun Settings and no wired pedal pin assigned), the gun looks for a free wireless pedal for **10 seconds**.
* If it finds one, they pair, and the pedal LEDs show the player number.
* If you do not use a wireless pedal, disable **Wireless pedal** and save, to skip the search.
* The pedal is searched only when the gun plays through the dongle; with the gun connected by USB cable, use a wired pedal.
* If no pedal answers within 10 seconds, the start completes normally and you are ready to play.

### 4. Fast Reconnection
If only the gun is switched off and on again (for example when the battery runs low), it first looks for the dongle and pedal it was paired with, and reconnects almost instantly.
* *Note:* this works only if the dongle and the pedal stayed on in the meantime. After restarting the dongle, restart the wireless pedal too, if used, and then the gun: the dongle may have selected a different radio channel. If you restart only the pedal, restart the gun too.

### 5. Connection Status (Visual Feedback)
With an OLED display, an icon at the top shows the connection:
* **Wi-Fi icon:** connected through the wireless dongle.
* **USB icon:** connected by cable.

### 6. Wireless Power Saving
When the gun runs on battery and plays through the dongle, it goes into standby after a period of inactivity, for example when you put it down: **15 minutes** by default, or the time chosen in the WebApp under **Gun Settings → Input / Output → Wireless power saving, standby after:** (**Disabled**, 5, 15, 30 or 60 minutes).
* In standby the radio and the OLED display are off, and the board's LED blinks faintly amber every 3 seconds.
* **Pull the trigger** to resume: the gun reconnects to the same dongle and this pull is not sent as a shot.
* If the dongle no longer answers (for example the computer was switched off), the gun restarts as at power-on.
* **Transmit power:** with **View > Show Unsafe Settings**, **Gun Settings → Input / Output → Wireless transmit power:** sets the power with which the gun transmits to the dongle and the pedal, from 2 to 20 dBm (default **16.5 dBm**). Lower saves battery but reduces the range. It takes effect at the next start.
* **Video scope:** if fitted, it switches off its display and radio with the gun and wakes up with it.
* Details in the [operating manual](Lightgun_Book_EN#camera-display-and-startup-settings).

---

## Operational Manual and User Instructions

> [!IMPORTANT]
> **Gun built and firmware installed? Great job, you are almost there!**
>
> The gun has a pause menu, button combinations and a calibration procedure worth knowing before your first game.

The **Operational Manual** explains:

* **Calibration:** how to calibrate so the pointer lands exactly where you aim.
* **Controls and shortcuts:** the default buttons and how to enter pause mode.
* **Profiles:** how to switch profiles and save your settings in the gun.
* **Adjustments on the fly:** switching rumble and solenoid on and off, and adjusting the IR camera sensitivity, straight from the gun.

**[CLICK HERE TO READ THE FULL OPERATIONAL MANUAL](Lightgun_Book_EN)**

---

## Technical Information for Developers

This guide is for people who build and use the gun. To modify the firmware or contribute to the project, see the [build guide](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/lightgun/docs/COMPILING.md): the firmware is built with **PlatformIO**, using the configuration included in this repository.
