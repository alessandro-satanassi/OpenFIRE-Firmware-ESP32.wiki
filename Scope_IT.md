# Scope Firmware (ESP32-C5)

Lo **Scope** è il mirino elettronico da montare direttamente sopra la tua lightgun OpenFIRE. Mostra in tempo reale la vista ingrandita del punto che stai mirando (come in *Silent Scope* e giochi arcade simili) su un nitido **display rotondo a colori da 1,28 pollici**, fino a 60 fotogrammi al secondo, completamente senza fili via **Wi-Fi 6 a 5 GHz**.

All'interno della pistola, lo Scope si collega all'ESP32-S3 della lightgun con pochi fili: riceve automaticamente il numero del giocatore (`P1`–`P4`), segue lo **standby a batteria (light sleep)** della pistola e legge l'inclinazione (roll) della lightgun così da **ruotare l'immagine nel mirino in tempo reale mantenendo l'orizzonte sempre in piano**.

> [!IMPORTANT]
> **Per usare il mirino serve un programma sul PC: l'[OpenFIRE Scope Daemon](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon#versione-italiana).** È gratuito, e manda il video del gioco al mirino tramite lo **[Scope Dongle](Scope_Dongle_IT)** inserito nel computer. Finché non è avviato, il mirino non mostra il video. Serve uno Scope Dongle per ogni mirino, fino a 4 giocatori.

## Avvio Rapido

**Solo la prima volta**

1. **Prepara il mirino:** costruiscilo (il corpo si può [stampare in 3D](#custodia-stampabile-in-3d-openfire-scope-3d)), collegalo alla pistola ([collegamenti](#pinout-e-schema-di-collegamento)) e assegna i due pin **UART SCOPE** nella WebApp ([come fare](Lightgun_Book_IT#mirino-video)).
2. **Installa il firmware** sullo Scope ([come fare](#installazione-e-flashing-del-firmware)) e sullo Scope Dongle ([come fare](Scope_Dongle_IT#installazione-e-flashing-del-firmware)). Usa la stessa release della pistola.
3. **Scarica l'OpenFIRE Scope Daemon** per il tuo sistema: **[https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon/releases/latest](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon/releases/latest)**. Su Windows va bene uno qualsiasi dei due file ZIP: estrai tutto lo ZIP in una cartella. Su Linux vedi [permessi delle porte seriali](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon#linux-permessi-delle-porte-seriali), su macOS vedi [primo avvio](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon#macos-primo-avvio).

**Ogni volta che giochi, in quest'ordine**

1. **Inserisci lo Scope Dongle** nel computer.
2. **Avvia l'OpenFIRE Scope Daemon** e lascialo aperto mentre giochi. Su Windows fai doppio clic su `OpenFIRE-Scope-Daemon.exe` nella cartella che hai estratto. La sua icona compare nell'area di notifica, vicino all'orologio (nella barra dei menu su macOS).
3. **Accendi la pistola con il suo mirino.** Dopo qualche secondo il mirino si abbina da solo e mostra in verde il tuo giocatore, per esempio `P1`.
4. **Avvia il gioco.** Per la prima prova c'è [Sniper Protocol](#provalo-con-sniper-protocol), fatto apposta per il mirino. Se il gioco manda il suo video al demone, il mirino lo mostra subito. Altrimenti, su Windows, apri il menu dell'icona del demone e spunta **Cattura dello schermo attiva**. Su Linux e macOS il mirino mostra solo i giochi che mandano il loro video al demone.

**Se manca qualcosa**

* **Il mirino resta su `SEARCH P1`:** non trova uno Scope Dongle libero. Controlla che il dongle sia inserito e di averne uno per ogni mirino.
* **Il mirino mostra `NO SIGNAL`:** è abbinato, ma dal PC non arriva il video. Controlla che il demone sia avviato e, su Windows, che **Cattura dello schermo attiva** sia spuntata.

> [!TIP]
> Per saltare in futuro i passi 2 e 4, apri le impostazioni del demone: **Impostazioni > Avanzate > Avvia all'accesso** lo avvia insieme al computer, e **Impostazioni > Cattura dello schermo** (Windows) può far partire la cattura da sola.

## Provalo con Sniper Protocol

<p align="center">
  <a href="https://github.com/alessandro-satanassi/OpenFIRE-SniperProtocol#italiano"><img src="assets/scope/docs/img/sniper_protocol.webp" width="640" alt="OpenFIRE – Sniper Protocol: alcuni momenti del gioco, con la vista del mirino in basso a destra"></a><br>
  <em>La vista rotonda in basso a destra è quella che vedi nel mirino sulla pistola.</em>
</p>

**[OpenFIRE – Sniper Protocol](https://github.com/alessandro-satanassi/OpenFIRE-SniperProtocol#italiano)** è uno sparatutto arcade gratuito, fatto apposta per il mirino OpenFIRE. Cerca la finestra giusta sullo schermo, poi guarda nel mirino per distinguere l'aggressore dall'ostaggio.

1. **Scarica il gioco** per Windows, Linux o macOS dall'**[ultima release](https://github.com/alessandro-satanassi/OpenFIRE-SniperProtocol/releases/latest)** ed estrai lo ZIP.
2. Prepara tutto come nell'[Avvio rapido](#avvio-rapido): Scope Dongle inserito, demone avviato, pistola accesa. La pistola deve essere il giocatore 1: il mirino mostra `P1` in verde.
3. **Avvia OpenFIRE-SniperProtocol**, scegli **Facile** e premi **Gioca**. Il mirino mostra il gioco da solo: non c'è nessuna cattura dello schermo da attivare. Su macOS, se il primo avvio viene bloccato: Impostazioni di Sistema > Privacy e sicurezza > **Apri comunque**.

Anche rinculo, vibrazione, LED e munizioni sul display della pistola seguono il gioco, senza installare MAMEHOOKER. Non hai ancora il mirino? Gioca con la sola pistola o con il solo mouse: il mirino compare sul monitor.

## Hardware Supportato e Cablaggio

Per autocostruire lo Scope ti servono solo due componenti:

| Componente | Descrizione | Immagine |
| :--- | :--- | :---: |
| **Waveshare ESP32-C5-ZERO** | **Obbligatoria.** Scheda ESP32-C5 compatta (4 MB Flash, RISC-V 240 MHz, Wi-Fi 6 5 GHz). | <img src="assets/scope/docs/img/waveshare-esp32-c5-zero.png" width="110" alt="Waveshare ESP32-C5-ZERO"> |
| **Display LCD IPS Rotondo 1,28" — GC9A01** | **Obbligatorio.** Display TFT rotondo a colori 240×240 (SPI, logica 3,3V). Si trova comunemente in due formati PCB: **8 pin** (con pin `BLK`) oppure **7 pin** compatto con linguetta inferiore (senza pin `BLK`) — **entrambi sono pienamente supportati**. | <img src="assets/scope/docs/img/GC9A01_1_28_round_display_240x240.jpg" width="140" alt="Display rotondo GC9A01 1,28 pollici 8 pin"><br><img src="assets/scope/docs/img/GC9A01_1_28_round_display_7pin.jpg" width="170" alt="Display rotondo GC9A01 1,28 pollici 7 pin"> |

**Antenna:** lascia libera una piccola area intorno all'antenna a 5 GHz della scheda (la piccola antenna ceramica rossa nella parte inferiore della Waveshare ESP32-C5-ZERO). Non far passare fili sopra o a ridosso e non racchiuderla nel metallo: fili a contatto con l'antenna riducono molto la portata e la fluidità del video.

**Antenna esterna (facoltativa):** la Waveshare ESP32-C5-ZERO ha anche un connettore IPEX (U.FL) per un'antenna esterna a 5 GHz. Il firmware usa l'antenna integrata come impostazione predefinita. Per usare un'antenna esterna, collegala al connettore IPEX e collega il **GPIO 8** a **GND** con un filo o un ponticello; lascia il GPIO 8 scollegato per l'antenna integrata. La scelta viene letta a ogni accensione.

### Pinout e Schema di Collegamento

<p align="center">
  <img src="assets/scope/docs/board_scheme/SCOPE-esp32-c5-zero.svg" width="90%" alt="Pinout Waveshare ESP32-C5-ZERO Scope">
</p>

#### 1. Collegamento del Display Rotondo (GC9A01 1,28" 240×240)

| Pin Display | Pin Waveshare ESP32-C5-ZERO | Note |
| :---: | :---: | :--- |
| **GND** | **GND** | Massa comune |
| **VCC** | **3V3** | Alimentazione 3,3V in uscita dalla C5-ZERO |
| **BLK** *(solo 8 pin)* | **GPIO 0** | Retroilluminazione *(non collegare sui moduli a 7 pin senza `BLK`)* |
| **SCL** | **GPIO 1** | Clock SPI (`SCLK`) |
| **SDA** | **GPIO 2** | Dati SPI (`MOSI`) |
| **RES** / **RST** | **GPIO 3** | Reset |
| **DC** | **GPIO 4** | Data / Command |
| **CS** | **GPIO 5** | Chip Select |

#### 2. Collegamento alla Lightgun (ESP32-S3)

Lo Scope dialoga con l'ESP32-S3 della lightgun tramite una semplice seriale (UART, logica 3,3V) per ricevere numero giocatore, angolo di inclinazione (roll), accensione/spegnimento del display e comandi di standby/risveglio:

| Waveshare ESP32-C5-ZERO (Scope) | Lightgun (ESP32-S3) | Note |
| :---: | :---: | :--- |
| **GPIO 10** (`UART TX`) | **UART RX SCOPE** | Incrociare TX → RX |
| **GPIO 9** (`UART RX`) | **UART TX SCOPE** | Incrociare RX ← TX |
| **GND** | **GND** | Massa comune (obbligatoria!) |
| **5V** | **5V** | Alimentazione dalla linea 5V della lightgun (o regolatore batteria) |

> [!IMPORTANT]
> **Ricorda di incrociare TX e RX** (`GPIO 10` dello Scope va su `RX` della Lightgun; `GPIO 9` dello Scope va su `TX` della Lightgun) e collega sempre il **GND** tra le due schede. Lato Lightgun, imposta i due pin liberi che hai scelto per `UART TX SCOPE` e `UART RX SCOPE` tramite la [WebApp OpenFIRE](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=it).

### Custodia stampabile in 3D (OpenFIRE-Scope-3D)

<p align="center">
  <a href="https://github.com/alessandro-satanassi/OpenFIRE-Scope-3D#-italiano"><img src="assets/scope/docs/img/scope_3d_360.webp" width="480" alt="OpenFIRE-Scope-3D: il mirino stampato visto da tutti i lati"></a><br>
  <em>Foto reali di un mirino stampato e montato.</em>
</p>

Se non vuoi progettare una custodia tua, **[OpenFIRE-Scope-3D](https://github.com/alessandro-satanassi/OpenFIRE-Scope-3D#-italiano)** è una custodia per il mirino pronta da stampare, con attacco per slitta Picatinny: piatti pronti per lo slicer (3MF), file STL, il progetto FreeCAD per personalizzarla e una guida passo passo di stampa e montaggio. Oltre ai due componenti qui sopra servono:
* un microinterruttore a slitta **SS12D00G3**, per accendere e spegnere il mirino;
* un **connettore magnetico pogo a 4 pin** (facoltativo), per i quattro fili verso la pistola;
* viti, dadi e inserti a caldo **M3** (elenco completo nel progetto).

La sede del display è pensata per il modulo **GC9A01 a 7 pin** con pin maschi dritti. Sei libero di modificare la custodia o di costruirne una tua.

---

## Installazione e Flashing del Firmware

Lo Scope si programma tramite la propria porta **USB-C**. Prima di programmarlo, scollega il filo `5V` dalla lightgun (oppure assicurati che la lightgun sia spenta) in modo che la scheda sia alimentata solo dal cavo USB del PC.

#### WEB FLASHER (Consigliato per qualsiasi utente)
Il modo consigliato per installare o aggiornare il firmware. Niente da installare: funziona nel browser.
* **Requisiti:** un computer con Google Chrome, Microsoft Edge o Opera.

**[AVVIA OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=it)**

Nel Web Flasher scegli **Scope** e la scheda **Waveshare ESP32-C5-ZERO**. Usa firmware della stessa release della pistola.

---

#### *PER UTENTI ESPERTI:*
Se il tuo browser non supporta il Web Flasher, o preferisci la riga di comando, puoi installare manualmente il firmware.

### Procedura Semplificata con Script
Il metodo più veloce, senza nient'altro da installare sul computer.

1. Vai alla pagina delle **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)**.
2. Scarica lo ZIP "Procedura Semplificata" per lo Scope e il tuo sistema operativo (es. `OpenFIRE-SCOPE-WAVESHARE_ESP32_C5_ZERO_N4-windows-64bit.zip`).
3. Estrai tutto lo ZIP in una cartella del computer.
4. Collega la porta **USB-C** dello Scope al computer.
5. Esegui lo script `flash_firmware` (`.bat` su Windows, `.sh` su Linux e macOS) e segui le istruzioni a schermo.

### Risoluzione dei Problemi
* **L'installazione non parte (`Connecting...`):** tieni premuto il piccolo pulsante **BOOT** sulla Waveshare ESP32-C5-ZERO, premi e rilascia **RST** (oppure collega il cavo USB tenendo premuto **BOOT**) e rilascia **BOOT** appena parte la scrittura.
* **OpenFIRE Scope Daemon attivo:** prima di programmare qualsiasi scheda ESP32-C5 via USB, scegli **"Sospendi (rilascia le porte)"** dal menu dell'icona dello Scope Daemon, così non impegna la porta seriale durante il flash.
* **Falso positivo dell'antivirus (Windows):** lo script usa l'`esptool.exe` originale di Espressif, che alcuni antivirus possono segnalare. Scarica il pacchetto dalla pagina Releases ufficiale e verificane la provenienza prima di consentirne l'esecuzione; non disattivare l'antivirus globalmente.
* **Installazione manuale:** nella pagina Releases è disponibile anche il singolo file `.bin`, per esptool o programmi grafici (indirizzo `0x0`).

---

## Sequenza di Avvio, Associazione e Schermate

Lo Scope non ha pulsanti né configurazioni Wi-Fi manuali: fa tutto da solo. Quando accendi la lightgun:

1. **Logo e `WAIT`:** sullo schermo rotondo compare il logo OpenFIRE. Lo Scope attende un istante che l'ESP32-S3 della lightgun gli comunichi il numero di giocatore (`P1`–`P4`).
2. **Ricerca (`SEARCH P1` + logo che gira):** appena ricevuto il giocatore, il logo inizia a ruotare e lo Scope cerca sui canali a 5 GHz (`36, 40, 44, 48`) uno **Scope Dongle** libero (oppure quello a cui era già abbinato).
3. **Abbinato (`P1 CH 36`):** il logo si ferma dritto e sul display compaiono in verde il numero di giocatore e il canale 5 GHz scelto.
4. **Video dal vivo / `NO SIGNAL`:**
   * Appena il demone sul PC invia il video (da un gioco compatibile o dalla cattura schermo su Windows), il display passa subito alla vista del mirino ruotandola automaticamente in base all'inclinazione della pistola.
   * Quando metti il gioco in pausa, il mirino tiene ferma l'ultima immagine in modo pulito.
   * Se il PC non sta inviando video, compare il logo OpenFIRE con la scritta **`NO SIGNAL`** in rosso. Su Windows, per vedere un gioco che non manda il suo video al demone, spunta **Cattura dello schermo attiva** nel menu dell'icona del demone, oppure fai partire la cattura da sola in **Impostazioni > Cattura dello schermo**; fino ad allora il mirino mostra `NO SIGNAL`. Su Linux e macOS il mirino mostra solo i giochi che mandano il loro video al demone.
   * **Standby automatico (risparmio energetico):** quando la lightgun a batteria entra in standby, lo Scope spegne automaticamente display e radio Wi-Fi ed entra in light sleep a basso consumo. Premendo il grilletto della lightgun entrambi si risvegliano e lo Scope si ricollega subito allo stesso Scope Dongle.
5. **Codici diagnostici (gialli, sopra il logo):** mentre lo Scope è in ricerca, sopra il logo può comparire un breve codice giallo. Dopo una normale accensione non compare nulla. I codici restano finché lo Scope non viene spento, così puoi leggerli dopo una caduta del collegamento:
   * **`R<n>`** — lo Scope si è riavviato da solo: `R4` crash, `R5`/`R6`/`R7` watchdog, `R9` tensione di alimentazione troppo bassa (brownout: controlla batteria, cavi e alimentazione), `R14` disturbo sull'alimentazione, `R15` blocco della CPU.
   * **`D<n>`** — causa Wi-Fi dell'ultimo collegamento perso: `D200` segnale perso (beacon timeout: distanza, ostacoli, interferenze o antenna), `D4` collegamento inattivo troppo a lungo, `D2`/`D3`/`D6`/`D7` scollegato dallo Scope Dongle (per esempio dopo che è stato staccato o riavviato).
   * Altri numeri: `R` segue `esp_reset_reason()` di ESP-IDF, `D` le cause di scollegamento Wi-Fi di ESP-IDF.
   * Indica il codice quando segnali un problema.

> [!TIP]
> **Ordine di accensione consigliato:** 1) inserisci lo **Scope Dongle** nel PC e avvia l'**OpenFIRE Scope Daemon**; 2) accendi la lightgun (con lo Scope). Con più giocatori (fino a 4), usa uno Scope Dongle per ogni Scope: ogni coppia si aggancia automaticamente su un canale 5 GHz dedicato.

> [!IMPORTANT]
> **Associazione fissa fino al riavvio**
>
> Una volta abbinati, Scope e Scope Dongle restano legati in modo esclusivo fino al riavvio. Se il segnale radio cade per un attimo — o se riavvii lo Scope con lo stesso numero di giocatore — questo si ricollega automaticamente allo stesso Scope Dongle senza rubare quello di un altro giocatore. Se lo Scope torna con un numero di giocatore diverso, il suo vecchio Scope Dongle lo rifiuta e resta riservato, e lo Scope si abbina a uno Scope Dongle libero. Per associare uno Scope a uno Scope Dongle diverso, riavvia entrambi i dispositivi.

### Ringraziamenti
Grazie a **mccutheon** (Discord) del Team OpenFIRE per l'idea del mirino video e per l'entusiasmo che ha fatto nascere questo progetto.
