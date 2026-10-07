# OpenFIRE - The Enclosed Instruction Book!

*... adapted for ESP32 7.0.0 from the original [OpenFIRE](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware/blob/OpenFIRE-dev/OpenFIREmain/README.md) project repository:*

## Table of Contents:
 - [IR Emitter Setup](#ir-emitter-setup)
 - [Board Configuration](#board-configuration)
   - [Configuration with the WebApp](#configuration-with-the-webapp)
   - [Special boot modes](#special-boot-modes)
   - [Camera, display and startup settings](#camera-display-and-startup-settings)
 - [First-time Setup](#first-time-setup)
 - [Operations Manual](#operations-manual)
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
 - [Technical Details & Assorted Errata](#technical-details--assorted-errata)
   - [Serial Handoff (Mame Hooker) Mode](#serial-handoff-mame-hooker-mode)
   - [Multiple Guns and Multiplayer](#multiple-guns-and-multiplayer)

## IR Emitter setup

The IR emitters can be arranged in either two ways:

 - **Square / rectangular layout:** two LEDs at the top and two at the bottom of the display, aligned in two columns. The recommended arrangement uses two pairs centered on the top and bottom edges to form a vertical rectangle (width smaller than height), as illustrated by the alignment assistant. A wider rectangle with the four LEDs at the screen corners is also supported. Avoid a perfect square.
 - **Diamond layout:** one LED at the center of each of the four sides of the display (top, bottom, left and right), not at the corners.

**Moving Square emitters to the screen corners:** keep **Square** selected in the calibration profile and perform a **new calibration**, then save. You do not need to choose a separate vertical/horizontal variant: the firmware derives that distinction from the calibration data. This automatic handling applies within Square; it does not replace the choice between Square and Diamond.

Use **940 nm IR emitters for DFRobot/Wii** and **850 nm for PAJ7025R2/R3**. Match the emitters to your camera; more sensitivity cannot compensate for an unsuitable wavelength or placement.

With a DFRobot/Wii camera and a small PC monitor, you can use 2 Wii sensor bars; one on top of your screen and one below. However, if you're playing on a TV, you should consider building or buying a set of high power black IR LEDs and arranging them like (larger) sensor bars at the top and bottom of the display.

The **OpenFIRE ESP32 WebApp** has an alignment assistant that can be used to help align your emitters to the display (by selecting ***Help->Open IR Emitter Alignment Assistant***, or the **Emitter Alignment** button in the menu bar).

<table>
  <tr>
    <td valign="middle" width="33%">
      <a href="assets/lightgun/docs/img/IR_Emitter_app_001.png">
        <img src="assets/lightgun/docs/img/IR_Emitter_app_001.png">
      </a>
    </td>
    <td valign="middle" width="33%">
      <a href="assets/lightgun/docs/img/IR_Emitter_app_002.png">
        <img src="assets/lightgun/docs/img/IR_Emitter_app_002.png">
      </a>
    </td>
    <td valign="middle" width="33%">
      <a href="assets/lightgun/docs/img/IR_Emitter_monitor.jpeg">
        <img src="assets/lightgun/docs/img/IR_Emitter_monitor.jpeg">
      </a>
    </td>
  </tr>
</table>

## Board Configuration

The official configuration tool for OpenFIRE ESP32 7.0.0 is the **OpenFIRE ESP32 WebApp**. It configures pins, buttons, camera, calibration profiles and force feedback, and provides input and IR tests. The online WebApp needs a browser with Web Serial, such as Chrome or Edge on a computer; with other browsers (for example Firefox, Safari or phone browsers) use the [offline WebApp](#configuration-with-the-webapp) stored in the gun, which does not need Web Serial and works with current browsers, including on a phone.

If you prefer a program to install, or your browser is too old to open either WebApp, a compatible desktop App, derived from the App of the original OpenFIRE project, can be downloaded from the [Tools page](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-Tools/?lang=en), also reachable from the [project hub](https://alessandro-satanassi.github.io/OpenFIRE-ESP32/?lang=en); it does not depend on the browser, but it does need an operating system supported by the App. Use the **OpenFIRE App CUSTOM for ESP32 7.x firmware** section: the other App builds on that page, including those of the original project, use the previous configuration protocol and are not compatible.

Connecting the App puts the gun into *Docked* configuration mode. Save your changes and wait for confirmation before disconnecting or switching off. If an operation fails, follow the displayed recovery instructions and verify the settings after reconnecting; do not assume an unconfirmed save succeeded.

<a id="configuration-with-the-webapp"></a>

### Configuration with the WebApp

**Online, from a computer:**

1. Start the lightgun normally, without holding a boot combination. Connect its USB OTG port with a data cable, or connect the paired wireless dongle.
2. Open the [WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/) in a browser supporting Web Serial, such as Chrome or Edge on a computer.
3. Connect and authorize the lightgun's serial port (or the paired dongle's port). The launcher identifies the firmware and opens the corresponding published WebApp.
4. Configure, calibrate and test the gun. Save before disconnecting. Close other configuration pages and serial applications that might be using the same device.

**Offline, using the WebApp stored in the lightgun:**

Start with **B held for about 2 seconds**, as explained below. Internet access and a downloaded configuration App are not required.

- **Wi-Fi, including phones:** join **OpenFIRE_Config**. If a welcome page appears, accept using this network even without Internet (on some Android phones: the menu option to use the network as it is). Then open your **normal browser**, not the welcome window, and enter **http://openfire.local/** or **http://192.168.4.1/**. If the name does not resolve, use the IP address. The welcome page is deliberately simple because some phones use a limited captive-portal browser.
- **USB OTG network:** on a computer whose operating system supports USB NCM, connect the lightgun directly and open **http://192.168.7.1/**. **http://openfire** or **http://openfire.local/** may also work, depending on name resolution. Wi-Fi is not required for this path.
- **Wireless gun:** when running on battery, keep the dongle connected and paired; it carries the game inputs while the phone/computer accesses the gun's Wi-Fi network. The dongle's serial port remains available.
- **USB limitation:** in this special mode, the lightgun's USB network replaces its serial port. HID pointing still works, but the gun's USB serial connection, online Web Serial configuration and serial tools such as MAMEHOOKER are unavailable until a normal restart.

Use one configuration page at a time. Once finished, save, disconnect the App and **restart without holding any buttons** to return to normal operation.

<a id="special-boot-modes"></a>

### Special boot modes

Press the lightgun buttons **before powering on or resetting**, and keep them held for about **2 seconds**, until the requested mode starts. These shortcuts require a lightgun already running the 7.0.0 firmware and correctly mapped, working buttons.

| Buttons held at startup | Result |
| --- | --- |
| None | Normal operation. |
| **Trigger + A** | Firmware update mode; the OLED, if fitted, shows **Ready for firmware update**. Connect the lightgun's own USB OTG port and use the [Web Flasher](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/). |
| **B** | Starts the integrated offline WebApp over Wi-Fi and, with a USB cable, USB NCM. On the OLED, the top bar is inverted and shows a gear icon. |

Firmware update takes priority if both combinations are held. **A/B are the lightgun's mapped buttons, not the board's physical BOOT button.** On a blank board, an older firmware or when the shortcuts cannot work, use the board's physical BOOT/RESET procedure instead. On a lightgun running 7.0.0 normally, the Web Flasher can also switch it to flashing mode by itself, and the WebApp can do the same with **Restart Microcontroller in Firmware Update Mode** in the *Gun Tests* tab. After this software restart the serial port changes: start the installation again and select the new port. The firmware cannot be flashed through the wireless dongle or the Wi-Fi configuration page.

For installation, select the image matching the **board and flash/PSRAM variant**, not the camera. A normal update and a clean installation use the same image; a clean installation erases all settings and calibration. When moving from 6.2.1 to 7.0.0, a clean installation is recommended: note your existing settings first, then configure and calibrate again.

### Camera, display and startup settings

- **Camera:** in **Gun Settings → CAMERA Model**, choose **DFRobot SEN0158 / Wii**, **PAJ7025R2** or **PAJ7025R3** to match the installed hardware (enable **Unlock CAMERA Modification** if the controls are locked). Also set the communication pins in **Board Layout**: SDA/SCL for I2C, or RX (MISO), TX (MOSI), SCK and CSn for SPI. These are signal connections, in addition to power and ground. Save to apply the selection; recalibrate after changing the camera, lens or emitter placement. R3's wider lens helps at shorter distances, but is not a guarantee of better accuracy or greater range. After a clean installation the selected camera is **DFRobot SEN0158 / Wii**: with a PAJ7025R2 or R3, select it and set its SPI pins before calibrating, otherwise the WebApp may report **Device Error: Camera not available!**
- **OLED display:** the display is disabled by default. Enable **Enable OLED Display (SSD1306 128x64)** in **Gun Settings → I2C Peripherals** and, in **Board Layout**, assign **Peripherals SDA** and **Peripherals SCL** to the pins the display is wired to; then save and restart. If the display stays blank, try **Use Alternative Device Address**.
- **Startup mode:** choose **Absolute Mouse** (default), **Gamepad (right stick)** or **Gamepad (left stick)** in **Gun Settings → Input / Output**, then save. This selects the output used at the next normal startup; serial game commands can still change it during play.
- **Wireless pedal** (**Gun Settings → Input / Output**): enable this option only if you use that accessory, with both wired pedal inputs unmapped. Otherwise disable it to avoid an unnecessary pedal search at startup. A mapped wired pedal takes precedence. The wireless pedal works only when the gun is connected through the dongle; with the gun connected to the computer by USB cable, use a wired pedal.

## First-time Setup
After flashing a new board, or after a clean installation, the gun has no calibration yet. It waits for the first calibration and does not move the pointer; the board's RGB LED, if present, blinks orange.

1. Connect the gun to the WebApp. If you use custom pins, map at least the *Trigger* and *Button A* in *Board Layout*; select your camera and check the buttons in the *Gun Tests* tab, then save.
2. Start the calibration with any of the *Calibrate Profile* buttons in the *Calibration Profiles* tab, or pull the trigger to run the standalone calibration (see [How to Calibrate](#how-to-calibrate)).
3. Save the calibration.

If the camera is not available (for example because the wrong model is selected), pulling the trigger does not start the calibration: correct the camera settings in the WebApp first.

## Operations Manual
By default, the light gun operates as an absolute positioning mouse (like a stylus!) until the button/combination is pressed to enter pause mode. A different output can be selected with the saved **Startup mode** setting. Alternatively, the gun can be signaled to output using its corresponding HID Gamepad device using a Serial Feedback Distributor program such as MAMEHOOKER - see the [Serial Handoff](#serial-handoff-mame-hooker-mode) section for more info.

**How the computer sees the gun:** the lightgun, or its dongle, is recognised as standard USB devices (an absolute-positioning mouse, a keyboard and a gamepad), so no drivers are needed and games and emulators can use it like any mouse or controller. To make the solenoid, rumble, LEDs and OLED counters follow what happens in the game, you also need a force feedback program such as MAMEHOOKER (see [Serial Handoff](#serial-handoff-mame-hooker-mode)); without it, force feedback reacts only to the trigger.

Any serial terminal (Arduino IDE's Serial Monitor, *PuTTY,* *screen,* etc.) can be used to see information while the gun is paused and during standalone calibration.

Note that the buttons in pause mode (and to enter pause mode) activate when the last button of the combination releases. This is used to detect and differentiate button combinations vs a single button press.

* Note: At its peak, the mouse position updates at 209Hz (both over USB and wireless), or roughly every ~4.8ms, so it is extremely responsive.

### Run modes
The gun has the following modes of operation:
1. Normal - The mouse position updates from each frame from the IR positioning camera (no averaging)
2. Averaging - The position is calculated from a 2 frame moving average (current + previous position)
3. Averaging2 - The position is calculated from a weighted average of the current frame and 2 previous frames
4. Processing - Test mode for use with the WebApp (this mode is prevented from being assigned to a profile)

The averaging modes are subtle but do reduce the motion jitter a bit without adding much if any noticeable lag.

> The ESP32 port of OpenFIRE automatically incorporates advanced anti-jitter algorithms, so it is recommended to use **Normal** mode.

### Default Buttons
- Trigger: Left mouse button
- A: Right mouse button (In low buttons mode, Start if pressed offscreen)
- B: Middle mouse button (In low buttons mode, Select if pressed offscreen)
- C/Reload: Mouse button 4/Side Button 1/Back
- Pump Action (Cabela's or alike): Right mouse button
- Start: 1 key
- Select: 5 key
- Up/Down/Left/Right: Keyboard arrow keys
- Pedal Main: Mouse button 4/Side Button 1/Back
- Alt Pedal: Mouse button 5/Side Button 2/Forward
- C + Start: Esc key

**Low Buttons Mode** (**Gun Settings → Input / Output**) is meant for guns with few buttons: when it is enabled, A and B pressed while pointing off-screen act as Start and Select.

Pause mode can be entered by either pressing C + Select by default, pressing the *Home Button* if used in current pin layout, or *holding the trigger plus the A Button with **no IR points in sight*** if hold-to-pause is enabled - pointing the gun towards the ground is recommended here.

**Which pause mode is active?** By default the gun uses the **Hotkey** pause mode: once paused, each button or combination listed below performs its function directly. To use the **Simple Pause Menu** instead (a list of options scrolled with the buttons, easiest to use with an OLED display), enable **Simple Pause Menu** in **Gun Settings → UI and UX**. Entering pause by holding Trigger + A requires **Hold to Pause Enabled** in the same group, where the hold time is also set. Save after changing these options.

#### Default Buttons in Pause mode (Hotkey)
- A, B, Start, Select: select a profile
- Start + A: Normal gun mode (averaging disabled)
- Start + B: Normal gun with averaging, switch between the 2 averaging modes (use serial monitor to see the setting)
- B + Down: Decrease IR camera sensitivity (use a serial monitor to see the setting)
- B + Up: Increase IR camera sensitivity (use a serial monitor to see the setting)
- C/Reload: Exit pause mode
- Left: Toggle Rumble *(when no rumble switch is detected)*
- Right: Toggle Solenoid *(when no solenoid switch is detected)*
- Trigger: Begin calibration
- Start + Select: save settings to non-volatile flash storage space

#### Controls for Simple Pause Menu
- A or Up: Navigate Cursor Up
- B or Down: Navigate Cursor Down
- Trigger: Select option
- C: Exit pause mode
  - Holding A or B for half the duration of the hold-to-pause time (so ~2s by default) will also exit the simple pause menu.
Available options in simple pause menu are as follows, from first option to last before rolling back:
* Calibrate current profile (always the initial option)
* Switch profiles (submenu)
  * Select from profile 1-4 using the navigation buttons/trigger to select, or press C to back out.
* Save settings to non-volatile memory
* Toggle Rumble *(when rumble is enabled & no switch is detected)*
* Toggle Solenoid *(when solenoid is enabled & no switch is detected)*
* Send escape key signal to the PC

### How to calibrate
##### These instructions apply to the standalone on-board calibration process; the Calibration screens in the OpenFIRE WebApp have a similar procedure with more info to guide the user through the process.

**Before you start:** stand in front of the centre of the screen, hold the gun without rotating it around the barrel, and aim carefully at each target. In the WebApp and desktop App, this posture reminder stays above the bottom instructions throughout calibration, including final aiming verification.

1. Select the profile to calibrate - either through pressing A/B/Start/Select in the Hotkey Pause Mode, or selecting in the Simple Pause Menu - and pull the trigger to begin calibration. Alternatively, calibration can be started from the WebApp (*Calibration Profiles* tab, *Calibrate Profile* buttons). 
2. Aim at the centre of the screen and pull the trigger while keeping a steady aim.
3. The cursor moves to the four edges of the screen: top, bottom, left, right. At each edge it draws a small circle tangent to the edge. Shoot the point where the circle touches the screen edge, **not the centre of that circle**.
4. When the cursor returns to the centre of the screen, aim at the centre of its small circle and shoot to finish calibration.
5. The new calibration profile will be applied and you'll be able to test the tracking. A good sign of a good calibration is maintaining as close to line-of-sight accuracy as possible when aiming at the screen edges and corners.
   - If the calibration is good, pull the trigger to confirm.
   - If you want to start calibration over, press the A or B button in cali verification to restart from the center point in Step 2.
   - Calibration can be canceled outright by pressing C/Reload at any time, or the A/B buttons any time before cali verification (during the first calibration after a clean installation, these buttons do not cancel the procedure; in the WebApp or desktop App, you can still cancel by closing the calibration window).

**Moving cursor in standalone calibration.** By default, the mouse pointer continuously traces a small circle while waiting for each target shot. At the centre of the screen, aim at the centre of the circle; at the four edges, aim at its point of contact with the edge. The animation stops while travelling to the next target and during final aiming verification. It does not change the calibration calculations or the calibration interface in the WebApp or desktop App.

**Calibration guidance on the OLED.** If an SSD1306 display is fitted and enabled, the top status bar remains visible and the area below guides calibration. The display instructions are always in English.

- **Where to aim:** a small TV outline and crosshair indicate the target position on your monitor, not your live aim. Progress runs from **1/6** to **6/6**, in this order: `CENTER`, `TOP`, `BOTTOM`, `LEFT`, `RIGHT`, `CENTER` (final centre). `SHOOT` tells you to shoot the target.
- **Final verification:** after the sixth target, `CHECK AIM` asks you to check your aim on the monitor. `TRIGGER: CONFIRM` means pull the trigger to confirm; `A/B: REPEAT` means press A or B to repeat calibration.
- **IR points:** white points remain visible over the instructions during calibration and verification. They show both detected and reconstructed emitter positions, without distinguishing between them: four points do not necessarily mean that all four emitters are actually visible to the camera.

These are visual aids only: the calibration sequence, buttons and saving procedure described in this guide are unchanged.

**Calibration from the WebApp or the desktop App.** With firmware 7.0.0, the calibration window started from the WebApp (or from the compatible desktop App) also checks the IR emitters before every target shot:
- **Crosshair colour:** red when the camera does not see all four emitters; otherwise it follows the brightness of the weakest emitter on a continuous scale, from red through orange and a light yellow-green to full green, without sudden changes.
- **Crosshair highlight:** a thin dashed outer ring slowly rotates in the same dynamic colour as the crosshair, without pulsing or changing brightness. The original crosshair stays still and keeps its size and position, also at the screen edges. The coloured outer ring is absent during aiming verification and stays still in the WebApp when the system asks for reduced motion.
- **Progress:** six dots above the stage title represent the targets: centre, top, bottom, left, right, final centre. Completed targets are filled grey, the current one is green and the others are outlined grey. This green indicates progress, not IR quality. The titles run from “Calibration: step 1 of 6” through “Calibration: step 6 of 6”, including the initial centre shot; all six dots are filled during “Verify aiming:”.
- **Shot accepted:** a solid, stationary white ring briefly flashes around the target just acquired (about 120 ms). The crosshair stays there until the flash ends, then moves to the next target. The last centre also receives this confirmation before the crosshair follows the aiming cursor in verification. The progress dots do not flash. With reduced motion, the WebApp shows the white ring without fading, for the same duration. Rejected shots and resets do not trigger it. It confirms the target was acquired, not that the calibration was saved: verify your aim, confirm with the trigger, then save the settings as described below.
- **Emitters panel:** a square with rounded corners in the bottom right corner, labelled “IR LEDs” at its centre, showing the four emitters in their layout (Square or Diamond). Size and fill of each circle follow the camera as in the [IR test](#test-mode); each emitter seen has the same colour scale as the crosshair, from its own brightness, and the crosshair follows the weakest one. An emitter that is not seen is a red dashed circle with a red X.
- **Shots refused:** a target shot (centre, the four edges and the final centre) is refused only while the camera does not see all four emitters (red crosshair). Calibration then does not move on and the window explains why: check the emitters, your distance and the [camera sensitivity](#ir-camera-sensitivity), then shoot again. The final confirmation in the verification step is not checked. A weak emitter (orange crosshair) does not stop calibration, but the most reliable result comes with a green crosshair.

The **legend in the bottom left corner**, shown throughout the procedure including aiming verification, explains the IR signal intensity (Weak → Strong), the size of the IR point (Small → Large), and the red dashed circle with an X (IR not detected). The crosshair colour indicates the emitter with the weakest signal; all four emitters must be detected to acquire each target. The legend uses a normal typeface and does not change how calibration works.

The calibration started from the gun itself (pause mode) works as before, without these checks.

<p align="center">
  <img src="assets/lightgun/docs/img/webapp_calibration_ir.png" alt="Calibration in the WebApp: red crosshair, panel with the four emitters, one of them not seen, and the message that the shot was refused because the camera does not see all four IR emitters" width="70%">
</p>

Remember to save your calibration and current profile afterwards, either by saving from the WebApp, pressing Start+Select in Hotkey Pause Mode, or selecting the third "Save Settings" option in the Simple Pause Menu.

### IR Camera Sensitivity
The IR camera sensitivity can be adjusted. It is recommended to adjust the sensitivity as high as possible. If the IR sensitivity is too low then the pointer precision can suffer. However, too high of a sensitivity can cause the camera to pick up unwanted reflections that will cause the pointer to jump around. It is impossible to know which setting will work best since it is dependent on the specific setup. It depends on how bright the IR emitters are, the distance, camera lens, and if shiny surfaces may cause reflections.

A sign that the IR sensitivity is too low is if the pointer moves in noticeable coarse steps, as if it has a low resolution to it. If you have the sensitivity level set to max and you notice this, the IR emitters may not be bright enough.

A sign that the IR sensitivity is too high is if the pointer jumps around erratically. If this happens only while aiming at certain areas of the screen, this is a good indication that a reflection is being detected by the camera. If the sensitivity is at max, step it down to high or minimum. Obviously, the best solution is to eliminate the reflective surface. The WebApp's IR test (see [Test Mode](#test-mode)) can help diagnose this problem: it displays the IR points seen by the camera, including how large and bright each one is.

### Profiles
The main OpenFIRE builds are configured with 4 calibration profiles available. Each profile has its own calibration data, run mode, and IR camera sensitivity settings. Each profile can be selected from pause mode by pressing the associated button (A/B/Start/Select), or selecting them via the profiles submenu in simple pause menu. In the WebApp, the **Calibration Profiles** tab shows and changes the settings of every profile, including **Sensitivity** and **Run Mode**: this is the easiest way to check them, since in pause mode they are only reported on a serial monitor. Save after changing them.

### Software Toggles
Hardware features can be toggled at runtime, even without hardware switches defined!

While in pause mode, the toggles are as follows (color indicating what the board's builtin LED lights up with):
- Left D-Pad: **Rumble Toggle** (Salmon) - Enables/disables the rumble functionality. When enabled, the motor will engage for a short period.
- Right D-Pad: **Solenoid Toggle** (Yellow) - Enables/disables the solenoid force feedback. When enabled, the solenoid will engage for a short period.
These can also be done from the respective setting in the Simple Pause Menu.

The current state of these settings is saved when committed to, and pulled from flash storage space at boot.

#### Saving Settings to Flash
The calibration data, profile settings, and extended gun options like custom pins mapping and rumble intensity, can be saved in non-volatile memory by pressing Start + Select while the gun is in Hotkey Pause Mode (or using Save Settings in the Simple Pause Menu), or by saving and receiving confirmation in the WebApp. The currently selected calibration profile is saved as the default for when the light gun is plugged in - gun settings (pins mapping, force feedback, etc.) applies to *all profiles.* In the WebApp and in the desktop App, **Save and Send Settings** pulses while there are unsaved changes, as a reminder to save.

#### Test Mode
Test Mode shows the IR points as seen by the camera. Open it from the WebApp's *Gun Tests* tab with **Open IR Camera Tester...**. It is very useful for aligning the camera when building your light gun, for testing that the camera tracks all 4 points properly, and for spotting possible reflections. The validity of the test points shape (rectangle in Square layout, diamond in Diamond layout) depends on the current profile used and its IR layout setting. Save any change to the IR layout or camera sensitivity before opening the test: the test uses the settings stored in the gun.

With firmware 7.0.0, each emitter circle also shows what the camera measures:
- **Size:** follows the size of the light spot seen by the camera. Moving away from the screen usually makes it only slightly smaller, because the spot size depends mostly on the LED brightness and on the camera optics.
- **Fill:** brightest at the centre (peak brightness of the spot) and fading towards the edge (average brightness). A full circle means a bright, well detected LED; an almost empty circle means a weak LED close to the detection limit.
- **Dashed circle with a red X:** that emitter is not seen by the camera; its position is only estimated.

The gray crosshair shows where the gun is aiming and the red circle marks the centre of the four emitters. The bottom-left legend explains the symbols, brightness and size of the IR points; the layout used by the test (Square or Diamond) is underlined. Green and cyan identify emitter positions, not signal quality. With the DFRobot/Wii camera, size and brightness come from the camera's full data format and are converted to the same scale. With older firmware the classic emitter circles are shown.

<p align="center">
  <img src="assets/lightgun/docs/img/webapp_ir_test.png" alt="IR camera test in the WebApp: three emitters seen, with circles of different size and brightness, and one emitter not seen, marked with a red X" width="70%">
</p>

## Common Problems

- **After the installation the gun does nothing and the pointer does not move:** a new or clean-installed gun waits for its first calibration (the board's RGB LED, if present, blinks orange). Pull the trigger to calibrate, or calibrate from the WebApp; see [First-time Setup](#first-time-setup).
- **The WebApp does not find the gun's port:** use a USB **data** cable (some cables only charge) and a computer browser with Web Serial, such as Chrome or Edge. Browsers without Web Serial (for example Firefox, Safari or phone browsers) can use the [offline WebApp](#configuration-with-the-webapp) stored in the gun; for a browser too old for both, see the desktop App in [Board Configuration](#board-configuration). On boards with two USB connectors, use the one connected to the ESP32-S3's own USB (OTG): on the DevKitC-1, seen from above with the connectors pointing forward, it is the one on the right, in front of the built-in NeoPixel LED (the board picture in the WebApp's **Board Layout** tab labels it **USB OTG**). Close other WebApp pages, serial monitors and MAMEHOOKER, which can keep the port busy. If the gun was started holding **B**, its serial port is replaced by the offline WebApp network: restart without holding any buttons.
- **WebApp message "Device Error: Camera not available!":** after a clean installation the camera model is **DFRobot SEN0158 / Wii**. With a PAJ7025R2 or R3, select it in **Gun Settings → CAMERA Model**, set its SPI pins in **Board Layout**, then save and restart. Otherwise check the camera power and that its wires are not swapped or assigned to other functions.
- **No IR points in the test, or some are missing:** check that the emitters are on and suit the camera (940 nm for DFRobot/Wii, 850 nm for PAJ7025R2/R3), that the camera can see the whole emitter layout, and that the camera sensitivity is not too low. Save the sensitivity before opening the test.
- **Calibration does not move on to the next target:** in a calibration started from the WebApp or the desktop App, a target shot is refused while the camera does not see all four emitters (red crosshair). Look at the emitters panel in the bottom right corner: an emitter marked with a red X must come back into the camera view (step back if it leaves the view at the screen edges); check also the emitter, the distance and the [camera sensitivity](#ir-camera-sensitivity). An emitter shown in orange is weak: the shot is accepted, but improving it gives a steadier aim. See [How to calibrate](#how-to-calibrate).
- **The pointer jumps or shakes:** usually a reflection or another light source (window, lamp, shiny surface) seen as an extra IR point. Look for it in the [IR test](#test-mode), remove or cover it, or lower the [camera sensitivity](#ir-camera-sensitivity). Recalibrate after moving the emitters.
- **The gun does not pair with the dongle:** plug in the dongle first and wait about 15 seconds, then switch on the gun while it is not connected to the computer by USB (with USB it works wired). After unplugging or restarting the dongle, restart the gun as well. Use one dongle for each gun, and lightgun and dongle firmware from the same release ([dongle guide](Dongle_EN)).
- **The wireless pedal is not found:** it works only with a gun connected through the dongle. Enable **Wireless pedal**, leave both wired pedal inputs unmapped and save; switch on the pedal before the gun. After restarting the pedal, restart the gun as well.
- **The OLED display stays blank:** the display is disabled by default; enable it as explained in [Camera, display and startup settings](#camera-display-and-startup-settings).
- **The temperature reading is far too high** (for example about 90 °C at room temperature): give the TMP36 its own ground wire to the board, not shared with the camera ([wiring tip](Lightgun_EN#optional-modules)).
- **The wireless connection drops or has a short range:** keep a small clear area around the antenna of the gun's board, with no wires over or right next to it and no metal parts covering it ([antenna tip](Lightgun_EN#mandatory-components-essentials)); the same applies to a home-made dongle or pedal. Also use solenoid power wires of at least 24 AWG, as thin wires can cause disconnections.

Some behaviours are limitations of the system rather than faults: see [Known Limitations](#known-limitations).

## Known Limitations

- The refined tracking applies to the Square layout; the Diamond layout uses the original OpenFIRE tracking.
- Wireless play requires an ESP32-S3 board; on RP2040 boards the firmware works by USB cable only.
- Up to four guns can be used together; each needs its own dongle, and the wireless pedal works only with a gun connected through the dongle.
- The firmware is installed through each device's own USB port, not through the dongle or the Wi-Fi configuration page.
- In the offline WebApp mode over USB, the gun's USB serial port, and therefore MAMEHOOKER, is unavailable until a normal restart.
- Configuration Apps for firmware older than 7.0.0, including those of the original OpenFIRE project, are not compatible; use the WebApp or the compatible desktop App (see [Board Configuration](#board-configuration)).

## Technical Details & Assorted Errata

### Serial Handoff (Mame Hooker) Mode

Use normal startup for the gun’s USB serial port; it is replaced by USB networking in the special offline WebApp mode. Disconnect the configuration App before using the same port for MAMEHOOKER.
The gun will automatically hand off control to an instance of Mame Hooker that's connected once a start code has been detected! If available, the onboard LED and any *non-static* external NeoPixels will change to a mid-intensity white to signal serial handoff mode (unless any LED events trigger it to change, which will follow those thereafter).

If you aren't already familiar with Mame Hooker, **you'll need compatible inis for each game you play** and **the gun's COM port should be set to match the player number** (COM1 for P1, COM2 for P2, etc.)! COM port assignment can be done in Windows via the Device Manager, or Linux via settings in the Wine registry of the prefix your game/Mame Hooker is started in. [Consult the wiki page on MAMEHOOKER for more information!](MAMEHOOKER_Documentation_EN) For Linux users wanting to use their gun with native emulators' force feedback (currently MAME, Flycast, or their RetroArch ports), consider trying [QMamehook](https://github.com/SeongGino/QMamehook).

### Multiple Guns and Multiplayer
To play with two (or more) OpenFIRE guns on the same computer, each gun must report a different identity. If several devices share the same name and/or Product/Vendor ID (the **USB Implementer's Forum (USB-IF) identifiers**), applications that read individual mouse devices, such as RetroArch and TeknoParrot, cannot tell them apart.

1. Connect one gun at a time to the WebApp and open **Gun Settings → TinyUSB Identifier**.
2. Choose the player number with the **P1**–**P4** buttons: **P1** for the first gun, **P2** for the second, and so on. After a clean installation every gun is **P1**. **Advanced View** lets you enter a custom Product ID and name instead.
3. Save and restart the gun.

The player number also changes the Start and Select keys (P1: 1 and 5, P2: 2 and 6, P3: 3 and 7, P4: 4 and 8; a custom ID keeps the P1 keys), is shown on the OLED displays and by the pedal LEDs, and is the number to use for the MAMEHOOKER COM port (COM1 for P1, COM2 for P2, etc.).

**Wireless play with several guns:** up to four guns can be used wirelessly, each with **its own dongle** and, if you want, its own wireless pedal; each dongle pairs with one gun only. It does not matter which dongle a gun pairs with: the dongle takes on the identity of the gun (name, player number and USB serial number), so the computer always sees P1 as P1. Pairing and the choice of radio channel are automatic, and the dongles may end up on the same channel or on different ones: there is nothing to set.

If you like, set up one gun at a time: plug in the first dongle, wait about 15 seconds, switch on the first gun and its pedal, then do the same for the next one. Each dongle then chooses its channel taking into account any interference, including that produced by the dongles and guns already in use, and each wireless pedal pairs with the intended gun, because a pedal pairs with the first gun that searches for it. This is a recommendation, not a requirement.
