# Scope Dongle Firmware (ESP32-C5)

The **Scope Dongle** is the USB wireless transmitter that sends live video from your PC to the **[OpenFIRE Scope](Scope_EN)** mounted on your lightgun. Plug it into a USB port on your computer, start the **[OpenFIRE Scope Daemon](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon)** (download it and run it on the PC: **[https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon/releases/latest](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon/releases/latest)**), switch on your gun with the Scope, and the two pair automatically over **Wi-Fi 6 at 5 GHz**.

Each Scope Dongle pairs exclusively with one Scope and picks the cleanest 5 GHz channel by itself (`36, 40, 44, 48`), so you can run up to **4 players simultaneously** without interference — completely separate from the 2.4 GHz radio used by the lightgun itself.

## Supported Hardware and Wiring

The Scope Dongle is based on the tiny **Waveshare ESP32-C5-ZERO** board (4 MB Flash, Wi-Fi 6 5 GHz). It connects to the PC with a standard USB-C data cable, which carries both power and video data (no drivers needed on Windows 10/11, Linux or macOS).

It also runs on the **LILYGO T-Dongle-C5** (16 MB Flash, built-in 0.96" ST7735 display, USB-A plug): no wiring and no soldering, just flash it and plug it straight into the PC (see [LILYGO T-Dongle-C5](#lilygo-t-dongle-c5-integrated-display) below).

* **Without display (no soldering):** just flash the firmware onto the Waveshare ESP32-C5-ZERO and plug it into the PC — it works out of the box.
* **With optional display:** you can wire a small **0.96-inch ST7735 IPS colour display** to see the 5 GHz channel and the paired player (`FREE` or `P1`–`P4`) at a glance.

**Antenna:** keep a small clear area around the board's 5 GHz antenna (the small red ceramic antenna at the bottom of the Waveshare ESP32-C5-ZERO). Do not route wires over it or right next to it, and do not cover it with metal: wires touching the antenna greatly reduce wireless range and video smoothness.

**External antenna (optional):** the Waveshare ESP32-C5-ZERO also has an IPEX (U.FL) connector for an external 5 GHz antenna. The firmware uses the onboard antenna by default. To use an external antenna, connect it to the IPEX connector and connect **GPIO 8** to **GND** with a wire or a jumper; leave GPIO 8 unconnected for the onboard antenna. The choice is read at every power-on. The LILYGO T-Dongle-C5 always uses its own antenna.

| Component | Description | Image |
| :--- | :--- | :---: |
| **Waveshare ESP32-C5-ZERO** | **Required** (unless you use the LILYGO T-Dongle-C5). Compact ESP32-C5 board (4 MB Flash, RISC-V 240 MHz, Wi-Fi 6 5 GHz). | <img src="assets/scope_dongle/docs/img/waveshare-esp32-c5-zero.png" width="110" alt="Waveshare ESP32-C5-ZERO"> |
| **0.96" IPS LCD — ST7735 (Optional)** | 160×80 colour TFT display to show the 5 GHz radio channel and paired player (Waveshare only). | <img src="assets/scope_dongle/docs/img/IPS_0_96_pollici_TFT_display_LCD_ST7735_80x160.png" width="150" alt="ST7735 0.96 inch Display"> |
| **LILYGO T-Dongle-C5 (Alternative)** | Ready-made USB-A dongle: ESP32-C5 with 16 MB Flash and a built-in 0.96" ST7735 display, in a clear case. | <img src="assets/scope_dongle/docs/img/LILYGO-T-Dongle-C5.png" width="150" alt="LILYGO T-Dongle-C5"> |

> [!NOTE]
> **The display is optional but recommended:** it shows the OpenFIRE logo at boot, the selected 5 GHz channel (`CH 36`), and whether the dongle is `FREE` or paired (`P1`–`P4`).

### Pinout and Wiring Diagram

<p align="center">
  <img src="assets/scope_dongle/docs/board_scheme/SCOPE_DONGLE-esp32-c5-zero.svg" width="90%" alt="Waveshare ESP32-C5-ZERO Scope Dongle Pinout">
</p>

| Display Pin (ST7735 0.96") | Waveshare ESP32-C5-ZERO Pin | Notes |
| :---: | :---: | :--- |
| **GND** | **GND** | Ground |
| **VCC** | **3V3** | 3.3V power output from the C5-ZERO |
| **SCL** | **GPIO 0** | SPI Clock (`SCLK`) |
| **SDA** | **GPIO 1** | SPI Data (`MOSI`) |
| **RES** | **GPIO 2** | Reset |
| **DC** | **GPIO 3** | Data / Command |
| **CS** | **GPIO 4** | Chip Select |
| **BLK** | **GPIO 5** | Backlight |

### LILYGO T-Dongle-C5 (integrated display)

<p align="center">
  <img src="assets/scope_dongle/docs/board_scheme/SCOPE_DONGLE-LILYGO-T-Dongle-C5.svg" width="90%" alt="LILYGO T-Dongle-C5 Scope Dongle">
</p>

* **No wiring:** the 0.96" ST7735 display is already connected on the board (SCLK GPIO 6, MOSI GPIO 2, CS GPIO 10, DC GPIO 3, RST GPIO 1, BLK GPIO 0). Plug the dongle straight into a USB-A port of the PC.
* **RGB LED:** the board's small LED shares the display lines, so it changes colour while the dongle is searching for a channel and while it is `FREE`. This is normal: the firmware turns it off as soon as a Scope pairs (`P1`–`P4`).
* **Flashing:** the board only has a **BOOT** button (no RST): see *Troubleshooting* below.

> [!TIP]
> **Choosing the best USB port on your PC (important for video quality):** the ESP32-C5 uses a built-in USB Serial/JTAG interface whose throughput can vary significantly depending on the PC's USB host controller. If the OpenFIRE Scope Daemon reports a low USB bandwidth (around 140–180 KB/s), try plugging the Scope Dongle into a **different rear USB 3.0 port** (ports connected directly to the CPU controller rather than chipset/front-panel ports, or a good USB hub) — this often doubles or triples the bandwidth (350–400+ KB/s) with a noticeable boost in image sharpness and frame rate.

---

## Firmware Installation and Flashing

The Scope Dongle is programmed through its USB port (**USB-C** on the Waveshare ESP32-C5-ZERO, **USB-A** on the LILYGO T-Dongle-C5).

#### WEB FLASHER (Recommended for all users)
The recommended way to install or update the firmware. Nothing to install: it runs in your browser.
* **Requirements:** a computer with Google Chrome, Microsoft Edge or Opera.

**[LAUNCH OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=en)**

In the Web Flasher choose **Scope Dongle** and your board (**Waveshare ESP32-C5-ZERO** or **LILYGO T-Dongle-C5**). Use firmware from the same release as the gun and the scope.

---

#### *FOR ADVANCED USERS:*
If your browser does not support the Web Flasher, or you prefer the command line, you can install the firmware manually.

### Simplified Procedure with Script
The fastest way, with nothing else to install on the computer.

1. Go to the **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)** page.
2. Download the "Simplified Procedure" ZIP for the Scope Dongle and your operating system (e.g. `OpenFIRE-SCOPE_DONGLE-WAVESHARE_ESP32_C5_ZERO_N4-windows-64bit.zip` or `OpenFIRE-SCOPE_DONGLE-LILYGO_T_DONGLE_C5-windows-64bit.zip`).
3. Extract the whole ZIP into a folder on your computer.
4. Plug the Scope Dongle into the computer.
5. Run the `flash_firmware` script (`.bat` on Windows, `.sh` on Linux and macOS) and follow the instructions on screen.

### Troubleshooting
* **OpenFIRE Scope Daemon is running (Port Busy):** before flashing or updating any ESP32 board over USB, click **"Suspend (release the ports)"** in the Scope Daemon's tray menu so it closes all serial ports. Click **"Resume"** once flashing is finished.
* **The installation does not start (`Connecting...`):** hold the small **BOOT** button on the Waveshare ESP32-C5-ZERO, press and release **RST** (or plug in the USB cable while holding **BOOT**), and release **BOOT** once flashing starts. On the **LILYGO T-Dongle-C5**, unplug it, hold **BOOT** while plugging it back into the USB port, and release **BOOT** once flashing starts.
* **Antivirus false positive (Windows):** the script uses Espressif's original `esptool.exe`, which some antivirus programs may flag. Download the package from the official Releases page and verify its origin before allowing it; do not disable your antivirus globally.
* **Manual installation:** the single `.bin` file is also on the Releases page, for esptool or graphical tools (address `0x0`).

---

## Boot and Synchronization Sequence (Pairing)

The Scope Dongle needs no buttons and no manual setup: it does everything by itself. When you plug it into the computer:

1. **Channel selection (~6 s):** the dongle listens briefly on the 5 GHz channels (`36, 40, 44, 48`) and picks the one with the least interference (avoiding channels already used by other OpenFIRE Scope Dongles). *With a display, it shows `Searching / best channel / Scanning WiFi` with an animated wave icon while scanning.*
2. **Waiting (`FREE`):** it starts its wireless link and waits for a Scope *(with a display you see `CH xx` and `FREE`)*. While free, the **OpenFIRE Scope Daemon** automatically detects it and measures the USB port bandwidth.
3. **Pairing (`P1`–`P4`):** when you switch on a lightgun equipped with a Scope, the Scope finds the first free Scope Dongle and pairs with it exclusively. The display switches to `P1` (or `P2`–`P4`) and the dongle hides its network so other scopes will not connect to it.
4. **Live video:** the **OpenFIRE Scope Daemon** automatically starts streaming video to the paired player — either directly from a supported game (over local UDP/TCP) or, on Windows, by capturing the game screen around the lightgun's aim point. On Windows, to see a game that does not send its video to the daemon, tick **Screen capture on** in the menu of the daemon's icon, or let the capture start by itself in **Settings > Screen capture**; until then the scope shows `NO SIGNAL`. On Linux and macOS the scope shows only games that send their video to the daemon.
5. **Fast reconnection:** if the Scope enters standby/light sleep with the lightgun, turns off, or walks out of range while the Scope Dongle stays plugged in, the dongle keeps the pairing reserved and resumes video immediately as soon as the Scope comes back.

> [!TIP]
> **Recommended order:** 1) plug in the Scope Dongle(s) and start the **OpenFIRE Scope Daemon** on your PC; 2) switch on your lightgun(s) with Scope. For multiplayer (up to 4 players), plug in one Scope Dongle per Scope.

> [!IMPORTANT]
> **Dongle restart and new pairing**
>
> Every time a Scope Dongle is unplugged and plugged back in, it clears its pairing, chooses the cleanest 5 GHz channel again, and returns to `FREE`. If its Scope is still powered on, it will automatically find the restarted dongle and pair again, unless another free Scope pairs with it first; to pair a Scope with a *different* Scope Dongle, restart both devices.
