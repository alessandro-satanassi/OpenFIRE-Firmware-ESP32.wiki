# Lightgun Firmware (ESP32-S3)

Questa sezione contiene la documentazione specifica per la costruzione e la programmazione del modulo principale della Lightgun basato su ESP32-S3.

---

## Requisiti Hardware

La flessibilità di OpenFIRE ti permette di costruire una lightgun che va dalla configurazione più basilare a un sistema arcade completo di ogni feedback.

Di seguito lo schema di architettura hardware di riferimento (basato sull'ecosistema PICON-AS) che illustra i componenti base necessari e i moduli opzionali supportati dal firmware.

<p align="center">
  <img src="assets/lightgun/docs/img/picon_AS_opzioni_refactory.png" alt="Schema Architettura Hardware Lightgun" width="100%">
</p>

### Componenti Obbligatori (Essenziali)
Per il funzionamento di base del sistema di puntamento e sparo, sono indispensabili:

* **Microcontrollore:** Un **ESP32-S3** per eseguire il firmware. Le schede consigliate e testate sono:
  * *ESP32-S3-WROOM1-DevKitC-1*
  * *Waveshare ESP32-S3-PICO*
  * *Waveshare ESP32-S3-ZERO (Mini)*
  * **Antenna:** lascia libera una piccola area intorno all'antenna della scheda (l'antenna stampata all'estremità del modulo ESP32-S3). Non far passare fili sopra o a ridosso e non coprirla con parti metalliche: fili che toccano l'antenna riducono molto la portata e l'affidabilità del collegamento wireless.
* **Sensore Ottico:** Scegli **DFRobot SEN0158 / Wii Cam**, **PixArt PAJ7025R2** oppure **PixArt PAJ7025R3** (ottica grandangolare). Tutte e tre sono supportate dallo stesso firmware della board. Seleziona il modello installato in **Impostazioni Gun → Modello TELECAMERA**, configura i pin di comunicazione in **Layout Scheda**, quindi salva. Ripeti la calibrazione dopo aver cambiato telecamera o lente.
  * DFRobot / Wii Cam usa **I2C (SDA, SCL)**. Una Wii Cam senza scheda di supporto richiede anche il segnale di clock appropriato.
  * PAJ7025R2 / R3 usa **SPI (RX/MISO, TX/MOSI, SCK, CSn)**. Sono i collegamenti di segnale, oltre ad alimentazione e massa; rispetta cablaggio e alimentazione del tuo modulo telecamera.
  * Il campo visivo più ampio della R3 aiuta alle brevi distanze; non garantisce maggiore precisione o portata.
  * **Quale scegliere?** La DFRobot SEN0158 non è più in produzione; al suo posto si può usare una Wii Cam, con la stessa impostazione **DFRobot SEN0158 / Wii** (quella selezionata dopo un'installazione pulita). Le PixArt PAJ7025R2 e R3 sono le telecamere nuove e prestanti: richiedono il collegamento SPI ed emettitori da 850 nm, e misurano anche la luminosità di ogni punto IR (mostrata nel test IR della WebApp); la R3, con l'ottica grandangolare, è adatta a chi gioca vicino allo schermo. Link per l'acquisto e istruzioni di collegamento delle telecamere supportate sono sul [sito PICON-AS](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/).
* **Emettitori IR:** 4 LED infrarossi: usa **940 nm per DFRobot / Wii Cam** e **850 nm per PixArt PAJ7025R2 / R3**. Le barre sensore Wii sono destinate alla soluzione DFRobot/Wii, non sono la sorgente consigliata per le PixArt. Scegli alimentazione e limitazione di corrente adatte ai tuoi LED; ad esempio, l'OSRAM SFH 4547 è un LED a 940 nm, adatto a DFRobot/Wii ma non alle telecamere PixArt.
* **Input Primario:** Almeno 1 interruttore da utilizzare come grilletto (Trigger).

### Componenti Altamente Consigliati
Sebbene la lightgun possa funzionare con il solo grilletto, per poter fruire appieno della quasi totalità dei giochi retrogame per lightgun si consiglia caldamente di aggiungere:
* **Pulsanti A e B:** 2 interruttori aggiuntivi per gestire le ricariche o le azioni secondarie.

### Moduli Opzionali:
Sentiti libero di integrare i componenti che preferisci per la tua build personalizzata:

**Interruttori (Pulsanti):**
Il firmware può gestire nativamente fino a 13 interruttori/pulsanti aggiuntivi (oltre al grilletto), tutti completamente configurabili tramite la OpenFIRE ESP32 WebApp (fai riferimento alle immagini dei pinout successivi per le mappature):
* **Pulsante C:** Un ulteriore interruttore oltre ad A e B.
* **Modulo D-Pad:** Un interruttore di navigazione direzionale a 5 vie (Su, Giù, Sinistra, Destra, Centro).
* **Pulsanti di Sistema:** 2 interruttori aggiuntivi dedicati a *Start* e *Select*.
* **Switch a Pompa:** Un interruttore per simulare la ricarica a pompa (Pump action).
* **Pulsante Pedal:** Un interruttore per il pedale principale *(n.b. non configurarlo se si utilizza il pedale wireless)*.
* **Pulsante Alt Pedal:** Un interruttore per il secondo pedale, utile per i giochi che lo richiedono *(n.b. non configurarlo se si utilizza il pedale wireless)*.

**Controlli Aggiuntivi:**
* **Joystick Analogico:** Un modulo joystick analogico a 2 assi.

**Feedback di Forza, Aptico e Interruttori Hardware:**
* **Solenoide (12V-24V):** Qualsiasi solenoide abbinato alla relativa scheda driver MOSFET *(richiede un alimentatore separato regolabile da 12-24V)*.
  * *Nota per build Wireless:* In alternativa, solo per solenoidi a 12V e build 100% senza fili, è possibile utilizzare una batteria Li-ion da 3.7V ad alta scarica (minimo 10A) abbinata a una scheda booster potente come l'**MP3429** (3.7V -> 12V). Sebbene siano supportati i formati 18650 e 21700, la **21700** è altamente consigliata per garantire una durata accettabile.
  * *Attenzione alle interferenze (EMI):* I solenoidi possono causare disconnessioni USB o radio se il cablaggio è troppo sottile. I cavi per l'alimentazione del solenoide dovrebbero essere di almeno **24AWG**.
* **Sensore di Temperatura (TMP36):** Da posizionare a contatto sul solenoide per monitorare ed evitare surriscaldamenti del componente dopo lunghe sessioni di gioco.
  * *Consiglio di cablaggio:* collega il GND del sensore con un filo dedicato direttamente a un pin GND della scheda, non condiviso con la telecamera o altri moduli. La corrente che scorre in un filo di massa in comune fa leggere al sensore valori troppo alti (ad esempio circa 90 °C invece di 20 °C). Un condensatore da 0,1 µF tra i suoi pin VCC e GND, vicino al sensore, rende la lettura più stabile.
* **Motore Rumble (5V):** Qualsiasi motorino di vibrazione per gamepad con relativa scheda driver di base.
* **Interruttori SPDT a 2 vie:** Utilissimi per regolare direttamente via hardware (on/off) lo stato di Rumble, Solenoide o Fuoco Rapido *(nota: se non installi questi switch fisici, tali funzioni potranno comunque essere regolate via software dal menu).*

**Illuminazione e Display:**
* **NeoPixel:** È possibile utilizzare i moduli NeoPixel WS2812B per l'illuminazione dinamica e le reazioni in-game in tempo reale.
* **LED RGB:** È possibile utilizzare i classici LED RGB a 4 pin per l'illuminazione dinamica e le reazioni in-game in tempo reale.
* **Display OLED:** Un piccolo schermo 128x64 basato su I2C (2 fili/4 pin) modello **SSD1306**, utilissimo per avere un'interfaccia visiva per il menu, lo stato della connessione e il feedback dei contatori di vita/munizioni. È disabilitato in modo predefinito: abilitalo nella WebApp (**Impostazioni Gun → Periferiche I2C**), come spiegato nel [manuale](Lightgun_Book_IT#telecamera-display-e-impostazioni-di-avvio).

### Risorse e Guide all'Assemblaggio
Puoi trovare link per l'acquisto dei componenti e istruzioni di montaggio dettagliate all'interno del mio progetto hardware **[PICON-AS](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/)**.

Allego inoltre alcune guide grafiche per l'autocostruzione e la connessione dei componenti, originariamente fornite dal progetto OpenFIRE. *Nota bene: sebbene le immagini mostrino i collegamenti su un Raspberry Pi Pico (RP2040), la logica di cablaggio è identica e applicabile a qualsiasi pin configurato dell'ESP32-S3.*
* **[Guida Componenti OpenFIRE](assets/lightgun/docs/guide/OpenFIRE-Hardware-Guide_1.2.pdf)**

---

## Pinout di Default delle Board

Fai riferimento alle seguenti immagini per i pinout predefiniti delle schede illustrate sotto. 
> **Attenzione:** Ogni scheda supporta layout completamente personalizzati. Se decidi di saldare i componenti su pin differenti per comodità di cablaggio, potrai riassegnarli liberamente tramite la **OpenFIRE ESP32 WebApp**.

| ESP32-S3-DevKitC-1 | Waveshare ESP32-S3-PICO | Waveshare ESP32-S3-ZERO |
| :---: | :---: | :---: |
| <img src="assets/lightgun/docs/board_scheme/LIGHTGUN-ESP32S3-Devkit-C.svg" width="100%" alt="Pinout DevKitC-1"> | <img src="assets/lightgun/docs/board_scheme/LIGHTGUN-esp32-s3-pico.svg" width="100%" alt="Pinout S3-PICO"> | <img src="assets/lightgun/docs/board_scheme/LIGHTGUN-esp32-s3-zero.svg" width="100%" alt="Pinout S3-ZERO"> |

---

## Installazione e Flashing del Firmware

####  WEB FLASHER (Consigliato per qualsiasi utente)
Il modo più semplice, veloce e sicuro per installare o aggiornare il firmware. Non richiede l'installazione di driver o software esterni: viene eseguito interamente dal tuo browser.
* **Requisiti:** PC/Mac con Google Chrome, Microsoft Edge o Opera.

**[AVVIA OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=it)**

<a id="variante-scheda"></a>

> **Quale variante di scheda ho?** Scegli la scheda e la variante esatte, ad esempio **DevKitC-1 N16R8** o **N8R2**, **Waveshare ZERO N8R8** o **N4R2**. La sigla è stampata sullo schermo metallico del modulo o sul chip (ad esempio *ESP32-S3-WROOM-1-N16R8*, oppure *ESP32-S3FH4R2* su una Waveshare ZERO) ed è indicata nella descrizione del venditore: il numero dopo **N** (o **H**) è la memoria flash in MB, quello dopo **R** la PSRAM in MB. Se dopo l'installazione la scheda non si avvia o si riavvia di continuo, ripeti l'installazione scegliendo la variante corretta, usando se necessario la procedura BOOT/RESET della scheda.

---

#### *PER UTENTI ESPERTI:*
Se il tuo browser non supporta il Web Flasher, o se preferisci procedere tramite riga di comando o tool esterni, puoi scaricare ed installare i file specifici.

A differenza dei microcontrollori RP2040 (che utilizzano il drag-and-drop di file `.UF2`), l'ESP32-S3 richiede il caricamento di file binari (`.bin`) tramite comunicazione seriale. 

Per rendere questa operazione il più semplice possibile, nella pagina delle **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)** troverai pacchetti già pronti per ogni scheda supportata.

### Metodo 1: Procedura Semplificata con Script
Questo è il metodo più veloce e non richiede l'installazione di software aggiuntivi. I pacchetti sono disponibili per **Windows, Linux e MacOS**.

1. Vai alla pagina delle **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)** e scarica lo ZIP "Procedura Semplificata" relativo alla tua board e al tuo sistema operativo (es. `OpenFIRE-LIGHTGUN-ESP32_S3_WROOM1_DevKitC_1_N16R8-windows-64bit.zip`).
2. Estrai l'intero contenuto dell'archivio ZIP in una cartella sul tuo PC.
3. Collega la scheda ESP32-S3 al computer tramite cavo USB *(assicurati che sia un cavo dati, non solo per la ricarica)*.
4. Esegui lo script `flash_firmware` (su Windows sarà il file `.bat`).
5. Lo script cercherà automaticamente la porta seriale e ti guiderà nell'installazione.

> **Aggiornamento normale oppure installazione pulita**
> La versione 7.0.0 fornisce **un solo file per board**, senza varianti separate NoFS/Full o dedicate alle singole camere.
> * **Aggiornamento normale:** scrive il firmware senza cancellare impostazioni e calibrazioni salvate. Premi **Invio** nello script fornito.
> * **Installazione pulita:** cancella tutta la flash, poi scrive lo **stesso firmware**. Digita **1** nello script fornito. **Tutte le impostazioni e calibrazioni vengono eliminate**; i valori predefiniti vengono creati al primo avvio.
> Per il passaggio dalla 6.2.1 è consigliata l'installazione pulita. Annota prima le impostazioni, quindi riconfigura e ricalibra. Seleziona esattamente la board e la variante di flash/PSRAM.

### Metodo 2: Installazione Manuale
Per gli utenti avanzati che preferiscono utilizzare tool grafici come **NodeMCU PyFlasher** o l'utility a riga di comando **esptool**, nella pagina delle Release sono forniti i file `.bin` merged per l'indirizzo `0x0`. Con esptool 5.x fornito nei pacchetti, la scrittura pulita usa `write-flash --erase-all`; ometti `--erase-all` per un aggiornamento normale. Il flashing avviene tramite USB locale, non tramite Wi-Fi o dongle wireless.

---

### Risoluzione dei Problemi (Troubleshooting)

* **Ingresso in modalità aggiornamento:** su una lightgun con la 7.0.0, tieni premuti **Grilletto + A all'accensione per circa 2 secondi**; l'OLED, se presente, mostra **Ready for firmware update**. Collega la porta USB OTG della lightgun, non il dongle. Se la pistola è in funzionamento normale, il Web Flasher può anche riavviarla da solo in modalità aggiornamento; un riavvio software fa scomparire e ricomparire la porta, quindi attendi, riavvia la procedura e seleziona la nuova porta. Per prima installazione, firmware precedenti o recupero, usa la procedura **BOOT/RESET** della board. Il BOOT sulla scheda non è il pulsante B della lightgun.
* **Falso Positivo Antivirus (Windows):** Lo script utilizza `esptool.exe` originale di Espressif. Alcuni antivirus potrebbero bloccarlo o segnalarlo come falso positivo. Il file è sicuro al 100%, potresti doverlo aggiungere alle eccezioni temporanee.
* **Configurazione dopo l'installazione:** apri la **[WebApp OpenFIRE ESP32](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=it)**, oppure usa la WebApp integrata offline descritta sotto.

## Configurazione con la WebApp

* **Online:** apri la [WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=it) in un browser desktop con supporto Web Serial (per esempio Chrome o Edge), quindi seleziona la lightgun o il dongle associato.
* **Offline:** tieni premuto **B all'accensione per circa 2 secondi**. Collegati a **OpenFIRE_Config** e apri **http://192.168.4.1** oppure **http://openfire.local** nel browser normale, dopo aver accettato la rete senza Internet. Con un cavo dati USB OTG puoi invece usare **http://192.168.7.1** tramite rete USB (NCM), se supportata dal computer.
* **Salva e riavvia:** salva la configurazione, disconnettiti dalla WebApp e riavvia senza premere pulsanti per tornare alla modalità normale. In modalità WebApp USB la porta seriale virtuale è assente, quindi strumenti seriali come MAMEHOOKER non sono disponibili fino a quel riavvio.

Consulta il [manuale operativo](Lightgun_Book_IT#configurazione-con-la-webapp) per procedura completa, scelta della telecamera, combinazioni e limiti dei collegamenti.

## Sequenza di Avvio e Connettività

Durante un avvio normale (senza combinazioni speciali di pulsanti), il firmware esegue la seguente sequenza di inizializzazione. Ecco cosa succede passo dopo passo:

### 1. Calibrazione Automatica del Joystick
Se hai installato un joystick analogico, il sistema ne rileva il centro (punto zero) non appena riceve alimentazione.
> [!IMPORTANT]
> La procedura dura circa due secondi. Durante questa fase **NON toccare il joystick** per garantire una calibrazione corretta.

### 2. Gestione della Connettività (USB vs Wireless)
Il sistema determina in modo intelligente come comunicare con il PC:
* **Connessione via Cavo:** Durante l'avvio normale, se il cavo USB è già collegato al PC, la lightgun entra in modalità cablata e disabilita la radio per risparmiare energia. L'avvio speciale con B abilita invece la rete di configurazione.
* **Connessione Wireless (ESP-NOW):** Se il cavo USB è scollegato, inizia la sequenza senza fili:
  1. Il **Dongle** (già collegato al PC) scansiona l'ambiente, seleziona il canale Wi-Fi con minori interferenze per garantire una trasmissione ottimale e si mette in ascolto.
  2. La **Lightgun** trasmette ("pubblicizza") la sua presenza su tutti i canali a ripetizione, fino a quando un Dongle libero non le risponde. *(Nota: se in questa fase di attesa decidi di collegare il cavo USB, il sistema interrompe la ricerca e passa istantaneamente alla modalità cablata).*
  3. Una volta rilevato il Dongle, avviene l'**associazione (Pairing)**. Da questo momento, il PC gestirà la periferica esattamente come se fosse collegata via cavo, senza alcuna differenza di prestazioni.

### 3. Ricerca del Pedale Wireless (Opzionale)
Subito dopo l'associazione con il Dongle (con **Pedale wireless** abilitato in **Impostazioni Gun** e nessuno dei due ingressi del pedale assegnato a un pin cablato), la pistola avvia una finestra di **10 secondi** in cui cerca un Pedale wireless libero sul canale radio appena concordato.
* Se trova un Pedale, lo associa al suo profilo. I LED sul pedale indicheranno fisicamente a quale Player è stato assegnato.
* Se non usi un pedale wireless, disabilita **Pedale wireless** e salva per saltare la ricerca.
* Il pedale wireless viene cercato solo quando la pistola si collega tramite il Dongle. Se la pistola è collegata al computer con il cavo USB, usa invece un pedale cablato.
* Se non trova alcun Pedale allo scadere dei 10 secondi, il processo di avvio si conclude regolarmente e si è pronti a giocare (il pedale è del tutto facoltativo).

### 4. Riconnessione Rapida
In caso di spegnimento e riavvio della sola lightgun (ad esempio per spegnimento per batteria scarica), il sistema cercherà prioritariamente l'ultimo Dongle e l'ultimo Pedale a cui era associata per garantire una connessione quasi istantanea. 
* *Nota bene:* Questa riconnessione veloce avviene solo se il Dongle e il Pedale sono rimasti ininterrottamente alimentati dopo il primo pairing. Se sono stati riavviati, torneranno in stato di "nuova ricerca" e la lightgun dovrà effettuare una scansione completa dei canali.

### 5. Stato della Connessione (Feedback Visivo)
Se la tua lightgun è dotata di un display OLED, l'interfaccia principale mostrerà un'icona in alto per confermare lo stato di lavoro:
* **Icona Wi-Fi:** Connessione stabilita tramite Dongle wireless.
* **Icona USB:** Connessione cablata attiva.

---

## Manuale Operativo e Istruzioni d'Uso

> [!IMPORTANT]
> **Hai terminato l'assemblaggio e flashato il firmware? Ottimo lavoro, ma non è finita qui!**
> 
> Per poter utilizzare correttamente la tua lightgun e sfruttarne appieno le potenzialità, è **fondamentale** capire come interagire con il sistema. La pistola possiede menu interni, combinazioni di pulsanti e procedure di calibrazione specifiche che devi conoscere.

Nel **Manuale Operativo** troverai tutte le informazioni essenziali su:

* **Procedura di Calibrazione:** Come effettuare la calibrazione a schermo per garantire una mira perfetta (line-of-sight).
* **Comandi e Scorciatoie:** Quali sono le funzioni dei pulsanti predefiniti e come accedere alla "Modalità Pausa".
* **Gestione dei Profili:** Come passare da un profilo all'altro e salvare le tue configurazioni sulla memoria della pistola.
* **Regolazioni On-the-Fly:** Come accendere/spegnere Rumble e Solenoide direttamente dalla pistola e regolare la sensibilità della telecamera IR.

**[CLICCA QUI PER LEGGERE IL MANUALE OPERATIVO COMPLETO](Lightgun_Book_IT)**

---

## Informazioni Tecniche per gli Sviluppatori

Questa guida è scritta per chi usa la lightgun. Se desideri modificare il codice sorgente o contribuire al progetto, il firmware si compila con **PlatformIO** usando la configurazione di progetto inclusa in questo repository.
