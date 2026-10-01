# Pedal Firmware (ESP32-S3)

The wireless pedal is designed for arcade "cover shooter" games, such as the *Time Crisis* series, where the pedal is used to take cover and to come back out and shoot. 
Operating in a completely wireless mode, it allows the user to position it freely on the floor, eliminating any annoying physical constraints with the PC or the gun. To meet the strict responsiveness requirements imposed by arcade games, the pedal leverages the power of the ESP-NOW protocol, guaranteeing ultra-low latency. 
The system is totally "Plug & Play" and does not require any additional management software: the Lightgun instantly receives the wireless signal from the pedal and translates it into a standard input, exactly as if it were physically connected via cable.

## Supported Hardware and Wiring

To build the Wireless Pedal, you will need to wire the components to a standard development board. You can use boards like the ultra-compact **Waveshare ESP32-S3-ZERO** (highly recommended due to space constraints inside the pedal chassis), the **Waveshare ESP32-S3-PICO**, or the classic **ESP32-S3-DevKitC-1**.

**Antenna:** keep a small clear area around the board's antenna (the printed antenna at the end of the ESP32-S3 module). Do not route wires over it or right next to it, and do not cover it with metal parts: wires touching the antenna greatly reduce the wireless range and reliability.

### Pedal Components

The firmware manages up to two physical pedals and provides visual feedback via 4 LEDs.

| Component | Type | Description |
| :--- | :---: | :--- |
| **Pedal 1 (Main)** | **Mandatory** | The microswitch or physical pedal button. Without this input, the device has no utility. |
| **Pedal 2 (Secondary)** | *Optional* | A second input for dual-pedal configurations (e.g., for specific arcade titles or extra functions). |
| **4x Status LEDs** | *Optional* | Four standard LEDs to display boot status, searching, and successful connection. |

> [!NOTE]
> **The LEDs and the second pedal are not mandatory for basic operation.** If you decide to omit them, make sure to leave the corresponding contacts disconnected. 

Here are the graphical pinouts of the various boards for use as a Pedal:

| Waveshare ESP32-S3-PICO | Waveshare ESP32-S3-ZERO | ESP32-S3-DevKitC-1 |
| :---: | :---: | :---: |
| <img src="assets/pedal/docs/board_scheme/PEDAL-esp32-s3-pico.svg" width="100%" alt="Pedal PICO Pinout"> | <img src="assets/pedal/docs/board_scheme/PEDAL-esp32-s3-zero.svg" width="100%" alt="Pedal ZERO Pinout"> | <img src="assets/pedal/docs/board_scheme/PEDAL-ESP32S3-Devkit-C.svg" width="100%" alt="Pedal DevKitC Pinout"> |

<br>

<p align="center">
  <b>Practical wiring example on a Breadboard (Waveshare ESP32-S3-ZERO):</b><br><br>
  <img src="assets/pedal/docs/img/pedal_bb.png" width="80%" alt="Breadboard wiring scheme for Pedal ZERO">
</p>

---

## Firmware Installation and Flashing

Choose **Pedal**, your exact board and its flash/PSRAM variant in the Web Flasher. Use firmware from the same release as the lightgun (7.0.0). Flash this device through its own USB port; the lightgun’s Trigger + A / B startup shortcuts do not apply to this board. Use its physical BOOT/RESET controls if download mode is needed.

#### WEB FLASHER (Recommended for all users)
The easiest, fastest, and safest way to install or update the firmware. It does not require installing any drivers or external software: it runs entirely within your browser.
* **Requirements:** PC/Mac with Google Chrome, Microsoft Edge, or Opera.

**[LAUNCH OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=en)**

---

#### *FOR ADVANCED USERS:*
If your browser does not support the Web Flasher, or if you prefer to proceed via command line or external tools, you can download and install the specific files.

The firmware loading process (flashing) is identical to the one for the Lightgun and the Dongle. 

### Simplified Procedure with Script
This is the fastest method and does not require the installation of additional software on the computer.

1. Go to the **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)** page.
2. Download the "Simplified Procedure" ZIP for your specific pedal model and operating system (e.g., `OpenFIRE-PEDAL-WAVESHARE_ESP32_S3_ZERO_N8R8-windows-64bit.zip`). 
   > *Warning: make sure to choose the exact file for your board.*
3. Extract the entire content of the ZIP archive into a folder on your PC.
4. Connect the device to the PC via USB port.
5. Run the `flash_firmware` script (on Windows it will be the `.bat` file) and follow the on-screen instructions.

### Troubleshooting
* **Flashing won't start (Connecting...):** Some boards can be reluctant to automatically enter download mode. If the script gets stuck repeating the word `Connecting...`, press and hold the small physical **BOOT** (or `B`) button on the device until the installation begins.
* **Antivirus False Positive (Windows):** The script uses the original `esptool.exe` utility by Espressif. Some antivirus software might block it or flag it as a false positive. The file is 100% safe; you may need to temporarily add it to your exceptions.
* **Manual Installation:** For advanced users, individual `.bin` files are also provided on the Release page to be flashed manually using graphical tools like NodeMCU PyFlasher.

---

## Boot and Synchronization Sequence (Pairing)

**Before pairing:** in the lightgun’s WebApp, enable **Wireless pedal**, leave both wired pedal inputs unmapped, save and restart the gun. A wired pedal mapped to either input prevents wireless pedal discovery. If you do not use a wireless pedal, disable this option to skip the search. The wireless pedal works only with a gun connected through the dongle; when the gun is connected to the computer by USB cable, the pedal is not searched, so use a wired pedal instead.

The Pedal operates completely autonomously and without pairing switches. Pairing with the Lightgun occurs within a specific "time window" at startup.

Here is what happens to establish the connection:

1. **Pedal Power-on:** As soon as it is powered (via battery or power bank), the Pedal enters a "silent listening" state *(if you have connected the 4 LEDs, you will see an animation indicating the waiting state, with the LEDs scanning back and forth like KITT from Knight Rider)*.
2. **Lightgun Search Window:** When you turn on your wireless Lightgun, it first connects to the Dongle on the PC. Immediately after, if the option above is enabled and neither wired pedal input is mapped, it opens a search window of about **10 seconds** dedicated to the pedal.
3. **Pairing:** If the Pedal is powered on and within range during these 10 seconds, the Lightgun detects it, "locks" onto it exclusively, and stops searching *(the LEDs on the pedal will confirm the successful connection, and LED 1, 2, 3, or 4 will remain solidly lit depending on the player assigned to the lightgun)*.
4. **Operation:** From this moment on, physical presses on the pedal are instantly transmitted to the gun, which processes them and sends them to the PC along with the trigger and optical tracking data. The two pedal inputs work like the gun's **Pedal** and **Alt Pedal** buttons: by default mouse button 4 and mouse button 5, remappable in the WebApp's **Button Mapping** tab.
5. **Fast Reconnection:** If for some reason you turn off the gun, but leave the Pedal and the Dongle (both already paired) powered on, as soon as you turn the lightgun back on, the reconnection to the pedal will be instantaneous, skipping the 10-second search.

> [!IMPORTANT]
> **Pedal Restart and New Pairing**
> Every time you turn the Pedal off and back on (or disconnect its power supply), it resets its memory and returns to Step 1, waiting for a connection.
> *Consequently, if the Pedal is restarted, you must necessarily **turn off and on your Lightgun as well** to force it to reopen the famous "10-second window" and allow it to transmit the initial connection signal again.*
