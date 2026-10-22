# Pedal Firmware (ESP32-S3)

Il pedale wireless è pensato per i cover shooter arcade come la serie *Time Crisis*, dove premi il pedale per uscire allo scoperto e sparare e lo rilasci per ripararti. Senza cavo puoi metterlo dove vuoi sul pavimento, e la radio ESP-NOW mantiene la risposta rapida quanto questi giochi richiedono. Sul computer non c'è nulla da configurare: la pistola riceve le pressioni del pedale e le inoltra come se il pedale fosse collegato a lei via cavo.

## Hardware Supportato e Cablaggio

Il pedale si costruisce su una scheda di sviluppo standard. La piccolissima **Waveshare ESP32-S3-ZERO** è la più adatta da inserire in un pedale; funzionano anche la **Waveshare ESP32-S3-PICO** e la classica **ESP32-S3-DevKitC-1**.

**Antenna:** lascia libera una piccola area intorno all'antenna della scheda (l'antenna stampata all'estremità del modulo ESP32-S3). Non far passare fili sopra o a ridosso e non coprirla con metallo: fili che toccano l'antenna riducono molto la portata e l'affidabilità del collegamento wireless.

### Componenti del Pedale

Il firmware gestisce fino a due pedali e mostra il suo stato su 4 LED.

| Componente | Tipo | Descrizione |
| :--- | :---: | :--- |
| **Pedale 1 (Principale)** | **Obbligatorio** | L'interruttore azionato dal pedale principale. |
| **Pedale 2 (Secondario)** | *Opzionale* | Un secondo ingresso, per i giochi che usano due pedali o per una funzione in più. |
| **4x LED di Stato** | *Opzionali* | Quattro LED standard che mostrano avvio, ricerca e connessione, poi il numero del giocatore. |

> [!NOTE]
> **I LED e il secondo pedale sono facoltativi.** Se non li monti, lascia semplicemente scollegati i relativi pin.

Pinout delle schede supportate per l'uso come pedale:

| Waveshare ESP32-S3-PICO | Waveshare ESP32-S3-ZERO | ESP32-S3-DevKitC-1 |
| :---: | :---: | :---: |
| <img src="assets/pedal/docs/board_scheme/PEDAL-esp32-s3-pico.svg" width="100%" alt="Pinout Pedale PICO"> | <img src="assets/pedal/docs/board_scheme/PEDAL-esp32-s3-zero.svg" width="100%" alt="Pinout Pedale ZERO"> | <img src="assets/pedal/docs/board_scheme/PEDAL-ESP32S3-Devkit-C.svg" width="100%" alt="Pinout Pedale DevKitC"> |

<br>

<p align="center">
  <b>Esempio di cablaggio su breadboard (Waveshare ESP32-S3-ZERO):</b><br><br>
  <img src="assets/pedal/docs/img/pedal_bb.png" width="80%" alt="Schema di cablaggio su breadboard per Pedale ZERO">
</p>

---

## Installazione e Flashing del Firmware

Nel Web Flasher scegli **Pedal**, la tua scheda esatta e la sua variante flash/PSRAM. Usa firmware della stessa release della pistola (7.0.0). Il pedale si programma tramite la sua porta USB; le scorciatoie all'avvio della pistola (Grilletto + A e B) non valgono per il pedale, quindi se non entra da solo in modalità aggiornamento usa i suoi pulsanti BOOT/RESET.

#### WEB FLASHER (Consigliato per qualsiasi utente)
Il modo consigliato per installare o aggiornare il firmware. Niente da installare: funziona nel browser.
* **Requisiti:** un computer con Google Chrome, Microsoft Edge o Opera.

**[AVVIA OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=it)**

---

#### *PER UTENTI ESPERTI:*
Se il tuo browser non supporta il Web Flasher, o preferisci la riga di comando, puoi installare manualmente i file del firmware, esattamente come per la pistola e il dongle.

### Procedura Semplificata con Script
Il metodo più veloce, senza nient'altro da installare sul computer.

1. Vai alla pagina delle **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)**.
2. Scarica lo ZIP "Procedura Semplificata" per la tua scheda e il tuo sistema operativo (es. `OpenFIRE-PEDAL-WAVESHARE_ESP32_S3_ZERO_N8R8-windows-64bit.zip`).
   > *Assicurati di scegliere il file per il modello esatto della tua scheda.*
3. Estrai tutto lo ZIP in una cartella del computer.
4. Collega la scheda del pedale al computer con un cavo USB.
5. Esegui lo script `flash_firmware` (`.bat` su Windows, `.sh` su Linux e macOS) e segui le istruzioni a schermo.

### Risoluzione dei Problemi
* **L'installazione non parte (`Connecting...`):** alcune schede non entrano da sole in modalità aggiornamento. Se lo script continua a ripetere `Connecting...`, tieni premuto il piccolo pulsante **BOOT** (o `B`) della scheda finché l'installazione non parte.
* **Falso positivo dell'antivirus (Windows):** lo script usa l'`esptool.exe` originale di Espressif, che alcuni antivirus possono bloccare o segnalare. Scarica il pacchetto dalla pagina Releases ufficiale e verificane la provenienza prima di consentirne l'esecuzione; non disattivare l'antivirus globalmente.
* **Installazione manuale:** nella pagina Releases c'è anche il singolo file `.bin` di ogni scheda, per esptool o programmi grafici come NodeMCU PyFlasher (indirizzo `0x0`).

---

## Sequenza di Avvio e Sincronizzazione (Pairing)

**Prima dell'associazione:** nella WebApp attiva **Pedale wireless** nelle impostazioni della pistola, lascia non assegnati entrambi gli ingressi dei pedali cablati, salva e riavvia la pistola. Un pedale cablato assegnato a uno dei due ingressi impedisce di trovare il pedale wireless. Il pedale wireless funziona quando la pistola gioca tramite il dongle; con la pistola collegata al computer via cavo USB non viene cercato, quindi usa un pedale cablato.

Il pedale non ha un pulsante di associazione: si associa alla pistola durante una breve finestra all'accensione della pistola.

1. **Pedale acceso:** appena riceve alimentazione (batteria o power bank), il pedale attende una pistola *(con i 4 LED collegati, una luce scorre avanti e indietro, come KITT di Supercar)*.
2. **Finestra di ricerca:** quando accendi la pistola, questa si collega prima al dongle; subito dopo, con l'opzione sopra attiva e nessun pedale cablato assegnato, cerca un pedale per circa **10 secondi**.
3. **Associazione:** se il pedale è acceso e a portata durante quei 10 secondi, la pistola lo trova, vi si associa in modo esclusivo e smette di cercare *(i LED confermano la connessione, poi resta acceso il LED 1, 2, 3 o 4, che indica il numero del giocatore della pistola)*.
4. **Gioco:** da questo momento la pistola riceve ogni pressione del pedale e la invia al computer insieme al grilletto e alla mira. I due ingressi del pedale funzionano come i pulsanti **Pedale** e **Pedale alternativo** della pistola: per impostazione predefinita tasto mouse 4 e tasto mouse 5, rimappabili nella scheda **Mappatura Pulsanti** della WebApp.
5. **Riconnessione rapida:** se spegni la pistola mentre pedale e dongle restano accesi, alla riaccensione della pistola il pedale si ricollega quasi all'istante, senza i 10 secondi di ricerca.

> [!IMPORTANT]
> **Riavvio del pedale e nuova associazione**
>
> Ogni volta che il pedale viene spento e riacceso (o perde l'alimentazione), torna al passo 1 e attende una pistola.
> *Quindi, dopo aver riavviato il pedale, **spegni e riaccendi anche la pistola**, per avviare una nuova ricerca di 10 secondi.*
>
> **Se riavvii il dongle, riavvia anche il pedale e la pistola:** il dongle potrebbe scegliere un canale radio diverso. Attendi che il dongle sia pronto ad associarsi, poi accendi prima il pedale e successivamente la pistola.

## Risparmio Energetico

Se il pedale resta acceso, risparmia la batteria da solo: quando non viene usato per un po' spegne la radio e rallenta, e i LED continuano a fare un breve lampeggio, così vedi che è ancora acceso.

* **Pedale associato:** dopo **30 minuti** senza pressioni, il pedale spegne la radio e il LED del giocatore fa un breve lampeggio ogni 4 secondi. Premi il pedale per risvegliarlo: si ricollega all'istante alla stessa pistola, senza una nuova associazione, e la pressione arriva alla pistola.
* **Pedale ancora in cerca di una pistola:** se nessuna pistola si associa entro **10 minuti**, il pedale smette di cercare e i LED 1 e 4 fanno un breve lampeggio ogni 4 secondi. Premi il pedale per riavviarlo: torna al passo 1 e attende una pistola, quindi spegni e riaccendi anche la pistola.
* **Pistola riavviata mentre il pedale dormiva:** se dopo il risveglio il pedale non risponde più, riavvia il pedale e poi la pistola, come dopo ogni riavvio del pedale.
* **Pedale collegato al computer via USB:** durante il risparmio energetico la sua porta USB scompare. Premi il pedale prima di aggiornarlo, oppure usa i suoi pulsanti BOOT/RESET.

> [!TIP]
> **Per utenti esperti:** i tempi e il lampeggio si impostano con `SLEEP_MINUTES`, `SLEEP_SEARCH_MINUTES`, `SLEEP_BLINK_PERIOD_MS` e `SLEEP_BLINK_ON_MS` all'inizio di `pedal/src/main.cpp`. `SLEEP_MINUTES 0` disattiva il risparmio energetico con il pedale associato; `SLEEP_SEARCH_MINUTES 0` fa cercare la pistola senza limite di tempo. Per consumare meno batteria anche durante il gioco, il pedale funziona a 80 MHz (`PEDAL_CPU_FREQ_MHZ`).
