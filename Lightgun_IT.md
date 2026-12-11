# Lightgun Firmware (ESP32-S3)

Tutto quello che serve per costruire la lightgun e installarne il firmware: i componenti, come collegarli, quale scheda scegliere e cosa succede quando la accendi. Una volta costruita, il [manuale operativo](Lightgun_Book_IT) ti guida in configurazione, calibrazione e gioco.

---

## Requisiti Hardware

Per una pistola funzionante serve pochissimo: una scheda, una telecamera, quattro emettitori IR e un grilletto. Da lì puoi aggiungere pulsanti, rinculo, vibrazione, luci e display, fino a una pistola arcade completa.

L'immagine qui sotto mostra la costruzione di riferimento (dal progetto PICON-AS), con i componenti essenziali e i moduli opzionali supportati dal firmware.

<p align="center">
  <img src="assets/lightgun/docs/img/picon_AS_opzioni_refactory.png" alt="Schema Architettura Hardware Lightgun" width="100%">
</p>

### Componenti Obbligatori (Essenziali)
Per mirare e sparare servono:

* **Microcontrollore:** una scheda **ESP32-S3**. Schede consigliate e testate:
  * *ESP32-S3-WROOM1-DevKitC-1*
  * *Waveshare ESP32-S3-PICO*
  * *Waveshare ESP32-S3-ZERO (Mini)*
  * **Antenna:** lascia libera una piccola area intorno all'antenna della scheda (l'antenna stampata all'estremità del modulo ESP32-S3). Non far passare fili sopra o a ridosso e non coprirla con metallo: fili che toccano l'antenna riducono molto la portata e l'affidabilità del collegamento wireless.
* **Sensore Ottico:** una **DFRobot SEN0158 / Wii Cam**, una **PixArt PAJ7025R2** o una **PixArt PAJ7025R3** (ottica grandangolare). Lo stesso firmware funziona con tutte e tre: seleziona la tua in **Impostazioni Gun → Modello TELECAMERA** (dopo aver attivato **Sblocca modifica TELECAMERA**), assegna i suoi pin nel **Layout Scheda**, poi salva. Ripeti la calibrazione dopo aver cambiato telecamera o lente.
  * DFRobot / Wii Cam si collega in **I2C** (**SDA telecamera**, **SCL telecamera**). Una telecamera Wii senza la scheda DFRobot richiede anche un segnale di clock: la pistola lo genera sul pin a cui assegni **Clock Wii Cam**.
  * PAJ7025R2 / R3 si collegano in **SPI** (**SPI MISO**, **MOSI**, **SCK** e **CS telecamera**), oltre ad alimentazione e massa; rispetta cablaggio e alimentazione del tuo modulo telecamera.
  * **Quale scegliere?** La DFRobot SEN0158 non è più in produzione; al suo posto si può usare una telecamera Wii, con la stessa impostazione **DFRobot SEN0158 / WiiCam** (quella predefinita dopo un'installazione pulita). Le PixArt PAJ7025R2 e R3 sono le telecamere più recenti e prestanti: richiedono il collegamento SPI ed emettitori da 850 nm, e misurano anche la luminosità di ogni punto IR, mostrata nel test IR della WebApp. L'ottica grandangolare della R3 è adatta a chi gioca vicino allo schermo, anche se da sola non dà più precisione o portata. Link per l'acquisto e collegamenti delle telecamere supportate sono sul [sito PICON-AS](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/).
* **Emettitori IR:** 4 LED infrarossi, **da 940 nm per DFRobot / Wii Cam** e **da 850 nm per PixArt PAJ7025R2 / R3**. Le barre sensore Wii vanno bene solo con la telecamera DFRobot/Wii. Dai ai LED un'alimentazione e una limitazione di corrente adatte. Esempio: l'OSRAM SFH 4547 (940 nm) è adatto a DFRobot/Wii, non alle telecamere PixArt.
* **Input Primario:** almeno 1 interruttore, usato come grilletto.

### Componenti Altamente Consigliati
La pistola funziona anche con il solo grilletto, ma la maggior parte dei giochi per lightgun richiede anche:
* **Pulsanti A e B:** 2 interruttori in più, per ricaricare e per le azioni secondarie.

### Moduli Opzionali:
Aggiungi quello che serve alla tua costruzione:

**Interruttori (Pulsanti):**
Oltre al grilletto il firmware gestisce fino a 13 pulsanti, tutti assegnabili nella WebApp OpenFIRE ESP32 (le immagini dei pinout più sotto mostrano le assegnazioni predefinite); funzionano anche pulsanti e pedali normalmente chiusi (**NC**):
* **Pulsante C:** un pulsante in più oltre ad A e B.
* **Modulo D-Pad:** un interruttore di navigazione a 5 vie (Su, Giù, Sinistra, Destra, e Centro, usato come pulsante Home che entra in modalità pausa).
* **Pulsanti di Sistema:** 2 pulsanti per *Start* e *Select*.
* **Switch a Pompa:** un interruttore per la ricarica a pompa.
* **Pulsante Pedale:** un interruttore per il pedale principale *(non assegnarlo se usi il pedale wireless)*.
* **Pulsante Pedale alternativo:** un interruttore per un secondo pedale, per i giochi che lo usano *(non assegnarlo se usi il pedale wireless)*.

**Controlli Aggiuntivi:**
* **Joystick Analogico:** un modulo joystick analogico a 2 assi.

**Force feedback, feedback aptico e interruttori fisici:**
* **Solenoide (12V-24V):** qualsiasi solenoide con la sua scheda driver MOSFET *(richiede un alimentatore separato regolabile da 12-24V)*.
  * *Per costruzioni completamente senza fili:* solo con solenoidi a 12 V puoi usare una batteria Li-ion da 3,7 V ad alta scarica (almeno 10 A) con una scheda booster potente come l'**MP3429** (3,7 V -> 12 V). Vanno bene sia le 18650 sia le 21700, ma per una durata ragionevole è vivamente consigliata una **21700**.
  * *Attenzione alle interferenze (EMI):* i solenoidi possono causare disconnessioni USB o radio se il cablaggio è troppo sottile. Usa per il solenoide fili di alimentazione di almeno **24 AWG**.
* **Sensore di Temperatura (TMP36):** posizionato a contatto con il solenoide, lo protegge dal surriscaldamento durante le sessioni lunghe.
  * *Consiglio di cablaggio:* collega il GND del sensore con un filo dedicato direttamente a un pin GND della scheda, non condiviso con la telecamera o altri moduli. La corrente che scorre in un filo di massa in comune fa leggere al sensore valori troppo alti (ad esempio circa 90 °C invece di 20 °C). Un condensatore da 0,1 µF tra i suoi pin VCC e GND, vicino al sensore, rende la lettura più stabile.
* **Motore Rumble (5V):** qualsiasi motorino di vibrazione per gamepad con una semplice scheda driver.
* **Interruttori SPDT a 2 vie:** per accendere e spegnere Rumble, Solenoide o Fuoco Rapido con un interruttore fisico. Collega ogni interruttore tra il suo pin e GND, poi assegna il pin (**Interruttore Rumble**, **Interruttore Solenoide** o **Interruttore Autofire**) in **Layout Scheda**: chiuso è acceso, aperto è spento, e l'interruttore ha la precedenza sul menu di pausa. Senza interruttori, rumble e solenoide si comandano dal menu di pausa. Si può usare anche un interruttore normalmente chiuso: spunta **NC** accanto al suo pin (vedi [Ingressi normalmente chiusi (NC)](Lightgun_Book_IT#ingressi-normalmente-chiusi-nc)). La scheda **Gun Tests** della WebApp mostra se ogni interruttore è acceso.

**Illuminazione e Display:**
* **NeoPixel:** moduli NeoPixel WS2812B per luci che reagiscono al gioco in tempo reale.
* **LED RGB:** classici LED RGB a 4 pin, per lo stesso scopo.
* **Display OLED:** un piccolo schermo I2C **SSD1306** da 128x64 (4 pin) per i menu, lo stato della connessione e i contatori di vite/munizioni, e per guidarti nella calibrazione. È disattivato per impostazione predefinita: attivalo nella WebApp (**Impostazioni Gun → Periferiche I2C**), come spiegato nel [manuale](Lightgun_Book_IT#telecamera-display-e-impostazioni-di-avvio).

**Mirino Video:**
* **OpenFIRE Scope:** un display rotondo montato sulla pistola come mirino, che mostra il gioco ingrandito intorno al punto in cui miri, con il video inviato dal PC tramite uno Scope Dongle e l'OpenFIRE Scope Daemon. Servono **4 fili**: 5V, GND e due pin liberi della pistola per i dati. Assegna i due pin a **UART TX SCOPE** e **UART RX SCOPE** in **Layout Scheda** ([come configurarlo](Lightgun_Book_IT#mirino-video), [guida dello scope](Scope_IT)).

### Risorse e Guide all'Assemblaggio
Link per l'acquisto dei componenti e istruzioni di montaggio passo per passo sono nel mio progetto hardware **[PICON-AS](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/)**.

È inclusa anche la guida illustrata del progetto OpenFIRE per il collegamento dei componenti. *Le immagini mostrano un Raspberry Pi Pico (RP2040), ma i collegamenti sono gli stessi su qualsiasi pin dell'ESP32-S3 che assegni.*
* **[Guida Componenti OpenFIRE](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/lightgun/docs/guide/OpenFIRE-Hardware-Guide_1.3.pdf)**

---

## Pinout Predefiniti delle Schede

Le immagini qui sotto mostrano l'assegnazione predefinita dei pin di ogni scheda.
> **Nota:** puoi riassegnare le funzioni dei pin disponibili. Se è più comodo saldare un componente su un altro pin adatto, cambialo nella sezione **Layout Scheda** della **WebApp OpenFIRE ESP32**; lascia liberi i pin riservati a USB, avvio o altre funzioni della scheda.
> * **Telecamere SPI e OLED su schede compatte:** l'ESP32-S3-DevKitC-1 include pin predefiniti sia per la telecamera I2C sia per quella SPI (PAJ7025 R2/R3). Sulle Waveshare ESP32-S3-PICO ed ESP32-S3-ZERO sono mappati di default solo i pin per la telecamera I2C; se usi una telecamera SPI PixArt PAJ7025 R2/R3—o un display OLED sulla ZERO—attiva **Usa pin personalizzati** in **Layout Scheda** e assegna i pin desiderati tra quelli liberi.
> * Puoi anche salvare il layout in un file e ricaricarlo in seguito (vedi [Salvare il layout dei pin in un file](Lightgun_Book_IT#salvare-il-layout-dei-pin-in-un-file)).

| ESP32-S3-DevKitC-1 | Waveshare ESP32-S3-PICO | Waveshare ESP32-S3-ZERO |
| :---: | :---: | :---: |
| <img src="assets/lightgun/docs/board_scheme/LIGHTGUN-ESP32S3-Devkit-C.svg" width="100%" alt="Pinout DevKitC-1"> | <img src="assets/lightgun/docs/board_scheme/LIGHTGUN-esp32-s3-pico.svg" width="100%" alt="Pinout S3-PICO"> | <img src="assets/lightgun/docs/board_scheme/LIGHTGUN-esp32-s3-zero.svg" width="100%" alt="Pinout S3-ZERO"> |

---

## Installazione e Flashing del Firmware

#### WEB FLASHER (Consigliato per qualsiasi utente)
Il modo consigliato per installare o aggiornare il firmware. Niente da installare: funziona nel browser.
* **Requisiti:** un computer con Google Chrome, Microsoft Edge o Opera. Sulle schede con due porte USB (come l'*ESP32-S3-DevKitC-1*), collegati alla porta **USB OTG** (etichettata **USB**, di fronte al LED RGB) con un cavo dati USB.

**[AVVIA OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=it)**

Scegli **Lightgun**, la tua scheda e la sua variante esatta, poi **Aggiornamento Base** per conservare le impostazioni oppure **Installazione Pulita** per cancellare tutto (consigliata per una scheda nuova, o quando la scheda aveva prima un altro firmware).

<a id="variante-scheda"></a>

> **Quale variante di scheda ho?** Scegli la scheda e la variante esatte, ad esempio **DevKitC-1 N16R8** o **N8R2**, **Waveshare ZERO N8R8** o **N4R2**. La sigla è stampata sulla schermatura metallica del modulo o sul chip (ad esempio *ESP32-S3-WROOM-1-N16R8*, oppure *ESP32-S3FH4R2* su una Waveshare ZERO) ed è indicata nella descrizione del venditore: il numero dopo **N** (o **H**) è la memoria flash in MB, quello dopo **R** la PSRAM in MB. Se dopo l'installazione la scheda non si avvia o si riavvia di continuo, ripeti l'installazione scegliendo la variante corretta, usando se necessario i pulsanti BOOT/RESET della scheda.

---

#### *PER UTENTI ESPERTI:*
Se il tuo browser non supporta il Web Flasher, o preferisci la riga di comando, puoi installare manualmente i file del firmware. L'ESP32-S3 si programma con file binari (`.bin`) attraverso la sua porta USB; nella pagina delle **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)** trovi pacchetti pronti per ogni scheda supportata.

### Metodo 1: Procedura Semplificata con Script
Il metodo più veloce, senza nient'altro da installare. I pacchetti sono disponibili per **Windows, Linux e macOS**.

1. Nella pagina delle **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)** scarica lo ZIP "Procedura Semplificata" per la tua scheda e il tuo sistema operativo (es. `OpenFIRE-LIGHTGUN-ESP32_S3_WROOM1_DevKitC_1_N16R8-windows-64bit.zip`).
2. Estrai tutto lo ZIP in una cartella del computer.
3. Collega la scheda con un cavo USB *(un cavo dati, non solo di ricarica; su schede con due porte come la DevKitC-1, usa la porta **USB OTG** etichettata **USB**)*.
4. Esegui lo script `flash_firmware` (`.bat` su Windows, `.sh` su Linux e macOS).
5. Lo script trova da solo la porta seriale e ti guida nell'installazione.

> **Aggiornamento normale oppure installazione pulita**
>
> C'è **un solo file per scheda**, qualunque sia la telecamera.
> * **Aggiornamento normale:** scrive il firmware e conserva impostazioni e calibrazioni salvate. Premi **Invio** nello script.
> * **Installazione pulita:** cancella tutta la flash, poi scrive lo **stesso firmware**. Digita **1** nello script. **Tutte le impostazioni e calibrazioni vengono eliminate**; i valori predefiniti vengono creati al primo avvio.
>
> Prima di un'installazione pulita annota le impostazioni: dopo, configura e calibra di nuovo la pistola.

### Metodo 2: Installazione Manuale
Con **esptool** o un programma grafico come **NodeMCU PyFlasher**, scrivi il singolo file `.bin` della pagina Releases all'indirizzo `0x0`. Per un'installazione pulita con esptool 5.x aggiungi `--erase-all` a `write-flash`; omettilo per un aggiornamento normale. L'installazione passa sempre dalla porta USB della scheda, non dal Wi-Fi o dal dongle wireless.

---

### Risoluzione dei Problemi (Troubleshooting)

* **Ingresso in modalità aggiornamento:** su una pistola che ha già questo firmware tieni premuti **Grilletto + A all'accensione per circa 2 secondi**; l'OLED, se presente, mostra **Ready for firmware update**. Collega la porta USB OTG della pistola, non il dongle. Se la pistola è in funzionamento normale, il Web Flasher può anche riavviarla da solo in modalità aggiornamento: la porta scompare e ricompare, quindi attendi, ricomincia e seleziona la nuova porta. Per la prima installazione, firmware precedenti o un recupero, usa i pulsanti **BOOT/RESET** della scheda. Il BOOT della scheda non è il pulsante B della pistola.
* **Falso positivo dell'antivirus (Windows):** lo script usa l'`esptool.exe` originale di Espressif, che alcuni antivirus possono bloccare o segnalare. Scarica il pacchetto dalla pagina Releases ufficiale e verificane la provenienza prima di consentirne l'esecuzione; non disattivare l'antivirus globalmente.
* **Dopo l'installazione:** apri la **[WebApp OpenFIRE ESP32](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=it)**, oppure usa la WebApp offline descritta sotto.

<a id="modalita-aggiornamento-manuale"></a>

**BOOT/RESET, per la prima installazione o un recupero:** su una scheda ESP32-S3 con entrambi i pulsanti, tieni premuto **BOOT**, premi e rilascia **RESET** (a volte indicato come **EN**), poi rilascia **BOOT**. Seleziona la porta che compare e installa il firmware. È la [procedura di ingresso manuale in modalità download](https://docs.espressif.com/projects/esptool/en/latest/esp32s3/advanced-topics/boot-mode-selection.html#manual-bootloader) descritta da Espressif; se la tua scheda ha pulsanti diversi, segui le sue istruzioni. Dopo l'installazione riavvia o spegni e riaccendi la scheda senza tenere premuto BOOT.

## Configurazione con la WebApp

* **Online:** apri la [WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=it) con Chrome o Edge su computer, poi seleziona la lightgun o il dongle associato.
* **Offline:** accendi la pistola tenendo premuto **B** per circa 2 secondi. Collegati a **OpenFIRE_Config**, accetta la rete senza Internet, poi apri **http://openfire.local** oppure **http://192.168.4.1** nel browser normale. Con un cavo dati USB puoi invece aprire **http://192.168.7.1**, se il computer supporta la rete via USB (NCM).
* **Salva e riavvia:** salva, chiudi la WebApp, poi riavvia la pistola senza tenere premuti pulsanti per tornare al gioco normale. Mentre la WebApp offline è attiva, i programmi seriali come MAMEHOOKER non possono usare la porta USB della pistola.

Il [manuale operativo](Lightgun_Book_IT#configurazione-con-la-webapp) spiega ogni passaggio, la scelta della telecamera, i pulsanti all'avvio e i limiti di ogni collegamento.

## Sequenza di Avvio e Connettività

Ecco cosa fa la pistola a un avvio normale, senza combinazioni di pulsanti:

### 1. Calibrazione Automatica del Joystick
Se è montato un joystick analogico, la pistola ne legge la posizione centrale appena riceve alimentazione.
> [!IMPORTANT]
> Ci vogliono circa due secondi: nel frattempo **non toccare il joystick**.

### 2. Gestione della Connettività (USB vs Wireless)
La pistola sceglie da sola come comunicare con il computer:
* **Cavo USB:** se all'avvio il cavo è collegato al computer, la pistola gioca via cavo e spegne la radio per risparmiare energia. (L'avvio con B accende invece la rete di configurazione.)
* **Senza fili (ESP-NOW):** senza il cavo parte la sequenza wireless:
  1. Il **dongle**, già inserito nel computer, sceglie il canale radio con meno interferenze e si mette in attesa.
  2. La **pistola** si annuncia su tutti i canali finché un dongle libero non risponde. *(Se nel frattempo colleghi il cavo USB, la pistola smette di cercare e gioca via cavo.)*
  3. I due si **associano**. Da questo momento il computer vede la pistola esattamente come se fosse collegata via cavo, con le stesse prestazioni.

### 3. Ricerca del Pedale Wireless (Opzionale)
Subito dopo l'associazione con il dongle (con **Pedale wireless** attivo in **Impostazioni Gun** e nessun pin di pedale cablato assegnato), la pistola cerca un pedale wireless libero per **10 secondi**.
* Se lo trova si associano, e i LED del pedale mostrano il numero del giocatore.
* Se non usi un pedale wireless, disattiva **Pedale wireless** e salva, per saltare la ricerca.
* Il pedale viene cercato solo quando la pistola gioca tramite il dongle; con la pistola collegata via cavo USB, usa un pedale cablato.
* Se nessun pedale risponde entro 10 secondi, l'avvio si conclude normalmente e sei pronto a giocare.

### 4. Riconnessione Rapida
Se viene spenta e riaccesa solo la pistola (ad esempio quando la batteria si scarica), cerca per primi il dongle e il pedale a cui era associata e si ricollega quasi all'istante.
* *Nota:* funziona solo se nel frattempo dongle e pedale sono rimasti accesi. Dopo aver riavviato il dongle, riavvia anche il pedale wireless, se utilizzato, e poi la pistola: il dongle potrebbe aver scelto un canale radio diverso. Se riavvii soltanto il pedale, riavvia anche la pistola.

### 5. Stato della Connessione (Feedback Visivo)
Con un display OLED, un'icona in alto indica il collegamento:
* **Icona Wi-Fi:** collegata tramite il dongle wireless.
* **Icona USB:** collegata via cavo.

### 6. Risparmio Energetico Wireless
Quando la pistola funziona a batteria e gioca tramite il dongle, entra in standby dopo un periodo di inattività, per esempio quando la appoggi: **15 minuti** per impostazione predefinita, oppure il tempo scelto nella WebApp in **Impostazioni Gun → Input / Output → Risparmio energetico wireless, standby dopo:** (**Disabilitato**, 5, 15, 30 o 60 minuti).
* In standby la radio e il display OLED sono spenti, e il LED della scheda lampeggia debolmente in ambra ogni 3 secondi.
* **Premi il grilletto** per riprendere: la pistola si ricollega allo stesso dongle e questa pressione non viene inviata come sparo.
* Se il dongle non risponde più (per esempio il computer è stato spento), la pistola riparte come all'accensione.
* **Potenza di trasmissione:** con **Visualizza > Mostra Impostazioni Non Sicure**, **Impostazioni Gun → Input / Output → Potenza di trasmissione wireless:** imposta la potenza con cui la pistola trasmette al dongle e al pedale, da 2 a 20 dBm (predefinito **16,5 dBm**). Più bassa consuma meno batteria ma riduce la portata. Vale dal prossimo avvio.
* **Mirino video:** se presente, spegne display e radio insieme alla pistola e si risveglia con lei.
* Dettagli nel [manuale operativo](Lightgun_Book_IT#telecamera-display-e-impostazioni-di-avvio).

---

## Manuale Operativo e Istruzioni d'Uso

> [!IMPORTANT]
> **Pistola costruita e firmware installato? Ottimo lavoro, ci sei quasi!**
>
> La pistola ha un menu di pausa, combinazioni di pulsanti e una procedura di calibrazione che vale la pena conoscere prima di iniziare a giocare.

Il **Manuale Operativo** spiega:

* **Calibrazione:** come calibrare perché il puntatore arrivi esattamente dove miri.
* **Comandi e scorciatoie:** i pulsanti predefiniti e come entrare in modalità pausa.
* **Profili:** come cambiare profilo e salvare le impostazioni nella pistola.
* **Regolazioni al volo:** accendere e spegnere rumble e solenoide e regolare la sensibilità della telecamera IR direttamente dalla pistola.

**[CLICCA QUI PER LEGGERE IL MANUALE OPERATIVO COMPLETO](Lightgun_Book_IT)**

---

## Informazioni Tecniche per gli Sviluppatori

Questa guida è per chi costruisce e usa la pistola. Per modificare il firmware o contribuire al progetto, consulta la [guida alla compilazione](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/lightgun/docs/COMPILING.md#versione-italiana): il firmware si compila con **PlatformIO**, usando la configurazione inclusa in questo repository.
