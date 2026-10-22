# Pedal Firmware (ESP32-S3)

The wireless pedal is made for arcade cover shooters such as the *Time Crisis* series, where you press the pedal to come out and shoot and release it to take cover. With no cable you can place it wherever you like on the floor, and the ESP-NOW radio keeps the response as fast as these games demand. There is nothing to configure on the computer: the gun receives the pedal presses and passes them on as if the pedal were wired to it.

## Supported Hardware and Wiring

The pedal is built on a standard development board. The very small **Waveshare ESP32-S3-ZERO** is the best fit inside a pedal; the **Waveshare ESP32-S3-PICO** and the classic **ESP32-S3-DevKitC-1** work too.

**Antenna:** keep a small clear area around the board's antenna (the printed antenna at the end of the ESP32-S3 module). Do not route wires over it or right next to it, and do not cover it with metal: wires touching the antenna greatly reduce the wireless range and reliability.

### Pedal Components

The firmware handles up to two pedals and shows its status on 4 LEDs.

| Component | Type | Description |
| :--- | :---: | :--- |
| **Pedal 1 (Main)** | **Mandatory** | The switch operated by the main pedal. |
| **Pedal 2 (Secondary)** | *Optional* | A second input, for games that use two pedals or for an extra function. |
| **4x Status LEDs** | *Optional* | Four standard LEDs showing startup, search and connection, then the player number. |

> [!NOTE]
> **The LEDs and the second pedal are optional.** If you leave them out, simply leave their pins unconnected.

Pinouts of the supported boards for use as a pedal:

| Waveshare ESP32-S3-PICO | Waveshare ESP32-S3-ZERO | ESP32-S3-DevKitC-1 |
| :---: | :---: | :---: |
| <img src="assets/pedal/docs/board_scheme/PEDAL-esp32-s3-pico.svg" width="100%" alt="Pedal PICO Pinout"> | <img src="assets/pedal/docs/board_scheme/PEDAL-esp32-s3-zero.svg" width="100%" alt="Pedal ZERO Pinout"> | <img src="assets/pedal/docs/board_scheme/PEDAL-ESP32S3-Devkit-C.svg" width="100%" alt="Pedal DevKitC Pinout"> |

<br>

<p align="center">
  <b>Wiring example on a breadboard (Waveshare ESP32-S3-ZERO):</b><br><br>
  <img src="assets/pedal/docs/img/pedal_bb.png" width="80%" alt="Breadboard wiring scheme for Pedal ZERO">
</p>

---

## Firmware Installation and Flashing

In the Web Flasher choose **Pedal**, your exact board and its flash/PSRAM variant. Use firmware from the same release as the gun (7.0.0). The pedal is programmed through its own USB port; the gun's Trigger + A and B startup shortcuts do not apply to it, so if it does not enter update mode by itself, use its BOOT/RESET buttons.

#### WEB FLASHER (Recommended for all users)
The recommended way to install or update the firmware. Nothing to install: it runs in your browser.
* **Requirements:** a computer with Google Chrome, Microsoft Edge or Opera.

**[LAUNCH OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=en)**

---

#### *FOR ADVANCED USERS:*
If your browser does not support the Web Flasher, or you prefer the command line, you can install the firmware files yourself, exactly as for the gun and the dongle.

### Simplified Procedure with Script
The fastest way, with nothing else to install on the computer.

1. Go to the **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)** page.
2. Download the "Simplified Procedure" ZIP for your board and operating system (e.g. `OpenFIRE-PEDAL-WAVESHARE_ESP32_S3_ZERO_N8R8-windows-64bit.zip`).
   > *Make sure you choose the file of your exact board.*
3. Extract the whole ZIP into a folder on your computer.
4. Connect the pedal board to the computer with a USB cable.
5. Run the `flash_firmware` script (`.bat` on Windows, `.sh` on Linux and macOS) and follow the instructions on screen.

### Troubleshooting
* **The installation does not start (`Connecting...`):** some boards do not enter update mode by themselves. If the script keeps repeating `Connecting...`, hold the small **BOOT** (or `B`) button on the board until the installation starts.
* **Antivirus false positive (Windows):** the script uses Espressif's original `esptool.exe`, which some antivirus programs may block or flag. Download the package from the official Releases page and check its origin before allowing it to run; do not disable your antivirus globally.
* **Manual installation:** the single `.bin` file of each board is also on the Releases page, for esptool or graphical tools such as NodeMCU PyFlasher (address `0x0`).

---

## Boot and Synchronization Sequence (Pairing)

**Before pairing:** in the WebApp, enable **Wireless pedal** in the gun's settings, leave both wired pedal inputs unmapped, save and restart the gun. A wired pedal mapped to either input prevents the wireless pedal from being found. The wireless pedal works when the gun plays through the dongle; with the gun connected to the computer by USB cable it is not searched, so use a wired pedal instead.

The pedal has no pairing button: it pairs with the gun during a short window when the gun starts.

1. **Pedal on:** as soon as it is powered (battery or power bank), the pedal waits for a gun *(with the 4 LEDs connected, a light runs back and forth, like KITT from Knight Rider)*.
2. **Search window:** when you switch on the gun, it first connects to the dongle; right after that, with the option above enabled and no wired pedal mapped, it looks for a pedal for about **10 seconds**.
3. **Pairing:** if the pedal is on and in range during those 10 seconds, the gun finds it, pairs with it exclusively and stops searching *(the LEDs confirm the connection, then LED 1, 2, 3 or 4 stays on, showing the gun's player number)*.
4. **Play:** the gun receives each pedal press and forwards it to the computer together with the trigger and the aim. The two pedal inputs work like the gun's **Pedal** and **Alt Pedal** buttons: mouse button 4 and mouse button 5 by default, remappable in the WebApp's **Button Mapping** tab.
5. **Fast reconnection:** if you switch the gun off while the pedal and the dongle stay on, the pedal reconnects almost instantly when you switch the gun back on, without the 10-second search.

> [!IMPORTANT]
> **Pedal restart and new pairing**
>
> Every time the pedal is switched off and on again (or loses power), it goes back to step 1 and waits for a gun.
> *So after restarting the pedal, **switch the gun off and on again** as well, so that it opens the 10-second search again.*
>
> **If you restart the dongle, restart both the pedal and the gun too:** the dongle may select a different radio channel. Wait until the dongle is ready to pair, then switch on the pedal first and the gun afterwards.

## Power Saving

If the pedal is left on, it saves the battery by itself: when it is not used for a while it switches off its radio and slows down, and the LEDs keep giving a short blink so you can see that it is still on.

* **Paired pedal:** after **30 minutes** without presses, the pedal switches off its radio and the player LED gives a short blink every 4 seconds. Press the pedal to wake it: it reconnects instantly to the same gun, without a new pairing, and the press reaches the gun.
* **Pedal still looking for a gun:** if no gun pairs with it within **10 minutes**, the pedal stops searching and LEDs 1 and 4 give a short blink every 4 seconds. Press the pedal to restart it: it goes back to step 1 and waits for a gun, so switch the gun off and on again as well.
* **Gun restarted while the pedal was asleep:** if the pedal no longer responds after you wake it, restart the pedal and then the gun, as after any pedal restart.
* **Pedal connected to the computer by USB:** in power saving its USB port disappears. Press the pedal before flashing it, or use its BOOT/RESET buttons.

> [!TIP]
> **For advanced users:** the times and the blink are set by `SLEEP_MINUTES`, `SLEEP_SEARCH_MINUTES`, `SLEEP_BLINK_PERIOD_MS` and `SLEEP_BLINK_ON_MS` at the top of `pedal/src/main.cpp`. `SLEEP_MINUTES 0` disables power saving while paired; `SLEEP_SEARCH_MINUTES 0` makes the pedal search for a gun with no time limit. To use less battery during play too, the pedal runs at 80 MHz (`PEDAL_CPU_FREQ_MHZ`).
