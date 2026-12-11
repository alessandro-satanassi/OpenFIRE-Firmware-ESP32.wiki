# Info, Community e Supporto
---

- [Community e Supporto](#community-support-italiano)
- [Sponsorizzazione e Supporto](#sponsor-italiano)
- [Crediti e Ringraziamenti](#credits-italiano)
- [Licenza, Uso Commerciale e Fork](#license-italiano)

---

<a id="community-support-italiano"></a>
## Community e Supporto

A seconda dell'aiuto che ti serve, puoi unirti a due community su Discord:

* **Server Ufficiale OpenFIRE:** il punto di riferimento per il firmware. Per domande sul software, problemi tecnici o novità, è il posto giusto. **Visita il canale `#software-ports`**, dedicato ai porting come questo per ESP32.
<br><a href="https://discord.gg/G8XMdCR5pf"><img src="https://img.shields.io/badge/Discord-OpenFIRE%20Official-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="OpenFIRE Discord"></a>

* **DIY Lightgun Builders:** il posto per consigli sulla costruzione dell'hardware, la stampa 3D e le saldature, o per mostrare la tua PICON-AS finita (c'è un canale dedicato, **`#Picon-AS`**).
<br><a href="https://discord.gg/8fm4YUxEsa"><img src="https://img.shields.io/badge/Discord-Hardware%20&%20Builds-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Builders Discord"></a>

**Siti utili:**
* [Portale OpenFIRE ESP32](https://alessandro-satanassi.github.io/OpenFIRE-ESP32/?lang=it)
* [WebApp OpenFIRE ESP32 (configurazione)](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=it)
* [OpenFIRE Firmware (Sito Ufficiale)](https://openfirelightgun.org/)
* [OpenFIRE ESP32 Tools (App desktop e altri download)](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-Tools/?lang=it)
* [DIY Lightgun](https://diylightgun.com/lightguns/?pt=lightgun)
* [Picon-AS (Sito della lightgun Picon-AS)](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/)

**Repository GitHub correlati:**
* [OpenFIRE Firmware ESP32 (questo repository)](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32)
* [OpenFIRE Scope Daemon (il programma per PC del mirino video)](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon#versione-italiana)
* [OpenFIRE Firmware (originale, RP2040)](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware)
* [OpenFIRE App (progetto originale, non l'App di configurazione ESP32)](https://github.com/TeamOpenFIRE/OpenFIRE-App)
* [OpenFIRE Boards (per sviluppatori che vogliono aggiungere una nuova board al progetto)](https://github.com/TeamOpenFIRE/OpenFIRE-Boards)

<a id="sponsor-italiano"></a>
## Sponsorizzazione e Supporto

Un ringraziamento speciale a **[PCBWay](https://www.pcbway.com)** per aver sponsorizzato lo sviluppo hardware di questo progetto. La loro produzione professionale di PCB è stata fondamentale per trasformare i nostri schemi in schede affidabili e di alta qualità.

Abbiamo scelto PCBWay per:
* **Precisione di produzione:** ottima qualità del solder mask e della serigrafia, anche su progetti ad alta densità.
* **Affidabilità:** qualità costante tra lotti diversi.
* **Prototipazione rapida:** tempi di realizzazione brevi, che hanno accelerato molto la nostra fase di test.

<p align="left">
  <a href="https://www.pcbway.com">
    <img src="assets/lightgun/docs/img/pcbway-logo.png" alt="PCBWay - Prototipazione e Produzione PCB" width="200">
  </a>
</p>

<a id="credits-italiano"></a>
## Crediti e Ringraziamenti

### Team Originale e Contributori di OpenFIRE
Un ringraziamento speciale agli autori originali e alla community di OpenFIRE, senza i quali questo porting e le sue aggiunte (dongle, pedale e mirino video) non sarebbero mai esistiti:
* **That One Seong** (`SeongsSeongs@gmail.com`): sviluppatore principale e coordinatore del progetto OpenFIRE.
* **Samuel Ballantyne (Samco)** (`samuelballantyne@hotmail.com`): per il suo progetto originale SAMCO, il magnifico branding OpenFIRE e il sistema di tracciamento basato sulla prospettiva.
* **Mike Lynch (Prow7)**: per il suo fork migliorato di SAMCO, base della modalità pausa e del sistema di salvataggio.
* **Odwalla-J, mrkylegp, RG2020 & lemmingDev**: per la consulenza in fase di pre-release, la ricerca dei bug e i feedback.
* **Tutti i tester di IR-GUN4ALL**: per i primi feedback e le richieste di nuove funzionalità. Tutto questo non sarebbe successo senza di voi!
* **Chris Young**: per la sua libreria compatibile TinyUSB (ora parte di `TinyUSB_Devices`).

### Contributori al Porting per ESP32
Un enorme grazie a chi ha sostenuto personalmente lo sviluppo e i test di questo porting per ESP32:
* **Reverse Cosmos**: per il prezioso aiuto e il tempo dedicato ai test del firmware OpenFIRE ESP32.
* **VINNY!**: per aver progettato la parte meccanica e i file .stl del pedale wireless.
* **Alextrical**: per aver progettato i PCB delle telecamere PixArt PAJ7025R2 e PixArt PAJ7025R3.

<a id="license-italiano"></a>
## Licenza, Uso Commerciale e Fork

Il firmware scaricato dai canali ufficiali è **gratuito**; non serve acquistare una licenza per usarlo. Distribuzione e modifica sono regolate dalla [licenza GNU LGPL inclusa nel repository](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/LICENSE). Chiediamo inoltre a chi si basa su questo lavoro di rispettare queste indicazioni:

* **No al rebranding:** i fork creati solo per fare "rebranding" (cambiare nome e logo per presentare il progetto come proprio) sono fortemente **SCONSIGLIATI**. Chiediamo ai fork di mantenere il nome OpenFIRE e citare sia gli autori originali del core (That One Seong, Samco, Prow7) sia l'autore di questo porting ESP32 wireless (Alessandro Satanassi).

* **Integrazioni commerciali:** chiediamo a chi realizza prodotti che usano questo firmware (ad esempio lightgun pre-assemblate in vendita) di dichiararlo chiaramente e citare sia gli autori del core sia l'autore del porting. Invitiamo inoltre chi trae profitto da questo lavoro volontario a considerare una donazione o una sponsorizzazione.
  * Per richieste commerciali, collaborazioni o licenze riguardanti questo **porting ESP32 e l'ecosistema wireless (dongle, pedale e mirino video)**, contatta *Alessandro Satanassi* (`alessandro@cittini.it`).
  * Per richieste commerciali o di licenza riguardanti il **core originale di OpenFIRE**, apri una discussione nella sezione Discussions del [repository originale](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware) oppure contatta *That One Seong* (`SeongsSeongs@gmail.com`) e/o *Samuel Ballantyne* (`samuelballantyne@hotmail.com`).

* **Conformità GNU LGPL:** chi redistribuisce il firmware, originale o modificato, deve rispettarne la licenza, comprese le condizioni relative alle note di copyright e all'accesso al codice sorgente corrispondente. Le condizioni complete sono nel file `LICENSE`.

* **Download ufficiali:** scarica il firmware dalla pagina Releases di questo progetto o dal Web Flasher. Hardware, assemblaggio e assistenza a pagamento sono servizi distinti dal firmware ufficiale, disponibile gratuitamente.
