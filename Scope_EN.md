# Scope Firmware (ESP32-C5)

The **Scope** is the electronic sniper sight mounted directly on top of your OpenFIRE lightgun. It shows a live zoomed-in view of what you are aiming at (like *Silent Scope* and similar arcade games) on a crisp **1.28-inch round colour display**, up to 60 frames per second, completely wirelessly over **Wi-Fi 6 at 5 GHz**.

Inside the gun, the Scope connects to the lightgun's ESP32-S3 with just a few wires: it automatically learns which player you are (`P1`–`P4`), follows the **battery standby (light sleep)** of the gun, and receives the gun's tilt (roll) angle so the image inside the scope **rotates in real time to keep the horizon level** when you tilt the lightgun.

> [!IMPORTANT]
> **To use the scope you need a program on the PC: the [OpenFIRE Scope Daemon](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon).** It is free, and it sends the game video to the scope through the **[Scope Dongle](Scope_Dongle_EN)** plugged into the computer. While it is not running, the scope shows no video. You need one Scope Dongle per scope, up to 4 players.

## Quick Start

**Only the first time**

1. **Prepare the scope:** build it (its body can be [printed in 3D](#3d-printed-enclosure-openfire-scope-3d)), connect it to the gun ([wiring](#pinout-and-wiring-diagram)) and assign the two **Scope UART** pins in the WebApp ([how to](Lightgun_Book_EN#video-scope)).
2. **Install the firmware** on the Scope ([how to](#firmware-installation-and-flashing)) and on the Scope Dongle ([how to](Scope_Dongle_EN#firmware-installation-and-flashing)). Use the same release as the gun.
3. **Download the OpenFIRE Scope Daemon** for your system: **[https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon/releases/latest](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon/releases/latest)**. On Windows either of the two ZIP files is fine: extract the whole ZIP into a folder. On Linux see [serial port permissions](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon#linux-serial-port-permissions), on macOS see [first start](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon#macos-first-start).

**Every time you play, in this order**

1. **Plug the Scope Dongle** into the computer.
2. **Start the OpenFIRE Scope Daemon** and leave it running while you play. On Windows double-click `OpenFIRE-Scope-Daemon.exe` in the folder you extracted. Its icon appears in the notification area, next to the clock (in the menu bar on macOS).
3. **Switch on the gun with its scope.** After a few seconds the scope pairs by itself and shows your player in green, for example `P1`.
4. **Start the game.** For the first try, [Sniper Protocol](#try-it-with-sniper-protocol) is made for the scope. If the game sends its video to the daemon, the scope shows it straight away. Otherwise, on Windows, open the menu of the daemon's icon and tick **Screen capture on**. On Linux and macOS the scope shows only games that send their video to the daemon.

**If something is missing**

* **The scope stays on `SEARCH P1`:** it does not find a free Scope Dongle. Check that the dongle is plugged in and that you have one for each scope.
* **The scope shows `NO SIGNAL`:** it is paired, but no video arrives from the PC. Check that the daemon is running and, on Windows, that **Screen capture on** is ticked.

> [!TIP]
> To skip steps 2 and 4 in the future, open the settings of the daemon: **Settings > Advanced > Start at login** starts it with the computer, and **Settings > Screen capture** (Windows) can start the capture by itself.

## Try It with Sniper Protocol

<p align="center">
  <a href="https://github.com/alessandro-satanassi/OpenFIRE-SniperProtocol#english"><img src="assets/scope/docs/img/sniper_protocol.webp" width="640" alt="OpenFIRE – Sniper Protocol: some moments of the game, with the scope view at the bottom right"></a><br>
  <em>The round view at the bottom right is what you see in the scope on the gun.</em>
</p>

**[OpenFIRE – Sniper Protocol](https://github.com/alessandro-satanassi/OpenFIRE-SniperProtocol#english)** is a free arcade shooter made for the OpenFIRE scope. Find the right window on the screen, then look through the scope to tell the attacker from the hostage.

1. **Download the game** for Windows, Linux or macOS from the **[latest release](https://github.com/alessandro-satanassi/OpenFIRE-SniperProtocol/releases/latest)** and extract the ZIP.
2. Get everything ready as in the [Quick Start](#quick-start): Scope Dongle plugged in, daemon running, gun on. The gun must be player 1: the scope shows `P1` in green.
3. **Start OpenFIRE-SniperProtocol**, choose **Easy** and press **Play**. The scope shows the game by itself: there is no screen capture to turn on. On macOS, if the first start is blocked: System Settings > Privacy & Security > **Open Anyway**.

Recoil, rumble, LEDs and the ammo display of the gun follow the game too, without installing MAMEHOOKER. No scope yet? Play with the gun alone or with just a mouse: the scope appears on the monitor.

## Supported Hardware and Wiring

To build the Scope you need only two components:

| Component | Description | Image |
| :--- | :--- | :---: |
| **Waveshare ESP32-C5-ZERO** | **Required.** Compact ESP32-C5 board (4 MB Flash, 240 MHz RISC-V, Wi-Fi 6 5 GHz). | <img src="assets/scope/docs/img/waveshare-esp32-c5-zero.png" width="110" alt="Waveshare ESP32-C5-ZERO"> |
| **1.28" Round IPS LCD — GC9A01** | **Required.** 240×240 round colour TFT display (SPI, 3.3V logic). Commonly sold in two PCB formats: **8-pin** (with `BLK` pin) or **7-pin** compact round tab (without `BLK` pin) — **both are fully supported**. | <img src="assets/scope/docs/img/GC9A01_1_28_round_display_240x240.jpg" width="140" alt="GC9A01 1.28 inch Round Display 8-pin"><br><img src="assets/scope/docs/img/GC9A01_1_28_round_display_7pin.jpg" width="170" alt="GC9A01 1.28 inch Round Display 7-pin"> |

**Antenna:** keep a small clear area around the board's 5 GHz antenna (the small red ceramic antenna at the bottom of the Waveshare ESP32-C5-ZERO). Do not route wires over it or right next to it, and do not enclose it in metal: wires touching the antenna greatly reduce wireless range and video smoothness.

**External antenna (optional):** the Waveshare ESP32-C5-ZERO also has an IPEX (U.FL) connector for an external 5 GHz antenna. The firmware uses the onboard antenna by default. To use an external antenna, connect it to the IPEX connector and connect **GPIO 8** to **GND** with a wire or a jumper; leave GPIO 8 unconnected for the onboard antenna. The choice is read at every power-on.

### Pinout and Wiring Diagram

<p align="center">
  <img src="assets/scope/docs/board_scheme/SCOPE-esp32-c5-zero.svg" width="90%" alt="Waveshare ESP32-C5-ZERO Scope Pinout">
</p>

#### 1. Round Display Connection (GC9A01 1.28" 240×240)

| Display Pin | Waveshare ESP32-C5-ZERO Pin | Notes |
| :---: | :---: | :--- |
| **GND** | **GND** | Common ground |
| **VCC** | **3V3** | 3.3V power output from the C5-ZERO |
| **BLK** *(8-pin only)* | **GPIO 0** | Backlight *(skip on 7-pin modules without `BLK`)* |
| **SCL** | **GPIO 1** | SPI Clock (`SCLK`) |
| **SDA** | **GPIO 2** | SPI Data (`MOSI`) |
| **RES** / **RST** | **GPIO 3** | Reset |
| **DC** | **GPIO 4** | Data / Command |
| **CS** | **GPIO 5** | Chip Select |

#### 2. Connection to the Lightgun (ESP32-S3)

The Scope communicates with the lightgun's ESP32-S3 over a simple serial link (UART, 3.3V logic) to receive the player number, the gun's roll angle, display on/off, and standby/wake commands:

| Waveshare ESP32-C5-ZERO (Scope) | Lightgun (ESP32-S3) | Notes |
| :---: | :---: | :--- |
| **GPIO 10** (`UART TX`) | **Scope UART RX** | Cross TX → RX |
| **GPIO 9** (`UART RX`) | **Scope UART TX** | Cross RX ← TX |
| **GND** | **GND** | Common ground (required!) |
| **5V** | **5V** | Power from the lightgun's 5V rail (or battery regulator) |

> [!IMPORTANT]
> **Remember to cross TX and RX** (Scope `GPIO 10` goes to Lightgun `RX`; Scope `GPIO 9` goes to Lightgun `TX`) and always connect **GND** between the two boards. On the Lightgun side, assign the two free pins you chose for `Scope UART TX` and `Scope UART RX` in the [OpenFIRE WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en).

### 3D-Printed Enclosure (OpenFIRE-Scope-3D)

<p align="center">
  <a href="https://github.com/alessandro-satanassi/OpenFIRE-Scope-3D#-english"><img src="assets/scope/docs/img/scope_3d_360.webp" width="480" alt="OpenFIRE-Scope-3D: the printed scope seen from all sides"></a><br>
  <em>Real photos of a printed and assembled scope.</em>
</p>

If you do not want to design your own case, **[OpenFIRE-Scope-3D](https://github.com/alessandro-satanassi/OpenFIRE-Scope-3D#-english)** is a ready-to-print scope enclosure for this build, with a Picatinny rail mount: plates ready to slice (3MF), STL files, the FreeCAD project to customise it, and a step-by-step printing and assembly guide. Besides the two components above it needs:
* a **SS12D00G3** micro slide switch, to switch the scope on and off;
* a **4-pin magnetic pogo-pin connector** (optional), for the four wires to the gun;
* **M3** screws, nuts and heat-set inserts (full list in the project).

The display seat is sized for the **7-pin GC9A01** module with straight male header. You are free to modify the enclosure or build your own.

---

## Firmware Installation and Flashing

The Scope is programmed through its own **USB-C** port. Before flashing, disconnect the Scope's `5V` wire from the lightgun (or make sure the lightgun is switched off) so the board is powered only by the PC's USB cable.

#### WEB FLASHER (Recommended for all users)
The recommended way to install or update the firmware. Nothing to install: it runs in your browser.
* **Requirements:** a computer with Google Chrome, Microsoft Edge or Opera.

**[LAUNCH OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=en)**

In the Web Flasher choose **Scope** and the **Waveshare ESP32-C5-ZERO** board. Use firmware from the same release as the gun.

---

#### *FOR ADVANCED USERS:*
If your browser does not support the Web Flasher, or you prefer the command line, you can install the firmware manually.

### Simplified Procedure with Script
The fastest way, with nothing else to install on the computer.

1. Go to the **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)** page.
2. Download the "Simplified Procedure" ZIP for the Scope and your operating system (e.g. `OpenFIRE-SCOPE-WAVESHARE_ESP32_C5_ZERO_N4-windows-64bit.zip`).
3. Extract the whole ZIP into a folder on your computer.
4. Connect the Scope's **USB-C** port to the computer.
5. Run the `flash_firmware` script (`.bat` on Windows, `.sh` on Linux and macOS) and follow the instructions on screen.

### Troubleshooting
* **The installation does not start (`Connecting...`):** hold the small **BOOT** button on the Waveshare ESP32-C5-ZERO, press and release **RST** (or plug in the USB cable while holding **BOOT**), and release **BOOT** once flashing starts.
* **OpenFIRE Scope Daemon is running:** before flashing any ESP32-C5 board via USB, click **"Suspend (release the ports)"** in the Scope Daemon's tray menu so it does not grab the serial port during flashing.
* **Antivirus false positive (Windows):** the script uses Espressif's original `esptool.exe`, which some antivirus programs may flag. Download the package from the official Releases page and verify its origin before allowing it; do not disable your antivirus globally.
* **Manual installation:** the single `.bin` file is also on the Releases page, for esptool or graphical tools (address `0x0`).

---

## Boot, Pairing and On-Screen Indicators

The Scope needs no buttons and no manual Wi-Fi setup: it handles everything automatically. When you power on the lightgun:

1. **Logo and `WAIT`:** the OpenFIRE logo appears on the round display. The Scope waits a moment for the lightgun's ESP32-S3 to tell it which player number it is (`P1`–`P4`).
2. **Searching (`SEARCH P1` + spinning logo):** as soon as the player number arrives, the logo starts spinning and the Scope scans the 5 GHz channels (`36, 40, 44, 48`) looking for a free **Scope Dongle** (or the Scope Dongle it was already paired with).
3. **Paired (`P1 CH 36`):** the logo stops upright and the screen shows your player number and the 5 GHz channel in green.
4. **Live Video / `NO SIGNAL`:**
   * As soon as the PC daemon sends video (from a supported game or Windows screen capture), the round display switches straight to the live scope view and automatically counter-rotates with the gun's roll.
   * When the game is paused, the scope freezes cleanly on the last image.
   * If no video is being sent by the PC, the screen shows the OpenFIRE logo with **`NO SIGNAL`** in red. On Windows, to see a game that does not send its video to the daemon, tick **Screen capture on** in the menu of the daemon's icon, or let the capture start by itself in **Settings > Screen capture**; until then the scope shows `NO SIGNAL`. On Linux and macOS the scope shows only games that send their video to the daemon.
   * **Automatic standby (power saving):** when your battery-powered lightgun enters standby, the Scope automatically shuts down its display and Wi-Fi radio and enters low-power light sleep. Pulling the lightgun's trigger wakes both devices up and reconnects straight to the same Scope Dongle.
5. **Diagnostic codes (yellow, above the logo):** while the Scope is searching, a short yellow code may appear above the logo. Nothing appears after a normal power-on. The codes stay until the Scope is switched off, so you can read them after a dropout:
   * **`R<n>`** — the Scope restarted by itself: `R4` crash, `R5`/`R6`/`R7` watchdog, `R9` supply voltage too low (brownout: check battery, cables and power), `R14` power glitch, `R15` CPU lockup.
   * **`D<n>`** — Wi-Fi reason of the last lost link: `D200` signal lost (beacon timeout: distance, obstacles, interference or antenna), `D4` link idle too long, `D2`/`D3`/`D6`/`D7` disconnected by the Scope Dongle (for example after it was unplugged or restarted).
   * Other numbers: `R` follows ESP-IDF `esp_reset_reason()`, `D` the ESP-IDF Wi-Fi disconnection reasons.
   * Please include the code when you report a problem.

> [!TIP]
> **Recommended startup order:** 1) plug the **Scope Dongle** into the PC and start the **OpenFIRE Scope Daemon**; 2) switch on your lightgun (and Scope). With multiple players (up to 4), use one Scope Dongle per Scope: each pair automatically locks onto its own 5 GHz channel.

> [!IMPORTANT]
> **Fixed pairing until restart**
>
> Once a Scope and a Scope Dongle pair, they stay locked exclusively to each other until restarted. If the wireless signal drops briefly — or if you restart the Scope with the same player number — it reconnects automatically to the exact same Scope Dongle without stealing another player's dongle. If the Scope comes back with a different player number, its old Scope Dongle refuses it and stays reserved, and the Scope pairs with a free Scope Dongle. To pair a Scope with a different Scope Dongle, restart both devices.

### Acknowledgements
Thanks to **mccutheon** (Discord) of the OpenFIRE Team for the idea of a video scope and for the enthusiasm that started this project.
