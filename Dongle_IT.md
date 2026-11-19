# Dongle Firmware (ESP32-S3)

Il dongle è ciò che permette di giocare senza fili. Inseriscilo in una porta USB del computer, accendi la pistola, e i due si trovano da soli tramite la radio ESP-NOW dell'ESP32. I dati viaggiano in entrambe le direzioni, force feedback e configurazione compresi, quindi il computer vede esattamente la stessa pistola che vedrebbe con il cavo USB: stessi dispositivi, stesso aggiornamento a 209 Hz, nessun driver.

## Hardware Supportato e Cablaggio

Ci sono due modi per avere un dongle: una chiavetta USB già pronta (la scelta più rapida e consigliata) oppure una scheda di sviluppo standard cablata da te.

### 1. Soluzioni "Plug & Play" (Senza saldature)

Queste chiavette hanno il connettore USB direttamente sulla scheda: installi il firmware e le inserisci. Niente saldature, niente cablaggi.

* **LILYGO T-Dongle-S3:** un'ottima scelta. Compatta, con involucro in plastica e un piccolo display a colori che mostra lo stato della connessione e il logo del progetto.
* **ESP32-S3 Pocket Dongle S3:** un'altra ottima soluzione già pronta, anch'essa con display, da inserire nel computer o in un hub USB.

<table width="100%">
  <tr>
    <th width="33%" align="center">LILYGO T-Dongle-S3</th>
    <th width="33%" align="center">ESP32-S3 Pocket Dongle S3</th>
    <th width="33%" align="center">Esempio di Installazione</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/dongle/docs/board_scheme/LILYGO-T-Dongle-S3-ESP32-S3.svg" width="100%" alt="LILYGO T-Dongle-S3"></td>
    <td align="center"><img src="assets/dongle/docs/board_scheme/esp32-s3-pocket-dongle-s3.svg" width="100%" alt="Pocket Dongle S3"></td>
    <td align="center"><img src="assets/dongle/docs/img/dongle_on_PC.jpg" width="100%" alt="Esempio dongle su PC"></td>
  </tr>
</table>

### 2. Soluzione "Fai-Da-Te" (Cablaggio su schede di sviluppo standard)
Per usare una scheda standard, o per inserire il ricevitore in un involucro tuo, puoi usare la **Waveshare ESP32-S3-PICO**, la piccolissima **Waveshare ESP32-S3-ZERO** o la classica **ESP32-S3-DevKitC-1**.

Queste schede si collegano al computer con un cavo USB, lo stesso usato per programmarle, che porta sia l'alimentazione sia i dati (porta USB OTG).

**Antenna:** lascia libera una piccola area intorno all'antenna della scheda (l'antenna stampata all'estremità del modulo ESP32-S3). Non far passare fili sopra o a ridosso e non coprirla con metallo: fili che toccano l'antenna riducono molto la portata e l'affidabilità del collegamento wireless.

| Componente Opzionale | Immagine |
| :--- | :---: |
| Per mostrare le informazioni puoi aggiungere un **display LCD IPS a colori 160x80 - 0,96 pollici - ST7735**. | <img src="assets/dongle/docs/img/IPS_0_96_pollici_TFT_display_LCD_ST7735_80x160.png" width="160" alt="Display ST7735 0,96 pollici"> |

> [!NOTE]
> **Il display è facoltativo ma vivamente consigliato: mostra a colpo d'occhio il giocatore assegnato, il nome della pistola collegata e lo stato della connessione.**

Pinout delle schede supportate per l'uso come dongle:

| Waveshare ESP32-S3-PICO | Waveshare ESP32-S3-ZERO | ESP32-S3-DevKitC-1 |
| :---: | :---: | :---: |
| <img src="assets/dongle/docs/board_scheme/DONGLE-esp32-s3-pico.svg" width="100%" alt="Pinout Dongle PICO"> | <img src="assets/dongle/docs/board_scheme/DONGLE-esp32-s3-zero.svg" width="100%" alt="Pinout Dongle ZERO"> | <img src="assets/dongle/docs/board_scheme/DONGLE-ESP32S3-Devkit-C.svg" width="100%" alt="Pinout Dongle DevKitC"> |

<a id="pin-display-zero"></a>

> [!IMPORTANT]
> **Waveshare ESP32-S3-ZERO con display, dalla 7.1.2:** i pin del display sono cambiati. SCL va su GPIO 1, SDA su GPIO 2, RES su GPIO 3, DC su GPIO 4, CS su GPIO 5 e BLK su GPIO 6; VCC e GND non cambiano. Se il tuo dongle era cablato per la 7.1.1 o precedenti (SDA GPIO 4, SCL GPIO 5, CS GPIO 6, DC GPIO 7, RES GPIO 8, BLK GPIO 9), prima di aggiornare sposta i fili come nello schema qui sopra, altrimenti il display resta spento. Senza display non cambia nulla.

<br>

<p align="center">
  <b>Esempio di cablaggio su breadboard (Waveshare ESP32-S3-PICO):</b><br><br>
  <img src="assets/dongle/docs/img/dongle_PICO_bb.png" width="80%" alt="Schema di cablaggio su breadboard per Dongle PICO">
</p>

---

## Installazione e Flashing del Firmware

Nel Web Flasher scegli **Dongle**, la tua scheda esatta e la sua variante flash/PSRAM. Usa firmware della stessa release della pistola (7.1.2). Il dongle si programma tramite la sua porta USB; le scorciatoie all'avvio della pistola (Grilletto + A e B) non valgono per il dongle, quindi se non entra da solo in modalità aggiornamento usa i suoi pulsanti BOOT/RESET.

#### WEB FLASHER (Consigliato per qualsiasi utente)
Il modo consigliato per installare o aggiornare il firmware. Niente da installare: funziona nel browser.
* **Requisiti:** un computer con Google Chrome, Microsoft Edge o Opera.

**[AVVIA OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=it)**

---

#### *PER UTENTI ESPERTI:*
Se il tuo browser non supporta il Web Flasher, o preferisci la riga di comando, puoi installare manualmente i file del firmware, esattamente come per la pistola.

### Procedura Semplificata con Script
Il metodo più veloce, senza nient'altro da installare sul computer.

1. Vai alla pagina delle **[Releases](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/releases)**.
2. Scarica lo ZIP "Procedura Semplificata" per il tuo ricevitore e il tuo sistema operativo (es. `OpenFIRE-DONGLE-LILYGO_T_DONGLE_S3-windows-64bit.zip`).
   > *Assicurati di scegliere il file per il modello esatto della tua scheda.*
3. Estrai tutto lo ZIP in una cartella del computer.
4. Inserisci il dongle nel computer.
5. Esegui lo script `flash_firmware` (`.bat` su Windows, `.sh` su Linux e macOS) e segui le istruzioni a schermo.

### Risoluzione dei Problemi
* **L'installazione non parte (`Connecting...`):** alcune schede e chiavette non entrano da sole in modalità aggiornamento. Se lo script continua a ripetere `Connecting...`, tieni premuto il piccolo pulsante **BOOT** (o `B`) del dispositivo finché l'installazione non parte.
* **Falso positivo dell'antivirus (Windows):** lo script usa l'`esptool.exe` originale di Espressif, che alcuni antivirus possono bloccare o segnalare. Scarica il pacchetto dalla pagina Releases ufficiale e verificane la provenienza prima di consentirne l'esecuzione; non disattivare l'antivirus globalmente.
* **Installazione manuale:** nella pagina Releases c'è anche il singolo file `.bin` di ogni scheda, per esptool o programmi grafici come NodeMCU PyFlasher (indirizzo `0x0`).

---

## Sequenza di Avvio e Sincronizzazione (Pairing)

**Configurare la pistola tramite il dongle:** con la pistola associata, apri la [WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=it) con Chrome o Edge su computer e scegli la porta seriale del dongle: configuri la pistola senza fili, come se fosse collegata via cavo. Il firmware invece si installa sempre dalla porta USB di ciascun dispositivo. Chiudi prima gli altri programmi che usano la stessa porta.

Il dongle non richiede pulsanti né impostazioni: fa tutto da solo. Quando lo inserisci nel computer:

1. **Scelta del canale:** il dongle controlla i canali radio intorno a sé e sceglie quello con meno interferenze (circa 17 secondi; con un display puoi seguire le fasi a schermo).
2. **Attesa:** poi resta in attesa di una pistola *(con un display vedi un'icona di ricerca o di attesa)*.
3. **Associazione:** quando accendi la pistola senza il cavo USB, questa si annuncia; il primo dongle libero risponde e i due si associano in modo esclusivo.
4. **Gioco:** da questo momento il dongle trasforma i dati della pistola in normali comandi di mouse, tastiera e gamepad, e inoltra anche i dati della porta seriale. Il computer gestisce la pistola esattamente come un controller cablato.
5. **Riconnessione rapida:** se spegni la pistola lasciando il dongle inserito, alla riaccensione si ricollega quasi all'istante.

> [!TIP]
> **Ordine di accensione consigliato:** 1) inserisci il dongle e attendi circa 20 secondi, finché è in attesa di una pistola; 2) accendi il pedale wireless, se lo usi; 3) accendi la pistola, senza il cavo USB collegato al computer. Con più pistole (fino a quattro) usa un dongle per ogni pistola: vedi [più pistole](Lightgun_Book_IT#modifica-dell-id-usb-per-pistole-multiple-italiano).

> [!IMPORTANT]
> **Riavvio del dongle e nuova associazione**
>
> Ogni volta che il dongle viene scollegato e ricollegato, riparte dal passo 1, pronto ad associarsi a qualsiasi pistola (anche la stessa, con una nuova associazione).
> *Dopo aver riavviato il dongle, **spegni la pistola e il pedale wireless, se utilizzato**. Attendi che il dongle sia pronto ad associarsi, poi **accendi prima il pedale e successivamente la pistola**. Il dongle potrebbe aver scelto un canale radio diverso, quindi anche il pedale deve iniziare una nuova associazione.*
