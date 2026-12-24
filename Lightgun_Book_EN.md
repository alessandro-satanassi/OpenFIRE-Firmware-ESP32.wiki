# OpenFIRE - The Enclosed Instruction Book!

*... adapted for ESP32 from the original [OpenFIRE](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware/blob/OpenFIRE-dev/OpenFIREmain/README.md) project repository.*

This manual takes you from a freshly flashed gun to your first game: placing the IR emitters, configuring the gun, calibrating it, and everything you can do from the gun itself while playing.

## Table of Contents:
 - [IR Emitter Setup](#ir-emitter-setup)
 - [Board Configuration](#board-configuration)
   - [Configuration with the WebApp](#configuration-with-the-webapp)
   - [Normally closed (NC) inputs](#normally-closed-nc-inputs)
   - [Saving the pin layout to a file](#saving-the-pin-layout-to-a-file)
   - [Special boot modes](#special-boot-modes)
   - [Camera, display and startup settings](#camera-display-and-startup-settings)
   - [Video scope](#video-scope)
 - [First-time Setup](#first-time-setup)
 - [Operations Manual](#operations-manual)
   - [Your First Game](#your-first-game)
   - [Run Modes](#run-modes)
   - [Default Buttons](#default-buttons)
   - [Default Buttons in Pause Mode](#default-buttons-in-pause-mode-hotkey)
   - [Controls for Simple Pause Menu](#controls-for-simple-pause-menu)
   - [How to Calibrate](#how-to-calibrate)
   - [IR Camera Sensitivity](#ir-camera-sensitivity)
   - [Profiles](#profiles)
   - [Software Toggles](#software-toggles)
   - [Saving Settings to Flash](#saving-settings-to-flash)
   - [Test Mode](#test-mode)
 - [Common Problems](#common-problems)
 - [Known Limitations](#known-limitations)
 - [Force Feedback Programs and Multiplayer](#technical-details--assorted-errata)
   - [Serial Handoff (Mame Hooker) Mode](#serial-handoff-mame-hooker-mode)
   - [Multiple Guns and Multiplayer](#multiple-guns-and-multiplayer)

## IR Emitter Setup

The gun tracks its aim using four infrared emitters placed around the screen. They can be arranged in two ways:

 - **Square / rectangular layout (recommended):** two LEDs at the top and two at the bottom of the display, aligned in two columns. A vertical rectangle leaves more room for movement with a narrow camera field of view. A wider rectangle, including the screen corners, can improve precision when all four emitters remain in view. The alignment assistant suggests a spacing for your setup. Avoid a square or an almost square rectangle.
 - **Diamond layout:** one LED at the centre of each side of the display (top, bottom, left and right), not at the corners.

**Moving Square emitters to the screen corners:** keep **Square** selected in the calibration profile, calibrate again and save. There is no separate vertical or wide setting to choose: the gun works it out from the calibration.

Use **940 nm IR emitters for DFRobot/Wii** and **850 nm for PAJ7025R2/R3**. The wavelength must match the camera: raising the sensitivity cannot make up for the wrong LEDs or a poor placement.

With a DFRobot/Wii camera and a small PC monitor, two Wii sensor bars are enough, one above the screen and one below. On a TV, build or buy a set of high-power IR LEDs and arrange them like larger sensor bars at the top and bottom of the display.

The **OpenFIRE ESP32 WebApp** has an alignment assistant that shows where to place the emitters on your display: open it with the **Emitter Alignment** button in the menu bar, or from ***Help → Open IR Emitter Alignment Assistant***.

In the fullscreen assistant, choose the screen format and size, camera and add-on lens. On opening, the playing distance starts at the minimum with a good movement margin; changing the setup or switching between Square and Diamond keeps your chosen distance. Adjust it in 10 cm steps, up to 10 m, or press **Set ideal minimum distance** below the slider to find it again for the current setup. If a good margin is not possible within that range, the button selects 10 m with the appropriate warning.

**Square** positions and centimetre measurements update with your playing distance, prioritising aiming precision, then LED visibility. As the distance increases, the LEDs stay in place or move farther apart; wider spacing is suggested when the estimate supports it. If you are too close for any placement, the assistant shows the first usable placement farther back, with the colour describing its limits at your selected distance. **Diamond** stays at the centre of each edge. Hide the controls to see the placement markers clearly. The assistant also works without a connected gun and does not change its settings.

**Force legacy placement**, below the distance group, locks and dims the settings: Square uses the fixed 0.711 base/height ratio, while Diamond stays at the edge centres. Select Square or Diamond before enabling it. Press the button again to restore your choices and automatic placement. These LED positions work well in most situations, but they are not optimised for your setup. Legacy mode does not assess camera coverage or suggest a playing distance.

**Green** checks four LEDs with the gun upright and at least three when rolled up to 15° to either side, with room for side movements and a small step forward. **Orange** means less room to move; **red** warns that some LEDs may leave the view even with the gun upright. Add-on lenses use the entered factor combined with the camera’s native field of view. These are geometric estimates, not a guarantee of detection range. Check the four screen corners in the IR camera test. You can calibrate farther back and then play at your chosen distance without moving the LEDs; after moving them, calibrate again.

<table>
  <tr>
    <td valign="middle" width="33%">
      <a href="https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/lightgun/docs/img/IR_Emitter_app_001.png">
        <img src="assets/lightgun/docs/img/IR_Emitter_app_001.png">
      </a>
    </td>
    <td valign="middle" width="33%">
      <a href="https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/lightgun/docs/img/IR_Emitter_app_002.png">
        <img src="assets/lightgun/docs/img/IR_Emitter_app_002.png">
      </a>
    </td>
    <td valign="middle" width="33%">
      <a href="https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/lightgun/docs/img/IR_Emitter_monitor.jpeg">
        <img src="assets/lightgun/docs/img/IR_Emitter_monitor.jpeg">
      </a>
    </td>
  </tr>
</table>

## Board Configuration

Everything is configured with the **OpenFIRE ESP32 WebApp**: pins and buttons, camera, calibration profiles, force feedback, plus input, feedback and IR camera tests. There are two ways to open it:

- **online**, from a computer browser with Web Serial support, such as Chrome or Edge;
- **[offline](#configuration-with-the-webapp)**, from the WebApp stored in the gun itself. It works with any current browser, including Firefox, Safari and phone browsers, and needs no Internet connection.

If you prefer a program to install, or your browser is too old for either WebApp, a compatible desktop App, based on the App of the original OpenFIRE project, can be downloaded from the [Tools page](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-Tools/?lang=en) (also linked from the [project hub](https://alessandro-satanassi.github.io/OpenFIRE-ESP32/?lang=en)). Use the **OpenFIRE App CUSTOM for ESP32 7.x firmware** section: the other Apps on that page, including those of the original project, do not work with this firmware.

While a configuration page is connected, the gun is in configuration mode and does not act as a mouse or controller. Save your changes and wait for the confirmation before disconnecting or switching off. If a save is not confirmed, follow the message shown, reconnect and check the settings: do not assume the save went through.

<a id="configuration-with-the-webapp"></a>

### Configuration with the WebApp

**Online, from a computer:**

1. Switch on the lightgun normally, without holding any buttons. Connect its USB OTG port with a data cable, or plug in its paired wireless dongle.
2. Open the [WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en) in Chrome or Edge.
3. Click **Connect a Lightgun** and choose the serial port of the lightgun (or of its dongle). The page recognises the firmware version and opens the WebApp made for it.
4. Configure, calibrate and test the gun, then save. Close other configuration pages and serial programs that could be using the same port.

**Offline, with the WebApp stored in the lightgun:**

Switch on the gun holding **B** for about 2 seconds (see [Special boot modes](#special-boot-modes)). No Internet connection and nothing to download.

- **Wi-Fi, phones included:** join the **OpenFIRE_Config** network. If a welcome page appears, choose to stay connected even without Internet (on some Android phones, the menu option to use the network as it is). Then open your **normal browser**, not the welcome window, and go to **http://openfire.local/**, or to **http://192.168.4.1/** if that address does not work.
- **USB cable:** on a computer that supports USB networking (NCM), connect the gun directly and open **http://192.168.7.1/** (**http://openfire.local/** may also work). Wi-Fi is not needed.
- **Battery-powered gun:** keep the dongle plugged in and paired: without a USB cable, the gun completes its startup, and turns on the **OpenFIRE_Config** network, only after connecting to the dongle. No USB cable is needed to configure it over Wi-Fi. Connecting the WebApp puts the gun in configuration mode: normal play is suspended until you disconnect.
- **Disconnect:** **Disconnect**, in the status bar, gives the gun back to normal play without closing the page, and the page stops connecting by itself; **Connect** connects it again, with no port to choose.
- **Serial port:** in this mode the gun's USB serial port is replaced by the network connection. Online configuration and serial programs such as MAMEHOOKER are not available on the gun's USB port until you restart the gun normally. The dongle keeps its serial port, but do not use it with another program while the WebApp is connected to the gun.

Use one configuration page at a time. When you have finished, save, close the page and **restart the gun without holding any buttons** to return to normal play.

<a id="normally-closed-nc-inputs"></a>

### Normally closed (NC) inputs

Buttons, pedals and switches are normally open: they connect their pin to GND when pressed or on. A **normally closed** device, such as the loader switch of the Blamcon Vyper, does the opposite. To use one, in **Board Layout** of the WebApp or the desktop App:

1. Tick **Use Custom Pins**.
2. Turn on **View > Show Unsafe Settings**, then tick **Edit NC Inputs** to show the **NC** boxes next to the pins. When this option is disabled, inverted pins only show the label **NC**. The option is not saved: it is disabled whenever you connect or turn off **Show Unsafe Settings**, to prevent accidental changes. Existing inversions are kept.
3. Tick **NC** next to the input, then **Save and Send Settings**.

The **NC** box appears only for buttons, pedals wired to the gun (not the wireless pedal) and the Rumble, Solenoid and Autofire switches. The inversion belongs to the function, so it follows it if you move it to another pin. If you take the function off its pin, its NC box is cleared. With the board's default layout (Use Custom Pins off) no input is inverted. The inversion also applies to the startup shortcuts (Trigger + A, B).

After saving, check the result in the **Gun Tests** tab: a button lights up only while it is pressed and a switch is green only while it is on, whatever its contact type.

<a id="saving-the-pin-layout-to-a-file"></a>

### Saving the pin layout to a file

With **Use Custom Pins** ticked, **User Layouts → Export Custom Layout...** in **Board Layout** saves your pin assignment, NC boxes included, to a file. **Import Custom Layout...** loads it back, for example after a clean installation or on another gun with the same board. Importing replaces the pin assignment and the NC boxes with those in the file; then check the pins and click **Save and Send Settings**. The WebApp and the desktop App use the same files.

A file that cannot be used is refused and nothing is changed: **Board Doesn't Match** usually means it was made for another board, **File Read Error** that it is damaged or incomplete.

Layout files exported from the original OpenFIRE firmware use a different format and cannot be imported (**File Read Error**): set the pins again in **Board Layout**, then export a new file.

<a id="special-boot-modes"></a>

### Special boot modes

Hold the buttons **before switching on or resetting** the gun and keep them pressed for about **2 seconds**, until the mode starts. These shortcuts need a gun already running this firmware, with its buttons mapped and working.

| Buttons held at startup | Result |
| --- | --- |
| None | Normal operation. |
| **Trigger + A** | Firmware update mode; the OLED, if fitted, shows **Ready for firmware update**. Connect the gun's own USB OTG port and use the [Web Flasher](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=en). |
| **B** | Offline WebApp over Wi-Fi and, with a USB cable, over USB networking. On the OLED the top bar is inverted and shows a gear icon. |

If both combinations are held, the firmware update takes priority. **A and B are the gun's own buttons, not the BOOT button on the board.** On a blank board, with older firmware or when the shortcuts cannot work, use the board's BOOT/RESET buttons instead.

You do not always need the shortcut: on a gun running normally, the Web Flasher can switch it to update mode by itself, and so can **Restart Microcontroller in Firmware Update Mode** in the WebApp's *Gun Tests* tab. After this restart the serial port changes: start the installation again and choose the new port. The firmware cannot be installed through the wireless dongle or over Wi-Fi.

When installing, choose the file for your **board and its flash/PSRAM variant**; the camera does not matter. **Base Update** keeps your settings, **Clean Install** erases all settings and calibrations and writes the same firmware. When the board ran other firmware before, a clean installation is recommended: note your settings first, then configure and calibrate again.

### Camera, display and startup settings

- **Camera:** in **Gun Settings → CAMERA Model**, choose **DFRobot SEN0158 / WiiCam**, **PixArt PAJ7025 R2** or **PixArt PAJ7025 R3** to match your camera (enable **Unlock CAMERA Modification** if the choice is locked). Then assign its pins in **Board Layout**: **Camera SDA** and **Camera SCL** for the DFRobot/Wii, or **Camera SPI MISO**, **MOSI**, **SCK** and **CS** for the PixArt cameras, besides power and ground. Save, and calibrate again after changing camera, lens or emitter placement. The R3's wider lens helps when playing close to the screen; it does not by itself give more accuracy or range. After a clean installation the camera is set to **DFRobot SEN0158 / WiiCam**: with a PAJ7025R2 or R3, select it and set its pins before calibrating, otherwise the WebApp reports **Device Error: Camera not available!**
- **Parallax correction (camera below the sight):** in the same **CAMERA Model** box, also behind **Unlock CAMERA Modification**. It corrects the aim when the camera sits lower than the sight and you play closer to or farther from the screen than where you calibrated: without it the aim drifts up as you step back and down as you get closer. Leave it at **0** when the camera is on the sight line. **Starting value**, for each cm between camera and sight: about **3** on a 27" monitor, about **1.5** on a 55" TV (exact value: cm between camera and sight × 100 / cm between the top and bottom LEDs). **Fine tuning**: calibrate, step back to about one and a half times that distance and aim at a point; cursor above the point: raise the value by 1, cursor below: lower it by 1. Calibrate each profile once after setting it.
- **Camera lens refinement (optional):** in the same **CAMERA Model** box, behind **Unlock CAMERA Modification**. It measures the lens of your own camera; useful above all with the wide-angle PAJ7025 R3. Do it **before** calibrating, with the camera model already saved. Press **Refine lens...**: a fullscreen window guides you in three steps, with one instruction at a time on screen: (1) move the gun slowly over the whole screen until every square is green; (2) bring the white crosshair into the yellow circle, coming closer or stepping back when asked; (3) rotate the gun on its own axis, like turning a key, to one side and, holding it there, move the crosshair slowly until that side turns green, then do the same on the other side. Steps already covered are skipped; when everything is green the computation starts by itself (**Esc** cancels at any time). The result shows the current values next to the calculated ones: **Apply** when better values were found; **Keep current** (suggested) when the calculated values do not clearly improve on the current ones; **Close** when nothing needs to change or no reliable change was found; **ERROR** in place of the calculated values when the computation fails (**Retry**). After applying, **save** and **calibrate again every profile you use**. The values belong to the camera, not to a profile: choosing another camera model brings back its default values, and so does **Default values**. Details: [lens correction, section 12](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/lightgun/lib/OpenFIREPosition/OpenFIRE-Lens-Correction-EN-IT.md#english).
- **OLED display:** disabled by default. Enable **Enable OLED Display (SSD1306 128x64)** in **Gun Settings → I2C Peripherals**, assign **Peripherals SDA** and **Peripherals SCL** in **Board Layout** to the pins the display is wired to, then save and restart. If the display stays blank, try **Use Alternative Device Address**.
- **Startup mode:** choose **Absolute Mouse** (default), **Gamepad (right stick)** or **Gamepad (left stick)** in **Gun Settings → Input / Output**, then save. This is the output used at the next normal startup; you can still change it from pause mode, until the gun is switched off, and a force feedback program or a script can change it with the serial commands `M0x0` (absolute mouse), `M0x1` (gamepad, right stick) and `M0x1L` (gamepad, left stick).
- **Wireless pedal** (**Gun Settings → Input / Output**): enable it only if you use the wireless pedal, and leave both wired pedal inputs unmapped; otherwise disable it, so the gun does not search for a pedal at every start. A mapped wired pedal always takes priority. The wireless pedal works when the gun plays through the dongle; with the gun connected to the computer by USB cable, use a wired pedal.
- **Wireless power saving** (**Gun Settings → Input / Output → Wireless power saving, standby after:**): when the gun runs on battery and plays through the dongle, it saves battery by going into standby.
  - **Setting:** the gun goes into standby after the selected period of inactivity, for example when you put it down. Choose **5**, **15** (default), **30** or **60 minutes**, or **Disabled** to keep it always awake. The change takes effect once saved, without restarting. The gun never goes into standby with the USB cable, while it is connected to the WebApp, in pause mode or during calibration.
  - **In standby:** the radio and the OLED display switch off, rumble and solenoid stay off, and the board's built-in RGB LED (or, if fitted, the first LED of the external NeoPixel strip) blinks faintly amber every 3 seconds.
  - **Waking up:** **pull the trigger**. The gun reconnects to the same dongle in a moment, and this pull is not sent to the game as a shot. Other buttons and the wireless pedal do not wake it. If the dongle no longer answers (computer switched off, dongle unplugged or restarted), the gun restarts as at power-on and searches for it again.

- **Wireless transmit power** (**Gun Settings → Input / Output → Wireless transmit power:**, shown only with **View > Show Unsafe Settings**): the power with which the gun transmits to the dongle and the pedal in wireless mode. Choose one of the levels the ESP32-S3 radio really uses: 2, 5, 7, 8.5, 11, 13, 14, 15, **16.5** (default), 18 or 20 dBm. Lower uses less battery but reduces the range; higher increases the range. Save, then restart the gun: it takes effect at the next start. On battery it is also the power of the **OpenFIRE_Config** network, which uses the same radio.

<a id="video-scope"></a>

### Video scope

The **OpenFIRE Scope** is an optional round display mounted on the gun as a sight: it shows the game magnified around where you aim. The video comes from the PC through a **Scope Dongle** and the **OpenFIRE Scope Daemon**; the gun only gives the scope its player number and how much you tilt the gun, so the image stays upright. Building the scope and its dongle is explained in the [scope guide](Scope_EN).

1. **Wiring:** connect the scope to the gun with 4 wires: **5V** to 5V, **GND** to GND, the scope's **GPIO 10** (TX) to a free pin of the gun, and the scope's **GPIO 9** (RX) to another free pin. TX goes to RX and RX goes to TX.
2. **Pins:** in **Board Layout**, assign **Scope UART RX** to the pin wired to the scope's GPIO 10, and **Scope UART TX** to the pin wired to the scope's GPIO 9. Save and restart the gun.
3. **Use:** the scope works with the gun both on the USB cable and through the dongle. It shows the same player number as the gun (`P1`–`P4`, see [Multiple Guns and Multiplayer](#multiple-guns-and-multiplayer)), and goes to sleep and wakes up with the gun's standby.
4. **Video:** plug a Scope Dongle into the computer, then download the OpenFIRE Scope Daemon and run it: **[https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon/releases/latest](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon/releases/latest)**. What to do the first time and every time you play, step by step: [Quick Start of the scope](Scope_EN#quick-start).

## First-time Setup
After a new installation, or a clean installation, the gun has no calibration yet: it waits for the first one and does not move the pointer; the board's RGB LED, if present, blinks orange.

1. Connect the gun to the WebApp. If your wiring differs from the default pinout, map at least the *Trigger* and *Button A* in *Board Layout*; select your camera, check the buttons in the *Gun Tests* tab, then save.
2. Start the calibration with one of the *Calibrate Profile* buttons in the *Calibration Profiles* tab. If you prefer to calibrate from the gun, disconnect the App, restart normally and pull the trigger to start the procedure (see [How to Calibrate](#how-to-calibrate)).
3. After accepting the calibration in the App, save and wait for confirmation. The first calibration performed from the gun, when no calibration is stored, is saved automatically after you confirm it.

If the camera is not available (for example because the wrong model is selected), pulling the trigger does not start the calibration: fix the camera settings in the WebApp first.

## Operations Manual
The gun works as an absolute-positioning mouse: wherever you aim, the pointer goes. You can choose a gamepad output instead with the **Startup mode** setting, and a force feedback program such as MAMEHOOKER can switch it during a game (see [Serial Handoff](#serial-handoff-mame-hooker-mode)). You can also switch it from pause mode, until the gun is switched off.

**How the computer sees the gun:** the gun, or its dongle, appears as standard USB devices (an absolute-positioning mouse, a keyboard and a gamepad), so no drivers are needed and games and emulators use it like any mouse or controller. The position is updated 209 times per second, about every 4.8 ms, over USB and wirelessly alike. You can check it on your computer with **Measure Polling Rate**, in the menu bar of the WebApp and of its home page on the web (not on the page stored in the gun, where the browser does not see every report) or next to the COM port in the desktop App: with the gun not connected to the App and in mouse output, keep moving it inside the test; the average should be about 209 Hz. To make the solenoid, rumble, LEDs and OLED counters follow what happens in the game, you also need a force feedback program such as MAMEHOOKER; without it, force feedback reacts to the trigger only.

Buttons in pause mode, and the combination that enters it, act when you release the last button of the combination: this is how the gun tells a combination from a single press.

While the gun is paused, and during the calibration started from the gun, any serial terminal (the Arduino IDE Serial Monitor, *PuTTY*, *screen*...) shows extra information, such as the current camera sensitivity.

### Your First Game

For a first test, use one gun with the default **Absolute Mouse** output:

1. Save the settings, disconnect and close the configuration App. If you started the offline WebApp by holding B, restart the gun without holding any buttons.
2. Aim at the desktop to check that the pointer follows your aim, then open your game or emulator.
3. In the game's input settings, enable mouse/lightgun input and select the gun as Player 1's aiming device, if the game offers a device selector. Map the trigger to fire and A/B to reload or the actions the game needs. By default they send the left, right and middle mouse buttons respectively; see [Default Buttons](#default-buttons).
4. Test aiming and the buttons in the game. Some games have their own calibration or require a particular input mode: follow their instructions. If aiming works on the desktop but not in the game, check the game's input settings before repeating the gun's calibration.

**Try your gun with OpenFIRE ShootingGallery**

After configuring and calibrating your gun, save the settings and close the WebApp. Try **OpenFIRE ShootingGallery**, an arcade mini-game created specifically to test aiming and shooting. Use **Absolute Mouse** mode: with the default button mappings, the trigger fires and A reloads.

[Play online or download for Windows, Linux and macOS](https://alessandro-satanassi.itch.io/openfire-shootinggallery) · [Watch the demo](https://youtu.be/WzNxs4hhthE)

You do not need MAMEHOOKER just to aim and shoot. Set up [game-driven force feedback](#serial-handoff-mame-hooker-mode) afterwards, if you want the recoil, lights and counters to follow the game. For more than one gun, see [Multiple Guns and Multiplayer](#multiple-guns-and-multiplayer).

### Run Modes
Each profile has one of these modes:
1. **Normal** - the position follows every frame of the camera, with no averaging.
2. **Averaging** (**1-Frame Avg** in the WebApp) - the position is the average of the current and the previous frame.
3. **Averaging2** (**2-Frame Avg** in the WebApp) - the position is a weighted average of the current frame and the two previous ones.

The averaging modes slightly reduce jitter without adding noticeable lag. The ESP32 port already filters jitter on its own, so **Normal** is the recommended mode.

### Default Buttons
- Trigger: Left mouse button
- A: Right mouse button (in Low Buttons Mode, Start if pressed off-screen)
- B: Middle mouse button (in Low Buttons Mode, Select if pressed off-screen)
- C/Reload: Mouse button 4 / Side Button 1 / Back
- Pump Action (Cabela's and similar): Right mouse button
- Start: 1 key
- Select: 5 key
- Up/Down/Left/Right: Keyboard arrow keys
- Pedal: Mouse button 4 / Side Button 1 / Back
- Alt Pedal: Mouse button 5 / Side Button 2 / Forward
- C + Start: Esc key
- Home: enter pause mode

**Low Buttons Mode** (**Gun Settings → Input / Output**) is meant for guns with few buttons: when enabled, A and B pressed while aiming off-screen act as Start and Select. Every button can be remapped in the **Button Mapping** tab.

**Analog stick:** with **Analog Stick X** and **Analog Stick Y** assigned in **Board Layout**, the **Analog Stick** box of the **Button Mapping** tab chooses whether the stick works as a gamepad stick, the D-pad or the keyboard arrows. If a direction comes out reversed, for example pushing up moves down, enable **Invert X Axis** (left/right) or **Invert Y Axis** (up/down) and save; the **Gun Tests** tab shows the result straight away.

**Entering pause mode:** press C + Select (default), the *Home* button if you have one, or, if hold-to-pause is enabled, hold the trigger and A **while aiming away from the screen** (pointing at the floor works well).

**Which pause mode is active?** By default the gun uses the **Hotkey** pause mode: once paused, each button or combination listed below does its job directly. To use the **Simple Pause Menu** instead (a list of options scrolled with the buttons, easiest with an OLED display), enable **Simple Pause Menu** in **Gun Settings → UI and UX**. Pausing with Trigger + A needs **Hold to Pause Enabled** in the same group, where you also set the hold time. Save after changing these options.

#### Default Buttons in Pause mode (Hotkey)
- A, B, Start, Select: select a profile
- Start + A: Normal mode (no averaging)
- Start + B: averaging on, switching between the two averaging modes (a serial terminal shows which)
- B + Down: lower the IR camera sensitivity (a serial terminal shows the level)
- B + Up: raise the IR camera sensitivity (a serial terminal shows the level)
- C/Reload: exit pause mode
- Left: rumble on/off *(only without a rumble hardware switch)*
- Right: solenoid on/off *(only without a solenoid hardware switch)*
- Trigger: start calibration
- Start + Select: save settings to the gun's memory
- Select + Up / Select + Down: next / previous output mode (Absolute Mouse, Gamepad right stick, Gamepad left stick). The top line of the OLED display and the LED show the new mode (green: mouse, blue: right stick, cyan: left stick); it lasts until the gun is switched off and is not saved.

#### Controls for Simple Pause Menu
- A or Up: move up
- B or Down: move down
- Trigger: select the option
- C: exit pause mode
  - Holding A or B for half the hold-to-pause time (just over a second with the default 2.5 seconds) also exits the menu.

Options, from first to last before the list starts again:
* **Calibrate** - calibrate the current profile (always the first option)
* **Profile Select** (submenu)
  * Choose profile 1-4 with the navigation buttons and the trigger, or press C to go back.
* **Output Mode** (submenu)
  * Choose Absolute Mouse, Gamepad Right Stick or Gamepad Left Stick with the navigation buttons and the trigger, or press C to go back. The mode in use is marked with an asterisk. It lasts until the gun is switched off and Save Gun Settings does not store it: the startup mode is set in the WebApp.
* **Save Gun Settings** - save settings to the gun's memory
* **Rumble Toggle** - rumble on/off *(when rumble is enabled and no switch is fitted)*
* **Solenoid Toggle** - solenoid on/off *(when the solenoid is enabled and no switch is fitted)*
* **Send Escape Keypress** - send the Esc key to the PC

### How to Calibrate

Calibration teaches the gun where the edges of your screen are, so the pointer lands exactly where you aim. Each profile has its own calibration; do it again after moving the emitters or changing the camera or lens.

**Before you start:** stand in front of the centre of the screen at your usual playing distance (but not closer than the distance below), hold the gun upright without rotating it around the barrel, and aim carefully at each target.

**Distance:** while you calibrate, the camera must see all four emitters even when you aim at the edges and corners of the screen: closer than this the shots at the edges are refused. The table gives the minimum distance from the screen, with about 10% margin, in the worst case (emitters at the corners of the screen, or at the centres of its edges with Diamond). If you play closer, calibrate from this distance and then move closer: the gun adapts to the distance, only near the edges it works with fewer emitters in view. If you cannot calibrate from this distance, use the [tolerant calibration](#tolerant-calibration) of the WebApp.

| 16:9 screen | DFRobot / Wii | PixArt PAJ7025 R2 | PixArt PAJ7025 R3 |
| --- | --- | --- | --- |
| 24" | 2.0 m | 1.8 m | 0.6 m |
| 32" | 2.7 m | 2.3 m | 0.8 m |
| 43" | 3.6 m | 3.2 m | 1.1 m |
| 55" | 4.6 m | 4.0 m | 1.4 m |
| 65" | 5.5 m | 4.8 m | 1.6 m |
| 75" | 6.3 m | 5.5 m | 1.8 m |

For any other screen: its width × 3.8 (DFRobot / Wii), × 3.3 (PAJ7025 R2), × 1.1 (PAJ7025 R3, from the nominal data of its lens).

You can calibrate from the WebApp (or the desktop App), which guides you and checks the IR emitters at every shot, or directly from the gun.

**From the WebApp or the desktop App**

Open the *Calibration Profiles* tab and click the *Calibrate Profile* button of the profile you want. A full-screen window shows ten targets in turn: centre, top edge, bottom edge, left edge, right edge, the four corners (top right, bottom right, bottom left, top left) and centre again. Shoot each target with the trigger. The corners also measure how the emitters sit around the screen and correct small differences in their placement.

- **Crosshair colour:** green when the camera sees all four emitters well, the best moment to shoot; orange when an emitter is weak (the shot is accepted, but a brighter emitter gives a steadier aim); red when an emitter is not seen.
- **Refused shots:** while the crosshair is red the shot is refused and the window explains why. Bring the missing emitter back into view (step back if it leaves the view at the screen edges), or check the emitter, your distance and the [camera sensitivity](#ir-camera-sensitivity), then shoot again. It can happen with a green crosshair too, when an emitter disappears for an instant: hold your aim steady and shoot again.
- **Lightgun rotated too much:** a shot is also refused while the gun is rotated around the barrel beyond about 15 degrees with a 16:9 screen (18 with 4:3), well before it could mix up the emitters, and the WebApp window says so. Hold the gun upright and shoot again.
- **IR LEDs panel**, bottom right: the four emitters in their layout (Square or Diamond), each in the same colour scale as the crosshair; the crosshair takes the colour of the weakest one. An emitter that is not seen is a red dashed circle with a red X.
- **Progress:** ten dots above the title show which target you are on. A brief white flash on the crosshair confirms an accepted shot; the target then glides quickly to the next point. The calibration is not saved yet at this point.
- **Legend**, bottom left: explains signal strength, the size of the IR points and the not-detected symbol.

After the last target the window switches to aim verification: aim around the screen, especially at the edges and corners, and check that the pointer stays on your line of sight. Pull the trigger to accept, press A or B to repeat the calibration, or press C to leave without changes (in the WebApp, ESC on the keyboard works too). Then **save**.

<p align="center">
  <img src="assets/lightgun/docs/img/webapp_calibration_ir.png" alt="Calibration in the WebApp: red crosshair, panel with the four emitters, one of them not seen, and the message that the shot was refused because the camera does not see all four IR emitters" width="70%">
</p>

<a id="tolerant-calibration"></a>
**Tolerant calibration**

If you cannot step back far enough and the shots at the edges keep being refused, tick **Tolerant calibration** below the *Calibrate Profile* buttons before you start. It is off every time the WebApp opens, so the standard calibration stays the default.

- **What it accepts:** the two shots at the centre still need all four emitters. At the four edges two emitters in view are enough (usually the two on the side you are aiming at), and at the corners even fewer. The emitters out of view are rebuilt from the last complete shape seen.
- **Crosshair colour:** at the edges, with fewer than two emitters seen the crosshair turns red; otherwise its colour shows the signal strength, as in the standard calibration (a very weak emitter can turn it red too). At a corner with fewer than two emitters it turns grey instead: you can still shoot and go on, but that corner is not used in the calculation.
- **Checks that stay active:** at the edges, with at least two emitters in view, a shot is refused while the gun is rotated too much around the barrel, while the aim is still far from the target (*aim at the target before shooting*), or while the position has not been updated yet (*keep aiming at the target, then shoot again*; `HOLD AIM STEADY` on the OLED display). If one of these refusals persists while you are aiming at the target, aim towards the centre of the screen for a moment, until the camera sees at least three emitters, then go back to the target (*if it persists, aim towards the centre for a moment, then back at the target*). A shot at a corner is never refused: with fewer than two emitters, or when one of these checks fails, it is accepted, but that corner is not used in the calculation. These checks do not recognise a small offset from the target: aim carefully at each one.
- **Precision:** when the camera sees at least two emitters at the corners too, the result is usually very close to the standard calibration. With fewer corners measured the calibration has less information and can be less precise. When there is not enough data, the verification screen shows *Calibration not completed*: press A or B and repeat it, holding your aim steady before each shot and, if needed, stepping back a little.

Use it only when the standard calibration cannot be completed from your playing position: when it can, the standard one stays the most precise.

**From the gun**

At the first startup after a new or clean installation, pull the trigger once to start the procedure. This first press is not a calibration shot: it is followed by **ten target shots** (centre, top, bottom, left, right, the four corners from top right clockwise, centre), then a trigger press to confirm the aim check. For later calibrations, enter pause mode and select the profile as described below. The calibration from the gun is always the standard one.

1. Select the profile to calibrate, with A/B/Start/Select in Hotkey pause mode or from the Simple Pause Menu, and pull the trigger.
2. Aim at the centre of the screen and pull the trigger while keeping a steady aim.
3. The cursor moves to the four edges in turn: top, bottom, left and right. At each edge it traces a small circle touching the edge: shoot **the point where the circle touches the screen edge**, not the centre of the circle.
4. The cursor then moves to the four corners in turn: top right, bottom right, bottom left and top left. At each corner the small circle touches both edges: shoot **the exact corner of the screen**, where the two edges meet, not the centre of the circle.
5. When the cursor returns to the centre, aim at the centre of its small circle and shoot.
6. The new calibration is applied so you can check it: aim at the edges and corners and see that the pointer stays on your line of sight.
   - Pull the trigger to accept the calibration.
   - Press A or B to start again from step 2.
   - Press C/Reload at any time, or A/B before the final check, to cancel and keep the previous calibration. During the very first calibration after a clean installation the buttons cannot cancel it; in the WebApp, ESC still closes the calibration window.

With an OLED display, the screen below the status bar guides you: a small TV with a crosshair shows where the current target is on your monitor, together with the step (**1/10** to **10/10**), the target (`CORNER` for the four corners) and `SHOOT`. At the end it shows `CHECK AIM`, `TRIGGER: CONFIRM` and `A/B: REPEAT`. The white dots on the display are the emitter positions the gun is tracking; some may be estimated, so four dots do not guarantee that the camera really sees all four emitters. The detailed checks on the emitters (crosshair colour, IR LEDs panel) are only available in the WebApp and desktop App windows, but from the gun too a target shot is refused while the camera does not see all four emitters or while the gun is rotated too much around the barrel: for a few seconds the top line of the display shows `LED NOT SEEN` or `HOLD GUN UPRIGHT` instead of the profile. Bring the emitter back into view (step back if it leaves the view at the screen edges) or hold the gun upright, then shoot again.

The first calibration performed from the gun, when no calibration is stored, is **saved automatically** when you confirm it. A calibration started from pause mode stays active only until you switch the gun off: **save it**, with Start + Select in Hotkey pause mode, with Save Settings in the Simple Pause Menu, or from the WebApp. Otherwise the previous saved calibration is restored at the next startup.

### IR Camera Sensitivity
The camera sensitivity can be adjusted per profile. Keep it as high as possible: too low and the pointer loses precision, too high and the camera may pick up reflections that make the pointer jump. The best value depends on your setup: emitter brightness, distance, camera lens and shiny surfaces nearby.

- **Too low:** the pointer moves in coarse steps, as if it had a low resolution. If this happens at maximum sensitivity, the emitters are not bright enough.
- **Too high:** the pointer jumps around erratically. If it happens only when aiming at certain areas of the screen, the camera is seeing a reflection. Lower the sensitivity one step, or better, remove or cover the reflective surface.

The WebApp's IR test (see [Test Mode](#test-mode)) shows every IR point the camera sees, with its size and brightness, which makes reflections easy to find.

### Profiles
The gun has 4 calibration profiles, each with its own calibration, run mode, IR camera sensitivity and IR layout. Select one from pause mode with its button (A/B/Start/Select) or from the profiles submenu of the Simple Pause Menu. The WebApp's **Calibration Profiles** tab shows and changes every profile setting, including **Sensitivity** and **Run Mode**, which pause mode only reports on a serial terminal. Save after changing them.

### Software Toggles
When no hardware switch is fitted, rumble and solenoid can be switched on and off from pause mode (the board's built-in LED shows the colour):
- Left D-Pad: **Rumble** (salmon) - the motor runs briefly when it is switched on.
- Right D-Pad: **Solenoid** (yellow) - the solenoid fires briefly when it is switched on.

The Simple Pause Menu has the same options. The state is kept when you save and restored at the next start.

#### Saving Settings to Flash
Calibrations, profile settings and gun options such as pin mapping and rumble strength are saved in the gun's memory with Start + Select in Hotkey pause mode, with Save Settings in the Simple Pause Menu, or by saving in the WebApp and waiting for the confirmation. The profile selected when you save becomes the one used at the next start; gun settings (pins, force feedback, etc.) apply to *all profiles*. In the WebApp and the desktop App, **Save and Send Settings** pulses while there are unsaved changes.

#### Test Mode
The WebApp's *Gun Tests* tab shows the inputs live while the gun is connected. A box turns red while its button is pressed, and the **Analog Stick** box shows where the stick points. The **Switch** row shows the Rumble, Solenoid and Autofire switches: green when the switch is on, grey when it is off, dashed when no pin is assigned to it. Buttons and switches follow the **NC** setting, so a normally closed contact looks the same as a normally open one. When a TMP36 is fitted, the temperature is shown next to the switches.

The IR camera test shows the IR points as the camera sees them. Open it from the WebApp's *Gun Tests* tab with **Open IR Camera Tester...**. Use it to align the camera while building the gun, to check that all four emitters are tracked and to find reflections. The test uses the settings stored in the gun, so save any change to the IR layout or the sensitivity before opening it; the shape joining the points (a rectangle for Square, a diamond for Diamond) follows the layout of the current profile.

Each emitter circle shows what the camera measures:
- **Size:** follows the size of the light spot. Moving away from the screen makes it only slightly smaller, because it depends mostly on the LED brightness and the camera optics.
- **Fill:** brightest at the centre and fading towards the edge. A full circle is a bright, well detected LED; an almost empty one is a weak LED close to the detection limit.
- **Dashed circle with a red X:** the camera does not see that emitter; its position is only estimated.

The grey crosshair shows where the gun is aiming and the red circle marks the centre of the four emitters. The legend at the bottom left explains every symbol and underlines the layout in use. Green and cyan only tell the emitters apart; they say nothing about signal quality.

<p align="center">
  <img src="assets/lightgun/docs/img/webapp_ir_test.png" alt="IR camera test in the WebApp: three emitters seen, with circles of different size and brightness, and one emitter not seen, marked with a red X" width="70%">
</p>

The aim test checks the aim, the buttons and the recoil together, on a fullscreen grid with nine targets (centre, edge midpoints and corners). Open it from the *Gun Tests* tab with **Open Aim Test...**, next to the IR camera tester, in the WebApp or in the desktop App. Like the IR camera test, the aim uses the settings stored in the gun, while the solenoid and the rumble follow the App's toggles, unsaved changes included. The red crosshair follows where the gun aims with the calibration of the current profile: it turns orange when the camera sees only two or three emitters and the aim is estimated, and it dims with *IR emitters not seen* or *Aim unavailable* when the aim cannot be used, for example right after the emitters were out of view. **OFF-SCREEN** appears when the gun points outside the screen. The trigger flashes the crosshair, leaves a hit mark that fades in two seconds (only while the aim is valid) and fires the solenoid, or the rumble, if enabled, when the solenoid is disabled; the other buttons show their name around the crosshair. **H** hides the key line, **F** turns the recoil off and on, and **Esc** closes the test.

## Common Problems

- **After the installation the gun does nothing and the pointer does not move:** a new or clean-installed gun waits for its first calibration (the board's RGB LED, if present, blinks orange). Pull the trigger to calibrate, or calibrate from the WebApp; see [First-time Setup](#first-time-setup).
- **The WebApp does not find the gun's port:** use a USB **data** cable (some cables only charge) and Chrome or Edge on a computer; other browsers can use the [offline WebApp](#configuration-with-the-webapp), and for a browser too old for both see the desktop App in [Board Configuration](#board-configuration). On boards with two USB connectors use the one wired to the ESP32-S3's own USB (OTG): on the DevKitC-1, seen from above with the connectors pointing away from you, it is the one on the right, in front of the built-in NeoPixel LED (the board picture in the WebApp's **Board Layout** tab labels it **USB OTG**). Close other WebApp pages, serial monitors and MAMEHOOKER, which can keep the port busy. If the gun was started holding **B**, its serial port is replaced by the offline WebApp network: restart without holding any buttons.
- **WebApp message "Device Error: Camera not available!":** after a clean installation the camera is set to **DFRobot SEN0158 / WiiCam**. With a PAJ7025R2 or R3, select it in **Gun Settings → CAMERA Model**, set its pins in **Board Layout**, then save and restart. Otherwise check the camera power and that its wires are neither swapped nor assigned to other functions.
- **No IR points in the test, or some are missing:** check that the emitters are on and suit the camera (940 nm for DFRobot/Wii, 850 nm for PAJ7025R2/R3), that the camera can see the whole layout, and that the sensitivity is not too low. Save the sensitivity before opening the test.
- **Calibration does not move on to the next target:** in the WebApp or desktop App (red crosshair) and from the gun (`LED NOT SEEN` on the display) a target shot is refused while the camera does not see all four emitters. In the IR LEDs panel, an emitter marked with a red X must come back into view (step back if it leaves the view at the screen edges); also check that emitter, your distance and the [camera sensitivity](#ir-camera-sensitivity). A target shot is also refused while the gun is rotated too much around the barrel (`HOLD GUN UPRIGHT` on the display): hold it upright. If you cannot step back far enough, use the [tolerant calibration](#tolerant-calibration) of the WebApp. See [How to calibrate](#how-to-calibrate).
- **The pointer does not follow the sight:** calibrate again standing in front of the centre of the screen, without rotating the gun, and check that the profile uses the right IR layout (Square or Diamond).
- **The pointer jumps or shakes:** usually a reflection or another light source (window, lamp, shiny surface) seen as an extra IR point. Find it in the [IR test](#test-mode), remove or cover it, or lower the [camera sensitivity](#ir-camera-sensitivity). Calibrate again after moving the emitters.
- **The gun does not pair with the dongle:** plug in the dongle first and wait about 20 seconds, then switch on the gun without its USB cable connected to the computer (with the cable it plays wired). After unplugging or restarting the dongle, switch off the gun and the wireless pedal, if used. Wait until the dongle is ready to pair, then switch on the pedal first (if used) and the gun afterwards. Use one dongle per gun, with lightgun and dongle firmware from the same release ([dongle guide](Dongle_EN)).
- **The gun stops responding after a while and its LED blinks faintly amber:** it is in wireless power saving standby. Pull the trigger to resume. To change the time or disable it, see **Wireless power saving** in [Camera, display and startup settings](#camera-display-and-startup-settings).
- **The wireless pedal is not found:** it works only with a gun playing through the dongle. Enable **Wireless pedal**, leave both wired pedal inputs unmapped and save; switch on the pedal before the gun. After restarting the pedal, restart the gun as well.
- **The OLED display stays blank:** it is disabled by default; enable it as explained in [Camera, display and startup settings](#camera-display-and-startup-settings).
- **The temperature reading is far too high** (for example about 90 °C at room temperature): give the TMP36 its own ground wire to the board, not shared with the camera ([wiring tip](Lightgun_EN#optional-modules)).
- **The wireless connection drops or has a short range:** keep a small clear area around the antenna of the gun's board, with no wires over or right next to it and no metal covering it ([antenna tip](Lightgun_EN#mandatory-components-essentials)); the same applies to a home-made dongle or pedal. Also use solenoid power wires of at least 24 AWG, as thinner wires can cause disconnections.
- **A button always reads as pressed, or a switch works the other way round:** it probably has a normally closed (NC) contact. Tick **NC** next to its pin; see [Normally closed (NC) inputs](#normally-closed-nc-inputs). The **Gun Tests** tab shows each input as the gun reads it.
- **Importing a layout file gives "File Read Error" or "Board Doesn't Match":** the file is damaged, was exported from the original OpenFIRE firmware, or was made for another board. Set the pins again and export a new file; see [Saving the pin layout to a file](#saving-the-pin-layout-to-a-file).
- **The video scope stays on `WAIT`:** it is not receiving its player number from the gun. Check that TX and RX are crossed, that GND is connected and that **Scope UART RX** and **Scope UART TX** are assigned to the right pins in **Board Layout**; see [Video scope](#video-scope).
- **The video scope shows `NO SIGNAL`:** it is paired but the daemon sends no video. On Windows, tick **Screen capture on** in the menu of the daemon's icon, or let the capture start by itself in **Settings > Screen capture**; on Linux and macOS only games that send their video to the daemon are shown.

Some behaviours are limits of the system rather than faults: see [Known Limitations](#known-limitations).

## Known Limitations

- Wireless play needs an ESP32-S3 board; on RP2040 boards the firmware works by USB cable only.
- Up to four guns can play together; each gun playing wirelessly needs its own dongle, and the wireless pedal works only with a gun playing through the dongle.
- The firmware is installed through each device's own USB port, not through the dongle or over Wi-Fi.
- While the gun runs the offline WebApp (B held at startup), its USB serial port, and therefore MAMEHOOKER on that port, is not available until a normal restart.
- The configuration Apps of the original OpenFIRE project do not work with this firmware; use the WebApp or the compatible desktop App (see [Board Configuration](#board-configuration)).

<a id="technical-details--assorted-errata"></a>

## Force Feedback Programs and Multiplayer

### Serial Handoff (Mame Hooker) Mode

Force feedback programs talk to the gun through its USB serial port (or the dongle's), so start the gun normally (not in the offline WebApp mode) and close the WebApp before starting them.

When MAMEHOOKER, or a similar program, sends its start code, the gun hands control of the feedback to it. The board's LED and any *non-static* external NeoPixels turn a mid-intensity white to show it, until the game sends its own LED commands.

If you are new to MAMEHOOKER: **you need a compatible ini file for each game**, and **the gun's COM port must match the player number** (COM1 for P1, COM2 for P2, etc.). Set the COM port in the Windows Device Manager, or on Linux in the Wine registry of the prefix where the game and MAMEHOOKER run. Windows keeps the same COM port for the same gun, even through another USB port or its dongle. [The MAMEHOOKER wiki page explains everything step by step.](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/wiki/MAMEHOOKER_Documentation_EN) On Linux, to use the force feedback of native emulators (currently MAME, Flycast or their RetroArch cores), try [QMamehook](https://github.com/SeongGino/QMamehook).

### Multiple Guns and Multiplayer
To play with several guns on the same computer, assign each one a different player number in the WebApp: P1, P2, P3 or P4. This sets a different Product ID for each gun so programs such as RetroArch and TeknoParrot can distinguish them. You do not need to change the Vendor ID.

1. Connect one gun at a time to the WebApp and open **Gun Settings → TinyUSB Identifier**.
2. Choose the player with the **P1**–**P4** buttons: **P1** for the first gun, **P2** for the second, and so on. After a clean installation every gun is **P1**. **Advanced View** lets you enter a custom Product ID and name instead.
3. Save and restart the gun.

The player number also sets the Start and Select keys (P1: 1 and 5, P2: 2 and 6, P3: 3 and 7, P4: 4 and 8; a custom ID keeps the P1 keys), appears on the OLED displays, on the pedal LEDs and on the video scope, and is the number to use for the MAMEHOOKER COM port (COM1 for P1, COM2 for P2, etc.).

**Wireless play with several guns:** up to four guns can play wirelessly, each with **its own dongle** and, if you like, its own wireless pedal; each dongle pairs with one gun only. It does not matter which dongle a gun pairs with: the dongle takes on the identity of the gun (name, player number and USB serial number), so the computer always sees P1 as P1. Pairing and radio channels are automatic; there is nothing to set.

If you like, set up one gun at a time: plug in the first dongle, wait about 20 seconds, switch on the first pedal and then the first gun, then do the same for the next one. This way each dongle picks its channel taking into account the interference of the dongles and guns already in use, and each pedal pairs with the intended gun, since a pedal pairs with the first gun that looks for it.
