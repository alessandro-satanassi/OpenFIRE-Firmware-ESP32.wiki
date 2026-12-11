# Scope Dongle Firmware (ESP32-C5)

Lo **Scope Dongle** è il trasmettitore USB senza fili che invia il video dal tuo PC allo **[Scope OpenFIRE](Scope_IT)** montato sulla lightgun. Inseriscilo in una porta USB del computer, avvia l'**[OpenFIRE Scope Daemon](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon#versione-italiana)** (da scaricare ed eseguire sul PC: **[https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon/releases/latest](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon/releases/latest)**), accendi la pistola con il mirino e i due si associano automaticamente tramite **Wi-Fi 6 a 5 GHz**.

Ogni Scope Dongle si abbina in modo esclusivo a un singolo Scope e sceglie da solo il canale 5 GHz più libero (`36, 40, 44, 48`), permettendoti di giocare fino a **4 giocatori contemporaneamente** senza interferenze — del tutto separato dalla radio a 2,4 GHz usata dalla lightgun.

## Hardware Supportato e Cablaggio

Lo Scope Dongle si basa sulla piccolissima scheda **Waveshare ESP32-C5-ZERO** (4 MB Flash, Wi-Fi 6 5 GHz). Si collega al PC con un normale cavo USB-C dati, che porta sia l'alimentazione sia il flusso video (nessun driver richiesto su Windows 10/11, Linux o macOS).

Funziona anche sulla **LILYGO T-Dongle-C5** (16 MB Flash, display ST7735 da 0,96" integrato, spina USB-A): nessun cablaggio e nessuna saldatura, basta installare il firmware e inserirla direttamente nel PC (vedi [LILYGO T-Dongle-C5](#lilygo-t-dongle-c5-display-integrato) più sotto).

* **Senza display (nessuna saldatura):** basta installare il firmware sulla Waveshare ESP32-C5-ZERO e collegarla al PC — funziona subito così com'è.
* **Con display opzionale:** puoi collegare un piccolo **display LCD IPS a colori da 0,96 pollici ST7735** per vedere a colpo d'occhio il canale 5 GHz e il giocatore abbinato (`FREE` oppure `P1`–`P4`).

**Antenna:** lascia libera una piccola area intorno all'antenna a 5 GHz della scheda (la piccola antenna ceramica rossa nella parte inferiore della Waveshare ESP32-C5-ZERO). Non far passare fili sopra o a ridosso e non coprirla con metallo: fili a contatto con l'antenna riducono molto la portata e la fluidità del video.

**Antenna esterna (facoltativa):** la Waveshare ESP32-C5-ZERO ha anche un connettore IPEX (U.FL) per un'antenna esterna a 5 GHz. Il firmware usa l'antenna integrata come impostazione predefinita. Per usare un'antenna esterna, collegala al connettore IPEX e collega il **GPIO 8** a **GND** con un filo o un ponticello; lascia il GPIO 8 scollegato per l'antenna integrata. La scelta viene letta a ogni accensione. La LILYGO T-Dongle-C5 usa sempre la propria antenna.

| Componente | Descrizione | Immagine |
| :--- | :--- | :---: |
| **Waveshare ESP32-C5-ZERO** | **Obbligatoria** (se non usi la LILYGO T-Dongle-C5). Scheda ESP32-C5 compatta (4 MB Flash, RISC-V 240 MHz, Wi-Fi 6 5 GHz). | <img src="assets/scope_dongle/docs/img/waveshare-esp32-c5-zero.png" width="110" alt="Waveshare ESP32-C5-ZERO"> |
| **Display LCD IPS 0,96" — ST7735 (Opzionale)** | Display TFT a colori 160×80 per visualizzare il canale 5 GHz e il giocatore abbinato (solo Waveshare). | <img src="assets/scope_dongle/docs/img/IPS_0_96_pollici_TFT_display_LCD_ST7735_80x160.png" width="150" alt="Display ST7735 0,96 pollici"> |
| **LILYGO T-Dongle-C5 (Alternativa)** | Dongle USB-A già pronto: ESP32-C5 con 16 MB Flash e display ST7735 da 0,96" integrato, in un case trasparente. | <img src="assets/scope_dongle/docs/img/LILYGO-T-Dongle-C5.png" width="150" alt="LILYGO T-Dongle-C5"> |

> [!NOTE]
> **Il display è facoltativo ma consigliato:** mostra il logo OpenFIRE all'avvio, il canale 5 GHz scelto (`CH 36`) e se il dongle è libero (`FREE`) o abbinato (`P1`–`P4`).

### Pinout e Schema di Collegamento

<p align="center">
  <img src="assets/scope_dongle/docs/board_scheme/SCOPE_DONGLE-esp32-c5-zero.svg" width="90%" alt="Pinout Waveshare ESP32-C5-ZERO Scope Dongle">
</p>

| Pin Display (ST7735 0,96") | Pin Waveshare ESP32-C5-ZERO | Note |
| :---: | :---: | :--- |
| **GND** | **GND** | Massa |
| **VCC** | **3V3** | Alimentazione 3,3V in uscita dalla C5-ZERO |
| **SCL** | **GPIO 0** | Clock SPI (`SCLK`) |
| **SDA** | **GPIO 1** | Dati SPI (`MOSI`) |
| **RES** | **GPIO 2** | Reset |
| **DC** | **GPIO 3** | Data / Command |
| **CS** | **GPIO 4** | Chip Select |
| **BLK** | **GPIO 5** | Retroilluminazione (Backlight) |

### LILYGO T-Dongle-C5 (display integrato)

<p align="center">
  <img src="assets/scope_dongle/docs/board_scheme/SCOPE_DONGLE-LILYGO-T-Dongle-C5.svg" width="90%" alt="LILYGO T-Dongle-C5 Scope Dongle">
</p>

* **Nessun cablaggio:** il display ST7735 da 0,96" è già collegato sulla scheda (SCLK GPIO 6, MOSI GPIO 2, CS GPIO 10, DC GPIO 3, RST GPIO 1, BLK GPIO 0). Inserisci il dongle direttamente in una porta USB-A del PC.
* **LED RGB:** il piccolo LED della scheda condivide le linee del display, quindi cambia colore mentre il dongle cerca il canale e mentre è `FREE`. È normale: il firmware lo spegne appena uno Scope si abbina (`P1`–`P4`).
* **Flashing:** la scheda ha solo il pulsante **BOOT** (niente RST): vedi *Risoluzione dei Problemi* più sotto.

> [!TIP]
> **Scegliere la porta USB migliore sul PC (importante per la qualità video):** l'ESP32-C5 usa un'interfaccia USB Serial/JTAG integrata la cui velocità effettiva può variare molto a seconda del controller USB del computer. Se l'OpenFIRE Scope Daemon segnala una banda USB bassa (intorno a 140–180 KB/s), prova a collegare lo Scope Dongle a **un'altra porta USB 3.0 posteriore** (le porte gestite direttamente dal controller della CPU anziché quelle del chipset/pannello frontale, oppure un buon hub USB): spesso la banda raddoppia o triplica (350–400+ KB/s) migliorando subito nitidezza e fluidità.

---

## Installazione e Flashing del Firmware

Lo Scope Dongle si programma tramite la sua porta USB (**USB-C** sulla Waveshare ESP32-C5-ZERO, **USB-A** sulla LILYGO T-Dongle-C5).

#### WEB FLASHER (Consigliato per qualsiasi utente)
Il modo consigliato per installare o aggiornare il firmware. Niente da installare: funziona nel browser.
* **Requisiti:** un computer con Google Chrome, Microsoft Edge o Opera.

**[AVVIA OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=it)**

Nel Web Flasher scegli **Scope Dongle** e la tua scheda (**Waveshare ESP32-C5-ZERO** oppure **LILYGO T-Dongle-C5**). Usa firmware della stessa release della pistola e dello scope.

---

#### *PER UTENTI ESPERTI:*
Se il tuo browser non supporta il Web Flasher, o preferisci la riga di comando, puoi installare manualmente il firmware.

### Procedura Semplificata con Script
Il metodo più veloce, senza nient'altro da installare sul computer.

1. Vai alla pagina delle **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)**.
2. Scarica lo ZIP "Procedura Semplificata" per lo Scope Dongle e il tuo sistema operativo (es. `OpenFIRE-SCOPE_DONGLE-WAVESHARE_ESP32_C5_ZERO_N4-windows-64bit.zip` oppure `OpenFIRE-SCOPE_DONGLE-LILYGO_T_DONGLE_C5-windows-64bit.zip`).
3. Estrai tutto lo ZIP in una cartella del computer.
4. Inserisci lo Scope Dongle nel computer.
5. Esegui lo script `flash_firmware` (`.bat` su Windows, `.sh` su Linux e macOS) e segui le istruzioni a schermo.

### Risoluzione dei Problemi
* **OpenFIRE Scope Daemon attivo (porta occupata):** prima di programmare o aggiornare qualsiasi scheda ESP32 via USB, scegli **"Sospendi (rilascia le porte)"** nel menu dell'icona dello Scope Daemon, così chiude tutte le porte seriali. Al termine clicca **"Riprendi"**.
* **L'installazione non parte (`Connecting...`):** tieni premuto il piccolo pulsante **BOOT** sulla Waveshare ESP32-C5-ZERO, premi e rilascia **RST** (oppure inserisci il cavo USB tenendo premuto **BOOT**) e rilascia **BOOT** appena parte la scrittura. Sulla **LILYGO T-Dongle-C5** scollegala, tieni premuto **BOOT** mentre la reinserisci nella porta USB e rilascia **BOOT** appena parte la scrittura.
* **Falso positivo dell'antivirus (Windows):** lo script usa l'`esptool.exe` originale di Espressif, che alcuni antivirus possono segnalare. Scarica il pacchetto dalla pagina Releases ufficiale e verificane la provenienza prima di consentirne l'esecuzione; non disattivare l'antivirus globalmente.
* **Installazione manuale:** nella pagina Releases è disponibile anche il singolo file `.bin`, per esptool o programmi grafici (indirizzo `0x0`).

---

## Sequenza di Avvio e Sincronizzazione (Pairing)

Lo Scope Dongle non richiede pulsanti né configurazioni: fa tutto da solo. Quando lo inserisci nel computer:

1. **Scelta del canale (~6 s):** il dongle ascolta brevemente i canali a 5 GHz (`36, 40, 44, 48`) e sceglie quello con meno interferenze (evitando i canali già occupati da altri Scope Dongle OpenFIRE). *Con il display vedi `Searching / best channel / Scanning WiFi` con un'animazione a onde durante la scansione.*
2. **Attesa (`FREE`):** avvia il collegamento wireless e resta in attesa di uno Scope *(con display vedi `CH xx` e `FREE`)*. Mentre è libero, l'**OpenFIRE Scope Daemon** lo rileva automaticamente e misura la banda della porta USB.
3. **Associazione (`P1`–`P4`):** quando accendi una lightgun dotata di Scope, questa trova il primo Scope Dongle libero e si abbina in modo esclusivo. Sul display compare `P1` (o `P2`–`P4`) e il dongle nasconde la propria rete così gli altri mirini non si collegano a lui.
4. **Video dal vivo:** l'**OpenFIRE Scope Daemon** avvia automaticamente lo streaming video verso il giocatore abbinato — direttamente dal gioco (via UDP/TCP locale) oppure, su Windows, catturando lo schermo attorno al punto di mira della lightgun. Su Windows, per vedere un gioco che non manda il suo video al demone, spunta **Cattura dello schermo attiva** nel menu dell'icona del demone, oppure fai partire la cattura da sola in **Impostazioni > Cattura dello schermo**; fino ad allora il mirino mostra `NO SIGNAL`. Su Linux e macOS il mirino mostra solo i giochi che mandano il loro video al demone.
5. **Riconnessione rapida:** se lo Scope entra in standby/light sleep insieme alla lightgun, viene spento o esce dalla portata radio lasciando lo Scope Dongle inserito, questo mantiene l'abbinamento riservato e riprende subito il video appena lo Scope torna online.

> [!TIP]
> **Ordine di accensione consigliato:** 1) inserisci lo/gli Scope Dongle nel PC e avvia l'**OpenFIRE Scope Daemon**; 2) accendi la/le lightgun con Scope. In multiplayer (fino a 4 giocatori), inserisci uno Scope Dongle per ogni Scope.

> [!IMPORTANT]
> **Riavvio del dongle e nuova associazione**
>
> Ogni volta che lo Scope Dongle viene scollegato e ricollegato, azzera l'abbinamento, sceglie di nuovo il canale 5 GHz migliore e torna `FREE`. Se il suo Scope è ancora acceso, ritroverà automaticamente il dongle riavviato e si riabbinerà, a meno che un altro Scope libero non si abbini prima; per associare uno Scope a uno Scope Dongle *diverso*, riavvia entrambi i dispositivi.
