# Dongle Firmware (ESP32-S3)

The dongle lets you play without cables: plug it into a USB port of the PC and the lightgun connects to it through the ESP-NOW wireless protocol of the ESP32. It runs on an ESP32-S3 board and works together with the OpenFIRE ESP32 lightgun firmware.
The code is structured to automatically detect lightguns and configure itself autonomously.
The transmission between the lightgun and the dongle is bidirectional, allowing the lightgun to be used as if it were directly connected to the PC via USB.
The PC detects no difference between a direct connection via USB and a wireless connection via the dongle.

## Supported Hardware and Wiring

To build the Dongle receiver, you can choose two paths: use a pre-assembled "stick" (the fastest and recommended choice) or build the receiver yourself starting from a standard development board.

### 1. "Plug & Play" Solutions (No soldering)

These boards are designed with a USB connector integrated directly into the PCB or feature a ready-to-use male USB port. They do not require any soldering or additional hardware wiring.

* **LILYGO T-Dongle-S3:** Excellent choice. It is compact, features a plastic shell, and has a small built-in color LCD display that the firmware uses to show the connection status and the project logo.
* **ESP32-S3 Pocket Dongle S3:** Another excellent pre-assembled alternative, also equipped with a screen and immediately ready to be connected to the PC or USB hub.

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
If you prefer to use a standard development board or want to integrate the receiver into your custom case, you can use boards like the **Waveshare ESP32-S3-PICO**, the ultra-compact **Waveshare ESP32-S3-ZERO**, or the classic **ESP32-S3-DevKitC-1**.

Being generic boards, **you will need to use a USB cable to connect the board to the PC** (the same one you will use to program them) for data communication (USB OTG) / power supply.

**Antenna:** keep a small clear area around the board's antenna (the printed antenna at the end of the ESP32-S3 module). Do not route wires over it or right next to it, and do not cover it with metal parts: wires touching the antenna greatly reduce the wireless range and reliability.

| Optional Component | Image |
| :--- | :---: |
| For displaying information, you can use a **160x80 IPS LCD Color Display - 0.96 inches - ST7735**. | <img src="assets/dongle/docs/img/IPS_0_96_pollici_TFT_display_LCD_ST7735_80x160.png" width="160" alt="ST7735 0.96 inch Display"> |

> [!NOTE]
> **Connecting a display is not mandatory, but it is highly recommended as it allows you to view useful information such as the assigned player, the name of the connected lightgun, network status, etc.**

Here are the pinouts of the various boards for use as a Dongle receiver:

| Waveshare ESP32-S3-PICO | Waveshare ESP32-S3-ZERO | ESP32-S3-DevKitC-1 |
| :---: | :---: | :---: |
| <img src="assets/dongle/docs/board_scheme/DONGLE-esp32-s3-pico.svg" width="100%" alt="PICO Dongle Pinout"> | <img src="assets/dongle/docs/board_scheme/DONGLE-esp32-s3-zero.svg" width="100%" alt="ZERO Dongle Pinout"> | <img src="assets/dongle/docs/board_scheme/DONGLE-ESP32S3-Devkit-C.svg" width="100%" alt="DevKitC Dongle Pinout"> |

<br>

<p align="center">
  <b>Practical wiring example on a Breadboard (Waveshare ESP32-S3-PICO):</b><br><br>
  <img src="assets/dongle/docs/img/dongle_PICO_bb.png" width="80%" alt="Breadboard wiring scheme for PICO Dongle">
</p>

---

## Firmware Installation and Flashing

Choose **Dongle**, your exact board and its flash/PSRAM variant in the Web Flasher. Use firmware from the same release as the lightgun (7.0.0). Flash this device through its own USB port; the lightgun’s Trigger + A / B startup shortcuts do not apply to this board. Use its physical BOOT/RESET controls if download mode is needed.

#### WEB FLASHER (Recommended for all users)
The easiest, fastest, and safest way to install or update the firmware. It does not require installing any drivers or external software: it runs entirely within your browser.
* **Requirements:** PC/Mac with Google Chrome, Microsoft Edge, or Opera.

**[LAUNCH OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=en)**

---

#### *FOR ADVANCED USERS:*
If your browser does not support the Web Flasher, or if you prefer to proceed via command line or external tools, you can download and install the specific files.

The firmware loading process (flashing) is identical to the one for the Lightgun. 

### Simplified Procedure with Script
This is the fastest method and does not require the installation of additional software on the computer.

1. Go to the **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)** page.
2. Download the "Simplified Procedure" ZIP for your specific receiver model and operating system (e.g., `OpenFIRE-DONGLE-LILYGO_T_DONGLE_S3-windows-64bit.zip`). 
   > *Warning: make sure to choose the exact file for your board.*
3. Extract the entire content of the ZIP archive into a folder on your PC.
4. Connect the device to the PC via USB port.
5. Run the `flash_firmware` script (on Windows it will be the `.bat` file) and follow the on-screen instructions.

### Troubleshooting
* **Flashing won't start (Connecting...):** Some boards and USB dongles can be reluctant to automatically enter download mode. If the script gets stuck repeating the word `Connecting...`, press and hold the small physical **BOOT** (or `B`) button on the device until the installation begins.
* **Antivirus False Positive (Windows):** The script uses the original `esptool.exe` utility by Espressif. Some antivirus software might block it or flag it as a false positive. The file is 100% safe; you may need to temporarily add it to your exceptions.
* **Manual Installation:** For advanced users, individual `.bin` files are also provided on the Release page to be flashed manually using graphical tools like NodeMCU PyFlasher.

---

## Boot and Synchronization Sequence (Pairing)

**Configuration in 7.0.0:** after pairing, open the [WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en) in Chrome or Edge on a computer and select the dongle’s serial port to configure the lightgun wirelessly. The settings belong to the lightgun; this is not a firmware update through the dongle. Close other applications using the same port before connecting.

The Dongle has been programmed to operate completely invisibly to the user. There are no buttons to press to start the search: it does everything by itself.

Here is what happens when you plug it into the PC's USB port:

1. **Environmental Scanning (Smart Channel Selection):** As soon as it's powered, the Dongle silently analyzes the surrounding radio spectrum. It automatically selects the Wi-Fi channel with the least interference to ensure the most stable connection possible (the process takes about 15 seconds; if a display is present, you will see the various phases indicated on screen).
2. **Listening Mode:** Once the channel is chosen, the Dongle switches to listening mode, waiting for a Lightgun to transmit its presence *(if your dongle has a display, you will see a search or wait icon)*.
3. **Pairing:** When you turn on the Lightgun in wireless mode, it sends a signal to advertise its presence in order to connect to a free dongle. The Dongle detects it and the two devices "lock" exclusively.
4. **Operation:** From this moment on, the Dongle will begin translating the incoming ESP-NOW packets from the gun into standard HID commands (Mouse, Keyboard, Gamepad), also managing bidirectional serial port communication. The PC will handle the device exactly as if it were a normal wired controller.
5. **Fast Reconnection:** If for some reason you turn off the gun, but leave the Dongle (already paired) regularly plugged in and powered on the PC, as soon as you turn the lightgun back on, the reconnection will be instantaneous.

> [!TIP]
> **Recommended power-on order:** 1) plug the Dongle into the PC and wait about 15 seconds, until it is listening; 2) switch on the wireless pedal, if you use one; 3) switch on the Lightgun, without its USB cable connected to the computer. With more guns (up to four), use one Dongle for each gun: see [several guns](Lightgun_Book_EN#change-usb-id-for-multiple-guns).

> [!IMPORTANT]
> **Dongle Restart and New Pairing**
> Every time you unplug and replug the Dongle from the PC, it resets its memory and restarts the entire sequence from Step 1, becoming ready to connect to another lightgun (or the same one, but through a complete pairing procedure).
> *Consequently, if the Dongle is restarted, you must necessarily **turn off and on your Lightgun as well** to force it to transmit the initial connection signal again.*
