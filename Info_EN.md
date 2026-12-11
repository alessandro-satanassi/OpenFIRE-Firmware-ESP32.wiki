# Info, Community & Support
---

- [Community and Support](#community-support-english)
- [Sponsorship & Support](#sponsor-english)
- [Credits & Acknowledgments](#credits-english)
- [License, Commercial Use, and Forks](#license-english)

---

<a id="community-support-english"></a>
## Community and Support

Depending on the kind of help you need, you can join two Discord communities:

* **Official OpenFIRE Server:** the main place for the firmware. For questions about the software, technical issues or news, this is the right place. **Visit the `#software-ports` channel**, dedicated to ports like this ESP32 one.
<br><a href="https://discord.gg/G8XMdCR5pf"><img src="https://img.shields.io/badge/Discord-OpenFIRE%20Official-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="OpenFIRE Discord"></a>

* **DIY Lightgun Builders:** the place for advice on building the hardware, 3D printing and soldering, or to show off your finished PICON-AS (there is a dedicated **`#Picon-AS`** channel).
<br><a href="https://discord.gg/8fm4YUxEsa"><img src="https://img.shields.io/badge/Discord-Hardware%20&%20Builds-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Builders Discord"></a>

**Useful websites:**
* [OpenFIRE ESP32 Hub](https://alessandro-satanassi.github.io/OpenFIRE-ESP32/?lang=en)
* [OpenFIRE ESP32 WebApp (configuration)](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=en)
* [OpenFIRE Firmware (Official Site)](https://openfirelightgun.org/)
* [OpenFIRE ESP32 Tools (desktop App and other downloads)](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-Tools/?lang=en)
* [DIY Lightgun](https://diylightgun.com/lightguns/?pt=lightgun)
* [Picon-AS (Picon-AS lightgun website)](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/)

**Related GitHub repositories:**
* [OpenFIRE Firmware ESP32 (this repository)](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32)
* [OpenFIRE Scope Daemon (the PC program for the video scope)](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon)
* [OpenFIRE Firmware (original, RP2040)](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware)
* [OpenFIRE App (original project, not the ESP32 configuration App)](https://github.com/TeamOpenFIRE/OpenFIRE-App)
* [OpenFIRE Boards (for developers adding a new board to the project)](https://github.com/TeamOpenFIRE/OpenFIRE-Boards)

<a id="sponsor-english"></a>
## Sponsorship & Support

A special thanks to **[PCBWay](https://www.pcbway.com)** for sponsoring the hardware development of this project. Their professional PCB manufacturing has been fundamental in turning our schematics into reliable, high-quality boards.

We chose PCBWay for their:
* **Manufacturing precision:** excellent solder mask and silkscreen quality, even on dense designs.
* **Reliability:** consistent quality across different batches.
* **Fast prototyping:** short turnaround times that sped up our testing considerably.

<p align="left">
  <a href="https://www.pcbway.com">
    <img src="assets/lightgun/docs/img/pcbway-logo.png" alt="PCBWay - PCB Prototype & Fabrication" width="200">
  </a>
</p>

<a id="credits-english"></a>
## Credits & Acknowledgments

### Original OpenFIRE Core Team & Contributors
A special thanks to the original authors and the OpenFIRE community, without whom this port and its additions (dongle, pedal and video scope) would never have existed:
* **That One Seong** (`SeongsSeongs@gmail.com`): lead developer and coordinator of the OpenFIRE project.
* **Samuel Ballantyne (Samco)** (`samuelballantyne@hotmail.com`): for his original SAMCO project, the gorgeous OpenFIRE branding and the perspective-based tracking system.
* **Mike Lynch (Prow7)**: for his enhanced SAMCO fork, the basis of pause mode and of the saving system.
* **Odwalla-J, mrkylegp, RG2020 & lemmingDev**: for prerelease consultation, bug testing and feedback.
* **The IR-GUN4ALL testers**: for their early feedback and feature requests. This wouldn't have happened without you lot!
* **Chris Young**: for his TinyUSB compatible library (now part of `TinyUSB_Devices`).

### ESP32 Port Contributors
A huge thank you to those who personally supported the development and testing of this ESP32 port:
* **Reverse Cosmos**: for his invaluable help and the time spent testing the OpenFIRE ESP32 firmware.
* **VINNY!**: for designing the mechanical parts and providing the .stl files of the wireless pedal.
* **Alextrical**: for designing the PCBs for the PixArt PAJ7025R2 and PixArt PAJ7025R3 cameras.

<a id="license-english"></a>
## License, Commercial Use, and Forks

The official firmware downloads are **free of charge**; you do not need to buy a licence to use them. Distribution and modification are governed by the [GNU LGPL licence included in the repository](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/LICENSE). In addition, we ask those who build on this work to respect the following:

* **No rebranding:** forks made only to rebrand the project (changing names and logos to present it as one's own) are strongly **DISCOURAGED**. We ask forks to keep the OpenFIRE name and credit both the original core authors (That One Seong, Samco, Prow7) and the author of this ESP32 wireless port (Alessandro Satanassi).

* **Commercial integrations:** we ask makers of products using this firmware (for example pre-assembled lightguns for sale) to state it clearly and credit both the core authors and the port author. Anyone profiting from this volunteer work is also invited to consider a donation or sponsorship.
  * For commercial enquiries, collaborations or licensing about this **ESP32 port and the wireless ecosystem (dongle, pedal and video scope)**, contact *Alessandro Satanassi* (`alessandro@cittini.it`).
  * For commercial or licensing enquiries about the **original OpenFIRE core**, open a thread in the Discussions section of the [original repository](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware) or contact *That One Seong* (`SeongsSeongs@gmail.com`) and/or *Samuel Ballantyne* (`samuelballantyne@hotmail.com`).

* **GNU LGPL compliance:** anyone redistributing the firmware, whether unchanged or modified, must comply with its licence, including the requirements concerning copyright notices and access to the corresponding source code. Refer to `LICENSE` for the full conditions.

* **Official downloads:** download the firmware from this project's Releases page or Web Flasher. Paid hardware, assembly or support services are separate from the official firmware, which is available free of charge.
