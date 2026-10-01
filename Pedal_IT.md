# Pedal Firmware (ESP32-S3)

Il pedale wireless è pensato per i giochi arcade di tipo "cover shooter", come la serie *Time Crisis*, in cui il pedale serve a mettersi al riparo e a uscire per sparare. 
Operando in modalità completamente senza fili, consente all'utente di posizionarlo liberamente sul pavimento, eliminando qualsiasi fastidioso vincolo fisico con il PC o con la pistola. Per soddisfare i severi requisiti di reattività imposti dai giochi arcade, il pedale sfrutta la potenza del protocollo ESP-NOW, garantendo latenze bassissime. 
Il sistema è totalmente "Plug & Play" e non richiede alcun software di gestione aggiuntivo: la Lightgun riceve istantaneamente il segnale wireless dal pedale e lo traduce in un input standard, esattamente come se quest'ultimo fosse collegato fisicamente via cavo.

## Hardware Supportato e Cablaggio

Per realizzare il Pedale Wireless, dovrai cablare i componenti su una scheda di sviluppo standard. Puoi utilizzare board come la compattissima **Waveshare ESP32-S3-ZERO** (la più consigliata per motivi di spazio all'interno dello chassis del pedale), la **Waveshare ESP32-S3-PICO** o la classica **ESP32-S3-DevKitC-1**.

**Antenna:** lascia libera una piccola area intorno all'antenna della scheda (l'antenna stampata all'estremità del modulo ESP32-S3). Non far passare fili sopra o a ridosso e non coprirla con parti metalliche: fili che toccano l'antenna riducono molto la portata e l'affidabilità del collegamento wireless.

### Componenti del Pedale

Il firmware gestisce fino a due pedali fisici e fornisce un feedback visivo tramite 4 LED.

| Componente | Tipologia | Descrizione |
| :--- | :---: | :--- |
| **Pedale 1 (Principale)** | **Obbligatorio** | Il microswitch o pulsante fisico del pedale. Senza questo ingresso, il dispositivo non ha utilità. |
| **Pedale 2 (Secondario)** | *Opzionale* | Un secondo ingresso per configurazioni a doppio pedale (es. per titoli arcade specifici o funzioni extra). |
| **4x LED di Stato** | *Opzionali* | Quattro LED standard per visualizzare lo stato dell'avvio, la ricerca e l'avvenuta connessione. |

> [!NOTE]
> **I LED e il secondo pedale non sono obbligatori per il funzionamento di base.** Se decidi di ometterli, assicurati comunque di non collegare i relativi contatti. 

Ecco gli schemi grafici delle varie schede per l'utilizzo come Pedale:

| Waveshare ESP32-S3-PICO | Waveshare ESP32-S3-ZERO | ESP32-S3-DevKitC-1 |
| :---: | :---: | :---: |
| <img src="assets/pedal/docs/board_scheme/PEDAL-esp32-s3-pico.svg" width="100%" alt="Pinout Pedal PICO"> | <img src="assets/pedal/docs/board_scheme/PEDAL-esp32-s3-zero.svg" width="100%" alt="Pinout Pedal ZERO"> | <img src="assets/pedal/docs/board_scheme/PEDAL-ESP32S3-Devkit-C.svg" width="100%" alt="Pinout Pedal DevKitC"> |

<br>

<p align="center">
  <b>Esempio pratico di cablaggio su Breadboard (Waveshare ESP32-S3-ZERO):</b><br><br>
  <img src="assets/pedal/docs/img/pedal_bb.png" width="80%" alt="Schema di collegamento su breadboard per Pedal ZERO">
</p>

---

## Installazione e Flashing del Firmware

Nel Web Flasher scegli **Pedal**, la scheda esatta e la sua variante flash/PSRAM. Usa il firmware della stessa release della lightgun (7.0.0). Installa il firmware dalla porta USB del dispositivo stesso: le combinazioni Grilletto + A / B all’avvio della lightgun non si applicano a questa scheda. Se serve la modalità download, usa i suoi comandi fisici BOOT/RESET.

####  WEB FLASHER (Consigliato per qualsiasi utente)
Il modo più semplice, veloce e sicuro per installare o aggiornare il firmware. Non richiede l'installazione di driver o software esterni: viene eseguito interamente dal tuo browser.
* **Requisiti:** PC/Mac con Google Chrome, Microsoft Edge o Opera.

**[AVVIA OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=it)**

---

#### *PER UTENTI ESPERTI:*
Se il tuo browser non supporta il Web Flasher, o se preferisci procedere tramite riga di comando o tool esterni, puoi scaricare ed installare i file specifici.

Il processo di caricamento del firmware (flashing) è identico a quello previsto per la Lightgun e per il Dongle. 

### Procedura Semplificata con Script
Questo è il metodo più veloce e non richiede l'installazione di software aggiuntivi sul computer.

1. Vai alla pagina delle **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)**.
2. Scarica lo ZIP "Procedura Semplificata" relativo al tuo specifico modello di pedale e al tuo sistema operativo (es. `OpenFIRE-PEDAL-WAVESHARE_ESP32_S3_ZERO_N8R8-windows-64bit.zip`). 
   > *Attenzione: assicurati di scegliere il file esatto per la tua scheda.*
3. Estrai l'intero contenuto dell'archivio ZIP in una cartella sul tuo PC.
4. Collega il dispositivo al PC tramite porta USB.
5. Esegui lo script `flash_firmware` (su Windows sarà il file `.bat`) e segui le istruzioni a schermo.

### Risoluzione dei Problemi (Troubleshooting)
* **Il Flashing non parte (Connecting...):** Alcune schede possono essere restie a entrare automaticamente in modalità download. Se lo script si blocca ripetendo la scritta `Connecting...`, tieni premuto il piccolo pulsante fisico **BOOT** (o `B`) presente sul dispositivo finché l'installazione non inizia.
* **Falso Positivo Antivirus (Windows):** Lo script utilizza l'utility `esptool.exe` originale di Espressif. Alcuni software antivirus potrebbero bloccarlo o segnalarlo come falso positivo. Il file è sicuro al 100%; potresti doverlo aggiungere momentaneamente alle eccezioni.
* **Installazione Manuale:** Per gli utenti avanzati, nella pagina delle Release sono forniti anche i singoli file `.bin` da flashare manualmente utilizzando tool grafici come NodeMCU PyFlasher.

---

## Sequenza di Avvio e Sincronizzazione (Pairing)

**Prima dell’associazione:** nella WebApp della lightgun abilita **Pedale wireless**, lascia non assegnati entrambi gli ingressi dei pedali cablati, salva e riavvia la pistola. Un pedale cablato mappato su uno dei due ingressi impedisce la ricerca del pedale wireless. Se non usi un pedale wireless, disabilita l’opzione per saltare la ricerca. Il pedale wireless funziona solo con una pistola collegata tramite il dongle; quando la pistola è collegata al computer con il cavo USB il pedale non viene cercato, quindi usa invece un pedale cablato.

Il Pedale opera in totale autonomia e senza interruttori di pairing. L'associazione con la Lightgun avviene in una specifica "finestra temporale" all'avvio.

Ecco cosa succede per instaurare la connessione:

1. **Accensione del Pedale:** Appena alimentato (tramite batteria o power bank), il Pedale si mette in stato di "ascolto silenzioso" *(se hai collegato i 4 LED, vedrai un'animazione che indica lo stato di attesa, con i LED che scorrono avanti e indietro come KITT di Supercar)*.
2. **Finestra di Ricerca della Lightgun:** Quando accendi la tua Lightgun wireless, quest'ultima si collega prima al Dongle sul PC. Immediatamente dopo, se l’opzione indicata sopra è abilitata e nessun ingresso del pedale cablato è mappato, apre una finestra di ricerca di circa **10 secondi** dedicata al pedale.
3. **Associazione (Pairing):** Se il Pedale è acceso e nel raggio d'azione durante questi 10 secondi, la Lightgun lo rileva, si "aggancia" in via esclusiva e interrompe la ricerca *(i LED sul pedale confermeranno l'avvenuta connessione e rimarrà acceso in modo fisso il LED 1, 2, 3 o 4 a seconda del player assegnato alla lightgun)*.
4. **Operatività:** Da questo momento, le pressioni fisiche sul pedale vengono trasmesse istantaneamente alla pistola, che le elabora e le invia al PC insieme al grilletto e al tracciamento ottico. I due ingressi del pedale funzionano come i pulsanti **Pedale** e **Pedale alternativo** della pistola: in modo predefinito tasto mouse 4 e tasto mouse 5, rimappabili nella scheda **Mappatura Pulsanti** della WebApp.
5. **Riconnessione Veloce:** Se per qualche motivo spegni la pistola, ma lasci il Pedale e il Dongle (entrambi già accoppiati) accesi, non appena riaccenderai la lightgun la riconnessione al pedale sarà istantanea, saltando i 10 secondi di ricerca.

> [!IMPORTANT]
> **Riavvio del Pedale e nuovo Pairing**
> Ogni volta che spegni e riaccendi il Pedale (o ne scolleghi l'alimentazione), questo resetta la sua memoria e torna al Punto 1, mettendosi in attesa.
> *Di conseguenza, in caso di riavvio del Pedale, dovrai necessariamente **spegnere e riaccendere anche la tua Lightgun** per forzarla a riaprire la famosa "finestra di 10 secondi" e permetterle di trasmettere di nuovo il segnale iniziale di connessione.*
