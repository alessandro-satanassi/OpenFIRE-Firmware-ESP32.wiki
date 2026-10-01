# Info, Community e Supporto
---

- [Community e Supporto](#community-support-italiano)
- [Sponsorizzazione e Supporto](#sponsor-italiano)
- [Crediti e Ringraziamenti](#credits-italiano)
- [Licenza, Uso Commerciale e Fork](#license-italiano)

---

<a id="community-support-italiano"></a>
## Community e Supporto

A seconda del tipo di supporto di cui hai bisogno, puoi unirti a due diverse community su Discord:

* **Server Ufficiale OpenFIRE:** Il fulcro principale per il firmware. Se hai domande sul software, problemi tecnici o vuoi seguire gli aggiornamenti, questo è il posto giusto. **Assicurati di visitare il canale `#software-ports`**, dove parliamo specificatamente di questo porting per ESP32!
<br><a href="https://discord.gg/G8XMdCR5pf"><img src="https://img.shields.io/badge/Discord-OpenFIRE%20Official-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="OpenFIRE Discord"></a>

* **DIY Lightgun Builders:** Il posto perfetto se ti servono consigli sulla costruzione hardware, la stampa 3D, le saldature, o se vuoi semplicemente mostrare la tua PICON-AS terminata (all'interno di questo server troverai anche un canale dedicato alla **`#Picon-AS`**).
<br><a href="https://discord.gg/8fm4YUxEsa"><img src="https://img.shields.io/badge/Discord-Hardware%20&%20Builds-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Builders Discord"></a>

**Risorse e Siti Web Utili:**
Oltre ai server Discord, puoi consultare i seguenti siti web:
* [Portale OpenFIRE ESP32](https://alessandro-satanassi.github.io/OpenFIRE-ESP32/?lang=it)
* [WebApp OpenFIRE ESP32 (configurazione)](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=it)
* [OpenFIRE Firmware (Sito Ufficiale)](https://openfirelightgun.org/)
* [OpenFIRE ESP32 Tools (Download OpenFIRE-App e Web Flasher)](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-Tools/?lang=it)
* [DIY Lightgun](https://diylightgun.com/lightguns/?pt=lightgun)
* [Picon-AS (Sito della lightgun Picon-AS)](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/)

**Repository GitHub Correlati:**
* [OpenFIRE Firmware ESP32 (Questo repository)](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32)
* [OpenFIRE Firmware (Originale RP2040)](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware)
* [OpenFIRE App (riferimento al progetto originale, non l'App di configurazione ESP32)](https://github.com/TeamOpenFIRE/OpenFIRE-App)
* [OpenFIRE Board (per sviluppatori che vogliono inserire una nuova board al progetto)](https://github.com/TeamOpenFIRE/OpenFIRE-Boards)

<a id="sponsor-italiano"></a>
## Sponsorizzazione e Supporto

Un ringraziamento speciale a **[PCBWay](https://www.pcbway.com)** per aver sponsorizzato lo sviluppo hardware di questo progetto. Il loro servizio professionale di produzione di PCB è stato fondamentale per trasformare i nostri schemi elettrici in schede fisiche affidabili e di alta qualità.

Abbiamo scelto PCBWay per:
* **Precisione di Produzione:** Eccellente qualità del solder mask e della serigrafia anche su design ad alta densità.
* **Affidabilità:** Qualità costruttiva uniforme e costante su diversi lotti di produzione.
* **Prototipazione Rapida:** Tempi di realizzazione brevi che hanno accelerato significativamente la nostra fase di test.

<p align="left">
  <a href="https://www.pcbway.com">
    <img src="assets/docs/img/pcbway-logo.png" alt="PCBWay - Prototipazione e Produzione PCB" width="200">
  </a>
</p>

<a id="credits-italiano"></a>
## Crediti e Ringraziamenti

### Team Originale e Contributori di OpenFIRE
Un ringraziamento speciale agli autori originali e alla community del progetto OpenFIRE, senza i quali questo porting e le espansioni dell'ecosistema (Dongle e Pedale) non sarebbero mai esistiti:
* **That One Seong** (`SeongsSeongs@gmail.com`): Lo sviluppatore principale e coordinatore del progetto OpenFIRE.
* **Samuel Ballantyne (Samco)** (`samuelballantyne@hotmail.com`): Per il suo progetto originale SAMCO, il magnifico branding OpenFIRE e il sistema di tracciamento basato sulla prospettiva.
* **Mike Lynch (Prow7)**: Per il suo fork migliorato di SAMCO, che ha fornito le basi per la modalità pausa e per i sottosistemi di salvataggio.
* **Odwalla-J, mrkylegp, RG2020 & lemmingDev**: Per la consulenza tecnica in fase di pre-release, la ricerca dei bug e i preziosi feedback.
* **Tutti i tester di IR-GUN4ALL**: Per i feedback iniziali e le richieste di nuove funzionalità. Tutto questo non sarebbe successo senza di voi!
* **Chris Young**: Per la sua libreria compatibile TinyUSB (ora parte di `TinyUSB_Devices`).

### Contributori al Porting per ESP32
Un enorme grazie a chi ha supportato personalmente lo sviluppo e i test di questo specifico porting per ESP32:
* **Reverse Cosmos**: Per il prezioso aiuto e il tempo dedicato ai test del firmware OpenFIRE ESP32.
* **VINNY!**: Per aver progettato la parte meccanica e i file .stl del pedale wireless.
* **Alextrical**: Per aver progettato i PCB su cui montare le telecamere PixArt PAJ7025R2 e PixArt PAJ7025R3.

<a id="license-italiano"></a>
## Licenza, Uso Commerciale e Fork

Nel pieno rispetto della licenza originale e del volere dei creatori di OpenFIRE, questo porting aderisce alle seguenti linee guida per i fork e l'uso commerciale:

* **No al Rebranding:** I fork creati al solo scopo di fare "rebranding" (cambiare nome e logo per far sembrare proprio il progetto) sono fortemente **SCONSIGLIATI**. Tutti i fork derivati da questo repository dovrebbero mantenere il nome OpenFIRE e accreditare sia gli autori originali del core (That One Seong, Samco, Prow7) sia l'autore di questo specifico porting per ESP32 Wireless (Alessandro Satanassi).

* **Integrazioni Commerciali:** I prodotti che desiderano integrare OpenFIRE utilizzando questo firmware (ad esempio, all'interno di lightgun pre-assemblate destinate alla vendita) devono rendere estremamente chiaro il suo utilizzo e fornire i crediti appropriati sia agli autori del core che all'autore del porting. Sebbene si tratti di Software Libero, si chiede a chiunque tragga profitto da questo lavoro volontario di considerare una donazione o sponsorizzazione al progetto.
  * Per questioni commerciali, collaborazioni o licenze riguardanti lo specifico **porting ESP32 e l'ecosistema wireless (Dongle/Pedale)**, si prega di contattare *Alessandro Satanassi* (`alessandro@cittini.it`).
  * Per questioni commerciali o di licenza riguardanti il **core originale di OpenFIRE**, si prega di aprire un thread nella sezione Discussions del [repository originale](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware) o di contattare *That One Seong* (`SeongsSeongs@gmail.com`) e/o *Samuel Ballantyne* (`samuelballantyne@hotmail.com`).

* **Conformità GNU LGPL:** Come stabilito dalla *GNU Lesser General Public License*, qualsiasi entità (privata o commerciale) che desideri incorporare in parte o in toto i componenti di questo firmware **deve rendere pubbliche le proprie modifiche al codice sorgente su richiesta**. 

* **Software Libero (Anti-Scam):** OpenFIRE è Software Libero (Free Software), sia nel senso di "libertà" che di "gratuito". Se ti è stata addebitata una qualsiasi somma per scaricare o utilizzare il firmware OpenFIRE, **sei stato truffato e dovresti esigerne l'immediato rimborso!**
