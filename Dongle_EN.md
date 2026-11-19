# Dongle Firmware (ESP32-S3)

The dongle is what lets you play without cables. Plug it into a USB port of the computer, switch on the gun, and the two find each other by themselves over the ESP32's ESP-NOW radio. Data flows both ways, force feedback and configuration included, so the computer sees exactly the same gun as with the USB cable: same devices, same 209 Hz update rate, no drivers.

## Supported Hardware and Wiring

There are two ways to get a dongle: a ready-made USB stick (the quickest, recommended choice) or a standard development board wired by you.

### 1. "Plug & Play" Solutions (No soldering)

These sticks have a USB connector on the board itself: install the firmware and plug them in. No soldering, no wiring.

* **LILYGO T-Dongle-S3:** an excellent choice. Compact, in a plastic case, with a small colour display that shows the connection status and the project logo.
* **ESP32-S3 Pocket Dongle S3:** another excellent ready-made option, also with a display, ready to plug into the computer or a USB hub.

<table width="100%">
  <tr>
    <th width="33%" align="center">LILYGO T-Dongle-S3</th>
    <th width="33%" align="center">ESP32-S3 Pocket Dongle S3</th>
    <th width="33%" align="center">Installation Example</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/dongle/docs/board_scheme/LILYGO-T-Dongle-S3-ESP32-S3.svg" width="100%" alt="LILYGO T-Dongle-S3"></td>
    <td align="center"><img src="assets/dongle/docs/board_scheme/esp32-s3-pocket-dongle-s3.svg" width="100%" alt="Pocket Dongle S3"></td>
    <td align="center"><img src="assets/dongle/docs/img/dongle_on_PC.jpg" width="100%" alt="Dongle on PC example"></td>
  </tr>
</table>

### 2. "Do-It-Yourself" Solution (Wiring on standard development boards)
To use a standard board, or to fit the receiver in a case of your own, you can use the **Waveshare ESP32-S3-PICO**, the very small **Waveshare ESP32-S3-ZERO** or the classic **ESP32-S3-DevKitC-1**.

These boards connect to the computer with a USB cable, the same one used to program them, which carries both power and data (USB OTG port).

**Antenna:** keep a small clear area around the board's antenna (the printed antenna at the end of the ESP32-S3 module). Do not route wires over it or right next to it, and do not cover it with metal: wires touching the antenna greatly reduce the wireless range and reliability.

| Optional Component | Image |
| :--- | :---: |
| To show information, you can add a **160x80 IPS colour LCD - 0.96 inches - ST7735**. | <img src="assets/dongle/docs/img/IPS_0_96_pollici_TFT_display_LCD_ST7735_80x160.png" width="160" alt="ST7735 0.96 inch Display"> |

> [!NOTE]
> **The display is optional but highly recommended: it shows the assigned player, the name of the connected gun and the connection status at a glance.**

Pinouts of the supported boards for use as a dongle:

| Waveshare ESP32-S3-PICO | Waveshare ESP32-S3-ZERO | ESP32-S3-DevKitC-1 |
| :---: | :---: | :---: |
| <img src="assets/dongle/docs/board_scheme/DONGLE-esp32-s3-pico.svg" width="100%" alt="PICO Dongle Pinout"> | <img src="assets/dongle/docs/board_scheme/DONGLE-esp32-s3-zero.svg" width="100%" alt="ZERO Dongle Pinout"> | <img src="assets/dongle/docs/board_scheme/DONGLE-ESP32S3-Devkit-C.svg" width="100%" alt="DevKitC Dongle Pinout"> |

<a id="zero-display-pins"></a>

> [!IMPORTANT]
> **Waveshare ESP32-S3-ZERO with display, from 7.1.2:** the display pins have changed. SCL goes to GPIO 1, SDA to GPIO 2, RES to GPIO 3, DC to GPIO 4, CS to GPIO 5 and BLK to GPIO 6; VCC and GND do not change. If your dongle was wired for 7.1.1 or earlier (SDA GPIO 4, SCL GPIO 5, CS GPIO 6, DC GPIO 7, RES GPIO 8, BLK GPIO 9), move the wires as in the diagram above before updating, otherwise the display stays blank. Without a display nothing changes.

<br>

<p align="center">
  <b>Wiring example on a breadboard (Waveshare ESP32-S3-PICO):</b><br><br>
  <img src="assets/dongle/docs/img/dongle_PICO_bb.png" width="80%" alt="Breadboard wiring scheme for PICO Dongle">
</p>

---

## Firmware Installation and Flashing

In the Web Flasher choose **Dongle**, your exact board and its flash/PSRAM variant. Use firmware from the same release as the gun (7.1.2). The dongle is programmed through its own USB port; the gun's Trigger + A and B startup shortcuts do not apply to it, so if it does not enter update mode by itself, use its BOOT/RESET buttons.

#### WEB FLASHER (Recommended for all users)
The recommended way to install or update the firmware. Nothing to install: it runs in your browser.
* **Requirements:** a computer with Google Chrome, Microsoft Edge or Opera.

**[LAUNCH OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=en)**

---

#### *FOR ADVANCED USERS:*
If your browser does not support the Web Flasher, or you prefer the command line, you can install the firmware files yourself, exactly as for the gun.

### Simplified Procedure with Script
The fastest way, with nothing else to install on the computer.

1. Go to the **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)** page.
2. Download the "Simplified Procedure" ZIP for your receiver and operating system (e.g. `OpenFIRE-DONGLE-LILYGO_T_DONGLE_S3-windows-64bit.zip`).
   > *Make sure you choose the file of your exact board.*
3. Extract the whole ZIP into a folder on your computer.
4. Plug the dongle into the computer.
5. Run the `flash_firmware` script (`.bat` on Windows, `.sh` on Linux and macOS) and follow the instructions on screen.

### Troubleshooting
* **The installation does not start (`Connecting...`):** some boards and sticks do not enter update mode by themselves. If the script keeps repeating `Connecting...`, hold the small **BOOT** (or `B`) button on the device until the installation starts.
* **Antivirus false positive (Windows):** the script uses Espressif's original `esptool.exe`, which some antivirus programs may block or flag. Download the package from the official Releases page and check its origin before allowing it to run; do not disable your antivirus globally.
* **Manual installation:** the single `.bin` file of each board is also on the Releases page, for esptool or graphical tools such as NodeMCU PyFlasher (address `0x0`).

---

## Boot and Synchronization Sequence (Pairing)

**Configuring the gun through the dongle:** once the gun is paired, open the [WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en) in Chrome or Edge on a computer and choose the dongle's serial port: you configure the gun wirelessly, as if it were connected by cable. The firmware, however, is always installed through each device's own USB port. Close other programs using the same port first.

The dongle needs no buttons and no setup: it does everything by itself. When you plug it into the computer:

1. **Channel selection:** the dongle checks the radio channels around it and picks the one with the least interference (about 17 seconds; with a display you can follow the phases on screen).
2. **Waiting:** it then waits for a gun *(with a display you see a search or wait icon)*.
3. **Pairing:** when you switch on the gun without its USB cable, it announces itself; the first free dongle answers and the two pair exclusively.
4. **Play:** from now on the dongle turns the gun's data into standard mouse, keyboard and gamepad inputs, and carries the serial port too. The computer handles the gun exactly like a wired controller.
5. **Fast reconnection:** if you switch the gun off while the dongle stays plugged in, it reconnects almost instantly when you switch it back on.

> [!TIP]
> **Recommended order:** 1) plug in the dongle and wait about 20 seconds, until it is waiting for a gun; 2) switch on the wireless pedal, if you use one; 3) switch on the gun, without its USB cable connected to the computer. With more guns (up to four), use one dongle per gun: see [several guns](Lightgun_Book_EN#multiple-guns-and-multiplayer).

> [!IMPORTANT]
> **Dongle restart and new pairing**
>
> Every time the dongle is unplugged and plugged in again, it starts over from step 1, ready to pair with any gun (the same one too, with a new pairing).
> *After restarting the dongle, **switch off the gun and the wireless pedal, if used**. Wait until the dongle is ready to pair, then **switch on the pedal first and the gun afterwards**. The dongle may have selected a different radio channel, so the pedal must also start a new pairing.*
