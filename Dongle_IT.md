# Dongle Firmware (ESP32-S3)

Il dongle permette di giocare senza fili: si inserisce in una porta USB del PC e la lightgun vi si collega tramite il protocollo wireless ESP-NOW dell'ESP32. Funziona su una scheda ESP32-S3 e lavora insieme al firmware OpenFIRE ESP32 della lightgun.
Il codice è strutturato per rilevare automaticamente le lightgun e configurarsi in modo autonomo.
La trasmissione tra lightgun e dongle è bidirezionale, consentendo di utilizzare la lightgun come se fosse connessa direttamente al PC via USB.
Il PC non rileva alcuna differenza tra una connessione diretta tramite USB e una connessione wireless tramite dongle.

## Hardware Supportato e Cablaggio

Per realizzare il ricevitore Dongle, puoi optare per due strade: utilizzare una "chiavetta" pre-assemblata (la scelta più rapida e consigliata) oppure autocostruire il ricevitore partendo da una scheda di sviluppo standard.

### 1. Soluzioni "Plug & Play" (Nessuna saldatura)

Queste schede sono progettate con un connettore USB integrato direttamente nel PCB o dispongono di una porta USB maschio pronta all'uso. Non richiedono alcun tipo di saldatura o cablaggio hardware aggiuntivo.

* **LILYGO T-Dongle-S3:** Ottima scelta. È compatta, dispone di un guscio in plastica e di un piccolo display LCD a colori integrato che il firmware utilizza per mostrare lo stato della connessione e il logo del progetto.
* **ESP32-S3 Pocket Dongle S3:** Un'altra eccellente alternativa pre-assemblata, anch'essa dotata di schermo e immediatamente pronta per essere collegata al PC o all'hub USB.

<table width="100%">
  <tr>
    <th width="33%" align="center">LILYGO T-Dongle-S3</th>
    <th width="33%" align="center">ESP32-S3 Pocket Dongle S3</th>
    <th width="33%" align="center">Esempio Installazione</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/dongle/docs/board_scheme/LILYGO-T-Dongle-S3-ESP32-S3.svg" width="100%" alt="LILYGO T-Dongle-S3"></td>
    <td align="center"><img src="assets/dongle/docs/board_scheme/esp32-s3-pocket-dongle-s3.svg" width="100%" alt="Pocket Dongle S3"></td>
    <td align="center"><img src="assets/dongle/docs/img/dongle_on_PC.jpg" width="100%" alt="Esempio Dongle su PC"></td>
  </tr>
</table>

### 2. Soluzione "Fai-da-te" (Cablaggio su schede di sviluppo standard)
Se preferisci utilizzare una scheda di sviluppo standard o vuoi integrare il ricevitore all'interno di un tuo case personalizzato, puoi utilizzare board come la **Waveshare ESP32-S3-PICO**, la compattissima **Waveshare ESP32-S3-ZERO** o la classica **ESP32-S3-DevKitC-1**.

Essendo schede generiche, **dovrai usare un cavo USB per collegare la board al PC** (lo stesso che userai per programmarle) per la comunicazione dati (USB OTG) / alimentazione.

**Antenna:** lascia libera una piccola area intorno all'antenna della scheda (l'antenna stampata all'estremità del modulo ESP32-S3). Non far passare fili sopra o a ridosso e non coprirla con parti metalliche: fili che toccano l'antenna riducono molto la portata e l'affidabilità del collegamento wireless.

| Componente Opzionale | Immagine |
| :--- | :---: |
| Per la visualizzazione delle informazioni si può utilizzare un **Display a colori LCD 160x80 IPS - 0,96 pollici - ST7735**. | <img src="assets/dongle/docs/img/IPS_0_96_pollici_TFT_display_LCD_ST7735_80x160.png" width="160" alt="Display ST7735 0.96 pollici"> |

> [!NOTE]
> **Non è obbligatorio connettere un display, ma è fortemente consigliato in quanto permette di visualizzare informazioni utili quali il player assegnato, il nome della lightgun connessa, lo stato della rete, ecc.**

Ecco i pinout delle varie schede per l'utilizzo come ricevitore Dongle:

| Waveshare ESP32-S3-PICO | Waveshare ESP32-S3-ZERO | ESP32-S3-DevKitC-1 |
| :---: | :---: | :---: |
| <img src="assets/dongle/docs/board_scheme/DONGLE-esp32-s3-pico.svg" width="100%" alt="Pinout Dongle PICO"> | <img src="assets/dongle/docs/board_scheme/DONGLE-esp32-s3-zero.svg" width="100%" alt="Pinout Dongle ZERO"> | <img src="assets/dongle/docs/board_scheme/DONGLE-ESP32S3-Devkit-C.svg" width="100%" alt="Pinout Dongle DevKitC"> |

<br>

<p align="center">
  <b>Esempio pratico di cablaggio su Breadboard (Waveshare ESP32-S3-PICO):</b><br><br>
  <img src="assets/dongle/docs/img/dongle_PICO_bb.png" width="80%" alt="Schema di collegamento su breadboard per Dongle PICO">
</p>

---

## Installazione e Flashing del Firmware

Nel Web Flasher scegli **Dongle**, la scheda esatta e la sua variante flash/PSRAM. Usa il firmware della stessa release della lightgun (7.0.0). Installa il firmware dalla porta USB del dispositivo stesso: le combinazioni Grilletto + A / B all’avvio della lightgun non si applicano a questa scheda. Se serve la modalità download, usa i suoi comandi fisici BOOT/RESET.

####  WEB FLASHER (Consigliato per qualsiasi utente)
Il modo più semplice, veloce e sicuro per installare o aggiornare il firmware. Non richiede l'installazione di driver o software esterni: viene eseguito interamente dal tuo browser.
* **Requisiti:** PC/Mac con Google Chrome, Microsoft Edge o Opera.

**[AVVIA OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=it)**

---

#### *PER UTENTI ESPERTI:*
Se il tuo browser non supporta il Web Flasher, o se preferisci procedere tramite riga di comando o tool esterni, puoi scaricare ed installare i file specifici.

Il processo di caricamento del firmware (flashing) è identico a quello previsto per la Lightgun. 

### Procedura Semplificata con Script
Questo è il metodo più veloce e non richiede l'installazione di software aggiuntivi sul computer.

1. Vai alla pagina delle **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)**.
2. Scarica lo ZIP "Procedura Semplificata" relativo al tuo specifico modello di ricevitore e al tuo sistema operativo (es. `OpenFIRE-DONGLE-LILYGO_T_DONGLE_S3-windows-64bit.zip`). 
   > *Attenzione: assicurati di scegliere il file esatto per la tua scheda.*
3. Estrai l'intero contenuto dell'archivio ZIP in una cartella sul tuo PC.
4. Collega il dispositivo al PC tramite porta USB.
5. Esegui lo script `flash_firmware` (su Windows sarà il file `.bat`) e segui le istruzioni a schermo.

### Risoluzione dei Problemi (Troubleshooting)
* **Il Flashing non parte (Connecting...):** Alcune schede e dongle USB possono essere restii a entrare automaticamente in modalità download. Se lo script si blocca ripetendo la scritta `Connecting...`, tieni premuto il piccolo pulsante fisico **BOOT** (o `B`) presente sul dispositivo finché l'installazione non inizia.
* **Falso Positivo Antivirus (Windows):** Lo script utilizza l'utility `esptool.exe` originale di Espressif. Alcuni software antivirus potrebbero bloccarlo o segnalarlo come falso positivo. Il file è sicuro al 100%; potresti doverlo aggiungere momentaneamente alle eccezioni.
* **Installazione Manuale:** Per gli utenti avanzati, nella pagina delle Release sono forniti anche i singoli file `.bin` da flashare manualmente utilizzando tool grafici come NodeMCU PyFlasher.

---

## Sequenza di Avvio e Sincronizzazione (Pairing)

**Configurazione nella 7.0.0:** dopo l’associazione, apri la [WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=it) con Chrome o Edge su computer e seleziona la porta seriale del dongle per configurare la lightgun senza fili. Le impostazioni appartengono alla lightgun: non si tratta di un aggiornamento firmware attraverso il dongle. Chiudi gli altri programmi che usano la stessa porta prima di collegarti.

Il Dongle è stato programmato per operare in modo del tutto invisibile all'utente. Non ci sono pulsanti da premere per avviare la ricerca: fa tutto da solo.

Ecco cosa succede quando lo inserisci nella porta USB del PC:

1. **Scansione Ambientale (Smart Channel Selection):** Appena alimentato, il Dongle analizza silenziosamente lo spettro radio dell'ambiente circostante. Seleziona in automatico il canale Wi-Fi con il minor numero di interferenze per garantire la connessione più stabile possibile (il processo dura circa 15 secondi; se è presente un display, vedrai indicate le varie fasi a schermo).
2. **Modalità Ascolto:** Una volta scelto il canale, il Dongle si mette in ascolto in attesa di una Lightgun che trasmetta la sua presenza *(se il tuo dongle ha un display, vedrai un'icona di ricerca o di attesa)*.
3. **Associazione (Pairing):** Quando accendi la Lightgun in modalità wireless, questa invia un segnale per pubblicizzare la sua presenza al fine di connettersi a un dongle libero. Il Dongle la rileva e i due dispositivi si "agganciano" in via esclusiva.
4. **Operatività:** Da questo momento, il Dongle inizierà a tradurre i pacchetti ESP-NOW in arrivo dalla pistola in comandi HID standard (Mouse, Tastiera, Gamepad), gestendo inoltre la comunicazione sulla porta seriale bidirezionale. Il PC gestirà il dispositivo esattamente come se fosse un normale controller cablato.
5. **Riconnessione Veloce:** Se per qualche motivo spegni la pistola, ma lasci il Dongle (già accoppiato) regolarmente inserito e acceso nel PC, non appena riaccenderai la lightgun la riconnessione sarà istantanea.

> [!TIP]
> **Ordine di accensione consigliato:** 1) inserisci il Dongle nel PC e attendi circa 15 secondi, finché si mette in ascolto; 2) accendi il pedale wireless, se lo usi; 3) accendi la Lightgun, senza il suo cavo USB collegato al computer. Con più pistole (fino a quattro) serve un Dongle per ogni pistola: vedi [più pistole](Lightgun_Book_IT#modifica-dell-id-usb-per-pistole-multiple-italiano).

> [!IMPORTANT]
> **Riavvio del Dongle e nuovo Pairing**
> Ogni volta che scolleghi e ricolleghi il Dongle dal PC, questo resetta la sua memoria e fa ripartire l'intera sequenza dal Punto 1, rendendosi pronto a collegarsi a un'altra lightgun (o alla stessa, ma tramite una procedura di pairing completa).
> *Di conseguenza, in caso di riavvio del Dongle, dovrai necessariamente **spegnere e riaccendere anche la tua Lightgun** per forzarla a trasmettere di nuovo il segnale iniziale di connessione.*
