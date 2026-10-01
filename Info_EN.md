# Info, Community & Support
---

- [Community and Support](#community-support-english)
- [Sponsorship & Support](#sponsor-english)
- [Credits & Acknowledgments](#credits-english)
- [License, Commercial Use, and Forks](#license-english)

---

<a id="community-support-english"></a>
## Community and Support

Depending on the type of support you need, you can join two different Discord communities:

* **Official OpenFIRE Server:** The main hub for the firmware. If you have questions about the software, technical issues, or want to follow the updates, this is the right place. **Make sure to visit the `#software-ports` channel**, where we specifically discuss this ESP32 port!
<br><a href="https://discord.gg/G8XMdCR5pf"><img src="https://img.shields.io/badge/Discord-OpenFIRE%20Official-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="OpenFIRE Discord"></a>

* **DIY Lightgun Builders:** The perfect place if you need advice on hardware construction, 3D printing, soldering, or if you simply want to show off your finished PICON-AS (inside this server you will also find a channel dedicated to the **`#Picon-AS`**).
<br><a href="https://discord.gg/8fm4YUxEsa"><img src="https://img.shields.io/badge/Discord-Hardware%20&%20Builds-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Builders Discord"></a>

**Useful Resources and Websites:**
In addition to the Discord servers, you can check out the following websites:
* [OpenFIRE ESP32 Hub](https://alessandro-satanassi.github.io/OpenFIRE-ESP32/?lang=en)
* [OpenFIRE ESP32 WebApp (configuration)](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en)
* [OpenFIRE Firmware (Official Site)](https://openfirelightgun.org/)
* [OpenFIRE ESP32 Tools (Download OpenFIRE-App and Web Flasher)](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-Tools/?lang=en)
* [DIY Lightgun](https://diylightgun.com/lightguns/?pt=lightgun)
* [Picon-AS (Picon-AS lightgun website)](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/)

**Related GitHub Repositories:**
* [OpenFIRE Firmware ESP32 (This repository)](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32)
* [OpenFIRE Firmware (Original RP2040)](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware)
* [OpenFIRE App (original project reference, not the ESP32 configuration App)](https://github.com/TeamOpenFIRE/OpenFIRE-App)
* [OpenFIRE Boards (For developers wanting to add a new board to the project)](https://github.com/TeamOpenFIRE/OpenFIRE-Boards)

<a id="sponsor-english"></a>
## Sponsorship & Support

A special thanks to **[PCBWay](https://www.pcbway.com)** for sponsoring the hardware development of this project. Their professional PCB manufacturing service has been fundamental in transforming our schematics into reliable, high-quality physical boards.

We chose PCBWay for their:
* **Manufacturing Precision:** Excellent solder mask and silkscreen quality even on dense designs.
* **Reliability:** Consistent build quality across different batches.
* **Fast Prototyping:** Quick turnaround times that significantly accelerated our testing phase.

<p align="left">
  <a href="https://www.pcbway.com">
    <img src="assets/docs/img/pcbway-logo.png" alt="PCBWay - PCB Prototype & Fabrication" width="200">
  </a>
</p>

<a id="credits-english"></a>
## Credits & Acknowledgments

### Original OpenFIRE Core Team & Contributors
A special thanks to the original authors and the OpenFIRE community, without whom this port and the ecosystem expansions (Dongle and Pedal) would never have existed:
* **That One Seong** (`SeongsSeongs@gmail.com`): The lead developer and coordinator of the OpenFIRE project.
* **Samuel Ballantyne (Samco)** (`samuelballantyne@hotmail.com`): For his original SAMCO project, the gorgeous OpenFIRE branding, and perspective-based tracking system.
* **Mike Lynch (Prow7)**: For his enhanced SAMCO fork which provided the basis of pause mode and saving subsystems.
* **Odwalla-J, mrkylegp, RG2020 & lemmingDev**: For prerelease consultation, bug testing, and feedback.
* **The IR-GUN4ALL testers**: For their early feedback and feature requests. This wouldn't have happened without you lot!
* **Chris Young**: For his TinyUSB compatible library (now part of `TinyUSB_Devices`).

### ESP32 Port Contributors
A massive thank you to those who personally supported the development and testing of this specific ESP32 port:
* **Reverse Cosmos**: For his invaluable help and time spent testing the OpenFIRE ESP32 firmware.
* **VINNY!**: For designing the mechanical parts and providing the .stl files for the wireless pedal.
* **Alextrical**: For designing the PCBs on which to mount the PixArt PAJ7025R2 and PixArt PAJ7025R3 cameras.

<a id="license-english"></a>
## License, Commercial Use, and Forks

In full compliance with the original license and the vision of the OpenFIRE creators, this port adheres to the following guidelines regarding forks and commercial use:

* **No Rebranding:** Forks created solely for "rebranding" purposes (changing names and logos to present the project as one's own) are strongly **DISCOURAGED**. All forks derived from this repository must maintain the OpenFIRE name and credit both the original core authors (That One Seong, Samco, Prow7) and the author of this specific ESP32 Wireless port (Alessandro Satanassi).

* **Commercial Integrations:** Products intended to integrate OpenFIRE using this firmware (e.g., within pre-assembled lightguns for sale) must make its usage extremely clear and provide appropriate credits to both the core authors and the port author. Although it is Free Software, we ask anyone profiting from this volunteer work to consider a donation or sponsorship to the project.
  * For commercial inquiries, collaborations, or licensing regarding this specific **ESP32 port and the wireless ecosystem (Dongle/Pedal)**, please contact *Alessandro Satanassi* (`alessandro@cittini.it`).
  * For commercial or licensing inquiries regarding the **original OpenFIRE core**, please open a thread in the Discussions section of the [original repository](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware) or contact *That One Seong* (`SeongsSeongs@gmail.com`) and/or *Samuel Ballantyne* (`samuelballantyne@hotmail.com`).

* **GNU LGPL Compliance:** As established by the *GNU Lesser General Public License*, any entity (private or commercial) wishing to incorporate parts or the entirety of this firmware's components **must make their source code modifications available to the public upon request**. 

* **Free Software (Anti-Scam):** OpenFIRE is Free Software, both in terms of "liberty" and "cost". If you have been charged any amount to download or use the OpenFIRE firmware, **you have been scammed and should demand an immediate refund!**
