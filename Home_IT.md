# OpenFIRE Firmware per ESP32

<p align="center">
  <b>GUARDA I VIDEO SHOWCASE & GAMEPLAY:</b><br><br>
  <a href="https://youtu.be/dccmurhZ-y4"><img src="https://img.youtube.com/vi/dccmurhZ-y4/maxresdefault.jpg" alt="OpenFIRE ESP32 Video Showcase 1" width="260"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://youtu.be/D_I9fdZGsl4"><img src="https://img.youtube.com/vi/D_I9fdZGsl4/maxresdefault.jpg" alt="OpenFIRE ESP32 Video Showcase 2" width="260"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://youtu.be/Lfmg6ow8PW4"><img src="https://img.youtube.com/vi/Lfmg6ow8PW4/maxresdefault.jpg" alt="OpenFIRE ESP32 Video Showcase 3" width="260"></a>
  <br><br>
  <a href="https://youtu.be/knk8naJV2zQ"><img src="https://img.youtube.com/vi/knk8naJV2zQ/maxresdefault.jpg" alt="OpenFIRE ESP32 Video Showcase 4" width="260"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://youtu.be/WzNxs4hhthE"><img src="https://img.youtube.com/vi/WzNxs4hhthE/maxresdefault.jpg" alt="OpenFIRE ESP32 Video Showcase 5" width="260"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://youtu.be/iUZgzfO9I_s"><img src="https://img.youtube.com/vi/iUZgzfO9I_s/maxresdefault.jpg" alt="OpenFIRE ESP32 Video Showcase 6" width="260"></a>
</p>

## In breve

OpenFIRE ESP32 trasforma una scheda ESP32-S3 in una lightgun completa per TV e monitor moderni, da usare via cavo o senza fili.

- **Mira precisa:** quattro emettitori IR intorno allo schermo e una telecamera nella pistola, con un tracciamento affinato per il layout Square, anche vicino allo schermo e ai suoi bordi.
- **Gioco senza fili:** un piccolo dongle USB riceve i dati dalla pistola. Il computer vede normali dispositivi mouse, tastiera e gamepad, aggiornati 209 volte al secondo esattamente come con il cavo USB, senza driver da installare. Fino a quattro pistole possono giocare insieme, ognuna con il proprio dongle.
- **Niente da installare:** il firmware si installa dal browser con il [Web Flasher](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=it) e la pistola si configura e si prova con la [WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=it), online oppure, senza Internet e anche da telefono, con la WebApp contenuta nella pistola.
- **Calibrazione guidata:** la WebApp mostra a ogni bersaglio se la telecamera vede bene i quattro emettitori e rifiuta il tiro quando ne manca uno, così ogni calibrazione parte da una buona visuale. Quando non puoi allontanarti abbastanza, la calibrazione tollerante accetta meno emettitori ai bordi e agli angoli.
- **Un firmware, tre telecamere:** Wii Cam / DFRobot SEN0158, PixArt PAJ7025R2 e PixArt PAJ7025R3 grandangolare.
- **Feedback completo:** solenoide, motore rumble, LED NeoPixel e display OLED per menu, vite e munizioni, con force feedback guidato dal gioco tramite MAMEHOOKER e programmi simili.
- **Pedale wireless facoltativo** per i cover shooter come la serie *Time Crisis*.
- **Compatibile con il firmware OpenFIRE originale** nell'uso di tutti i giorni: stesse funzioni, stesse uscite verso i giochi e stessi comandi seriali. Funziona con emulatori come MAME e RetroArch, con TeknoParrot e con MiSTer FPGA, ed è libero e gratuito come il progetto originale.

Per costruire e configurare la tua prima pistola segui i [Primi passi](#primi-passi).

## Premessa - cos'è OpenFIRE-firmware *(The Open Four Infra-Red Emitter Light Gun System)*

<details>
<summary>Il progetto OpenFIRE originale</summary>

*... dalla homepage del progetto [OpenFIRE](https://openfirelightgun.org/):*
>OpenFIRE Lightgun è un firmware open source ricco di funzionalità che consente agli appassionati di costruire la propria lightgun compatibile con i moderni schermi piatti. OpenFIRE utilizza piccoli LED a infrarossi montati sul perimetro del display, disposti secondo uno schema rettangolare con due in alto e due in basso (configurazione a doppia barra sensore) oppure a diamante (uno al centro di ogni lato). Una telecamera a infrarossi montata all'interno della lightgun viene utilizzata per tracciare la posizione dei LED e consentire il puntamento.
>Il firmware OpenFIRE è il software che viene programmato sulla scheda del microcontrollore all'interno della lightgun. Quando viene premuto il grilletto o un pulsante, il firmware invia il comando appropriato all'emulatore tramite USB o Bluetooth. Il firmware gestisce inoltre i sistemi di feedback, come solenoidi, motori rumble o LED RGB, per arricchire l'esperienza di gioco.
>L'[App/GUI OpenFIRE](https://github.com/TeamOpenFIRE/OpenFIRE-App) è il software applicativo, compatibile con sistemi Windows o Linux, utilizzato per configurare e testare la tua lightgun OpenFIRE.

</details>

## Cos'è il porting di OpenFIRE-firmware per ESP32

Questo repository è il porting del [firmware OpenFIRE](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware) del TeamOpenFIRE sul microcontrollore **ESP32-S3**. Mantiene le funzionalità del progetto originale, con tre differenze principali:

- **Gioco senza fili tramite un dongle:** invece del Bluetooth, la pistola comunica con un piccolo dongle inserito nel computer tramite **ESP-NOW**, il protocollo radio dell'ESP32. La pistola mantiene la stessa reattività e lo stesso comportamento di quando è collegata via cavo.
- **Tracciamento affinato per i layout Square e Diamond:** meno tremolio, migliore gestione della pistola inclinata e più tolleranza quando un emettitore sparisce per un attimo dalla vista, per un puntatore più stabile, preciso fino ai bordi dello schermo e su una gamma di distanze più ampia.
- **Configurazione nel browser:** la pistola si configura con la **[WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=it)** invece che con l'App originale.

<a id="primi-passi"></a>

## Primi passi

Non conosci ancora OpenFIRE? Ecco cosa ti serve e i passi da seguire; ogni passo rimanda alle istruzioni dettagliate.

**Cosa ti serve:** una lightgun basata su una scheda ESP32-S3, con una telecamera IR, quattro emettitori IR e i pulsanti. Per giocare senza fili servono anche un [dongle](Dongle_IT) collegato al computer e una batteria nella pistola; il [pedale wireless](Pedal_IT) è facoltativo.

**Quanto è impegnativo?** Puoi seguire il progetto completo [PICON-AS](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/), con scocca da stampare in 3D, schemi di cablaggio e batteria ricaricabile, oppure costruire la tua pistola su una scheda di sviluppo ESP32-S3: bastano conoscenze di base di saldatura e cablaggio. Per il dongle, una chiavetta USB già pronta come la LILYGO T-Dongle-S3 richiede solo l'installazione del firmware, senza saldature ([guida dongle](Dongle_IT)).

**Due strumenti web, due compiti:** il Web Flasher installa o aggiorna il firmware di ogni dispositivo, mentre la WebApp configura e prova la lightgun. Usa prima il Web Flasher, poi la WebApp; entrambi sono raccolti anche nel [portale del progetto](https://alessandro-satanassi.github.io/OpenFIRE-ESP32/?lang=it).

1. **Costruisci la lightgun:** una scheda ESP32-S3, una telecamera IR, un grilletto e, possibilmente, i pulsanti A e B ([requisiti hardware](Lightgun_IT)). Componenti e link per l'acquisto sono sul [sito PICON-AS](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/). Annota l'esatta [variante della scheda](Lightgun_IT#variante-scheda), ad esempio N16R8.
2. **Installa il firmware** con il [Web Flasher](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=it) in Chrome, Edge o Opera: scegli il dispositivo, la scheda e la sua variante. Per una scheda nuova, o passando dalla 6.2.1, scegli **Installazione Pulita**.
3. **Apri la [WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=it)** e collega la lightgun con un cavo USB dati ([come collegarsi](Lightgun_Book_IT#configurazione-con-la-webapp)).
4. **Imposta pin e telecamera:** assegna i pulsanti e i pin della telecamera in **Layout Scheda**, scegli la telecamera in **Impostazioni Gun → Modello TELECAMERA** (dopo un'installazione pulita è DFRobot/Wii) e, se presente, abilita il display OLED; poi salva ([dettagli](Lightgun_Book_IT#telecamera-display-e-impostazioni-di-avvio)).
5. **Monta i quattro emettitori IR** intorno allo schermo ([configurazione emettitori IR](Lightgun_Book_IT#configurazione-emettitori-ir-italiano)).
6. **Calibra** ogni profilo che usi, poi salva ([come calibrare](Lightgun_Book_IT#come-calibrare-italiano)).
7. **Prova** i pulsanti in **Gun Tests**, la telecamera con **Apri Tester telecamera IR...** e la mira con **Apri Prova puntamento...** ([modalità di test](Lightgun_Book_IT#modalità-di-test-italiano)).
8. **Gioca** con il cavo USB, oppure senza fili: inserisci il [dongle](Dongle_IT) e attendi circa 20 secondi, accendi il [pedale wireless](Pedal_IT) se lo usi, poi accendi la pistola. [La prima partita](Lightgun_Book_IT#la-prima-partita) spiega come uscire dalla configurazione e impostare i comandi del gioco. Per giocare in due, tre o quattro, vedi [più pistole](Lightgun_Book_IT#modifica-dell-id-usb-per-pistole-multiple-italiano).

Dopo la calibrazione, prova [OpenFIRE ShootingGallery](https://alessandro-satanassi.itch.io/openfire-shootinggallery), un mini-gioco pensato per la lightgun, giocabile online oppure scaricabile per Windows, Linux e macOS.

Se qualcosa non funziona, consulta [Problemi comuni](Lightgun_Book_IT#problemi-comuni-italiano). Il [manuale operativo](Lightgun_Book_IT) spiega pulsanti, modalità pausa e profili.

## Novità della versione 7.1.2

* **Prova puntamento:** in **Gun Tests**, **Apri Prova puntamento...** apre una griglia a schermo intero con nove bersagli per controllare insieme la mira, i pulsanti e il rinculo, nella WebApp e nell'App desktop ([modalità di test](Lightgun_Book_IT#modalità-di-test-italiano)).
* **Misura polling rate:** misura quanto spesso la pistola invia davvero la mira al computer, con il cavo USB o tramite il dongle: **Misura polling rate** nella barra dei menù della WebApp, oppure il pulsante accanto alla Porta COM nell'App desktop. Il valore atteso è circa 209 Hz.
* **Potenza di trasmissione wireless:** scegli la potenza con cui la pistola trasmette al dongle e al pedale, da 2 a 20 dBm, in **Impostazioni Gun → Input / Output** (visibile con **Visualizza > Mostra Impostazioni Non Sicure**). Il predefinito, 16,5 dBm, è la potenza usata finora ([manuale operativo](Lightgun_Book_IT#telecamera-display-e-impostazioni-di-avvio)).
* **Collegamento wireless più affidabile:** i dati dall'App desktop o da MAMEHooker non restano più in attesa quando la coda radio è piena, e i pacchetti danneggiati vengono scartati.
* **Scelta del canale del dongle migliorata:** all'avvio il dongle sceglie in modo più affidabile il canale radio con meno interferenze, e ora può usare anche i canali 12 e 13. Dopo averlo inserito attendi circa 20 secondi prima di accendere il pedale e la pistola.

**Aggiornamento dalla 7.1.1:** un aggiornamento normale mantiene impostazioni e calibrazioni, e non serve calibrare di nuovo. Aggiorna insieme lightgun, dongle e pedale: cambiano tutti e tre i firmware. Su un dongle Waveshare ESP32-S3 Zero con display, prima sposta i fili del display sui [nuovi pin](Dongle_IT#pin-display-zero).

### Introdotte con la 7.1.1

* **Calibrazione tollerante:** per chi non può allontanarsi abbastanza per calibrare, la WebApp offre l'opzione **Calibrazione tollerante** nella scheda *Profili di calibrazione*. Ai bordi bastano due emettitori in vista e agli angoli anche meno, mentre un tiro viene comunque rifiutato quando la pistola è troppo ruotata o la mira è ancora lontana dal bersaglio. Il risultato è di solito molto vicino alla calibrazione standard, che resta quella predefinita e la più precisa ([come funziona](Lightgun_Book_IT#calibrazione-tollerante-italiano)).
* **Mira più precisa con la telecamera PAJ7025R3:** quando se ne vedono solo due o tre, gli emettitori nascosti vengono ricostruiti tenendo conto della lente grandangolare, e il puntatore resta sul bersaglio vicino ai bordi dello schermo.

**Aggiornamento dalla 7.1.0:** un aggiornamento normale mantiene impostazioni e calibrazioni, e non serve calibrare di nuovo.

### Introdotte con la 7.1.0

* **Calibrazione più precisa con i quattro angoli:** la WebApp, l'App desktop e la pistola calibrano ora con dieci bersagli, aggiungendo i quattro angoli dello schermo. Gli angoli correggono piccole differenze nel posizionamento degli emettitori e ogni tiro serve ad affinare il risultato, per una mira che resta sul bersaglio su tutto lo schermo.
* **Risparmio energetico wireless della lightgun:** a batteria, giocando tramite il dongle, la pistola entra in standby dopo 15 minuti senza utilizzo (oppure 5, 30, 60 minuti, o mai, come impostato nella WebApp). Premi il grilletto per riprendere, sempre associata allo stesso dongle.
* **Risparmio energetico wireless del pedale:** il pedale spegne la radio dopo 15 minuti senza pressioni e si risveglia con una pressione.
* **Correzione parallasse:** per le pistole con la telecamera montata sotto il mirino, mantiene la mira sul bersaglio quando giochi più vicino o più lontano dallo schermo rispetto a dove hai calibrato.
* **Affinamento della lente della telecamera:** muovendo la pistola sullo schermo, la WebApp calcola i valori della lente della tua telecamera e li mostra accanto a quelli attuali, così scegli tu se applicarli; utile soprattutto con la grandangolare PAJ7025R3 (**Impostazioni Gun → Modello TELECAMERA → Affina lente...**). Va fatto prima di calibrare, poi calibra di nuovo ogni profilo.
* **Tracciamento più stabile:** gli emettitori nascosti vengono ricostruiti con più precisione quando se ne vedono solo due o tre, e anche il layout Diamond usa ora il tracciamento affinato.
* **Aiuti alla calibrazione:** un tiro viene rifiutato quando la pistola è troppo ruotata attorno alla canna, e il manuale riporta la distanza minima di calibrazione per ogni telecamera e dimensione dello schermo.
* **Assistente di allineamento degli emettitori IR in base alla distanza:** imposti la distanza di gioco e l'assistente posiziona i LED Square per la massima precisione a quella distanza, con verde, arancione o rosso che indicano quanta libertà di movimento hai. **Forza posizione legacy** mantiene il rapporto fisso di 0,711.
* **Interruttori in Gun Tests:** la WebApp mostra se gli interruttori Rumble, Solenoide e Autofire sono accesi, tenendo conto dell'impostazione **NC**.

**Aggiornamento dalla 7.0.0:** un aggiornamento normale mantiene impostazioni e calibrazioni; calibra di nuovo ogni profilo per sfruttare gli angoli. Usa firmware della stessa release per lightgun, dongle e pedale. Su una lightgun da 4 MB (Waveshare ESP32-S3 Zero N4R2) fai invece un'installazione pulita: questa versione cambia le partizioni della flash, quindi impostazioni e calibrazioni tornano ai valori predefiniti.

### Introdotte con la 7.0.0

La versione 7.0.0 introduce la **[WebApp OpenFIRE ESP32](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=it)** come strumento principale di configurazione: mappa pin e pulsanti, scegli la telecamera, calibra i profili e prova la lightgun senza installare nulla.

<p align="center">
  <img src="assets/lightgun/docs/img/webapp_board_layout.png" alt="WebApp OpenFIRE ESP32, scheda Layout Scheda" width="80%">
</p>

* **Tre modelli di telecamera in un solo firmware:** DFRobot SEN0158 / Wii Cam, PixArt PAJ7025R2 e PAJ7025R3 grandangolare. Scegli la tua nella WebApp: non serve un firmware diverso per ogni telecamera. Il firmware corregge anche la distorsione dell'ottica grandangolare della R3.
* **Configurazione online oppure offline:** usa la WebApp online tramite il cavo USB o il dongle associato, oppure tieni premuto **B all'accensione per circa 2 secondi** per avviare la WebApp contenuta nella lightgun, raggiungibile via Wi-Fi o rete USB, anche da telefono.
* **Aggiornamento firmware senza aprire la pistola:** su una lightgun che esegue già la 7.0.0 o successiva, tieni premuti **Grilletto + A all'accensione per circa 2 secondi**, poi collega al computer la sua porta USB OTG e usa il Web Flasher.
* **Un solo file firmware per scheda:** aggiornamento normale e installazione pulita usano lo stesso file; l'installazione pulita cancella tutte le impostazioni e le calibrazioni.
* **Layout Square con LED agli angoli dello schermo:** oltre al rettangolo verticale consigliato, ora è supportato anche un rettangolo più largo con i LED agli angoli dello schermo. Calibra di nuovo dopo aver cambiato la disposizione degli emettitori.
* **Test della telecamera IR più chiaro:** ogni cerchio degli emettitori mostra grandezza e luminosità della macchia di luce vista dalla telecamera. Gli emettitori non rilevati sono segnati con una X rossa e una legenda spiega ogni simbolo. Verificare la posizione dei LED e la sensibilità della telecamera diventa molto più semplice.
* **Calibrazione che controlla gli emettitori:** nella WebApp e nell'App desktop il mirino è verde quando la telecamera vede bene tutti e quattro gli emettitori, arancione quando uno è debole e rosso quando ne manca uno; un riquadro mostra ogni emettitore e i tiri sui bersagli vengono rifiutati finché non sono visibili tutti e quattro gli emettitori. I pallini indicano l'avanzamento tra i bersagli e un breve lampo bianco sul mirino conferma ogni tiro accettato.
* **Calibrazione dalla pistola più semplice:** il cursore descrive un piccolo cerchio su ogni bersaglio, e un display OLED mostra dove si trova il bersaglio e a che punto sei.
* **Modalità di uscita dal menu di pausa:** passa da mouse assoluto a gamepad (mira sullo stick destro o sinistro) mentre giochi, senza comandi seriali: **Output Mode** nel Menu di Pausa Semplificato, oppure Select + Su / Select + Giù nella pausa Hotkey. Il cambio dura fino allo spegnimento; la modalità all'avvio si imposta nella WebApp.
* **Ingressi normalmente chiusi (NC):** pulsanti, pedali e interruttori con contatto normalmente chiuso, come il caricatore della Blamcon Vyper, funzionano spuntando **NC** accanto al loro pin in **Layout Scheda** (solo con i pin personalizzati e con **Visualizza > Mostra Impostazioni Non Sicure** attivo).

Per il passaggio dalla 6.2.1 è consigliata un'**installazione pulita**. Annota prima le impostazioni attuali, poi configura telecamera e pin e calibra di nuovo. Usa firmware della stessa release per lightgun, dongle e pedale. Le App di configurazione dei firmware precedenti non funzionano con il nuovo protocollo di configurazione. I file di layout dei pin esportati con la 6.2.1 non si possono importare: reimposta i pin ed esporta un nuovo file.

[Apri il portale dell'ecosistema](https://alessandro-satanassi.github.io/OpenFIRE-ESP32/?lang=it) per configurazione, installazione firmware e download. La [guida lightgun](Lightgun_IT) spiega collegamenti e modalità di avvio. La [cronologia modifiche](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/CHANGELOG.md#versione-italiana) elenca ogni cambiamento.

## Caratteristiche e Funzionalità Principali
Il firmware trasforma il microcontrollore in un controller per lightgun completo, con le funzionalità del progetto originale:

* **Tracciamento IR avanzato:** quattro punti a infrarossi con correzione prospettica in tempo reale, così la mira resta precisa anche quando non sei esattamente di fronte allo schermo. Sono supportati i layout a doppia barra (Square, consigliato) e a rombo (Diamond).
* **Supporto completo delle periferiche:** rinculo e vibrazione (solenoide e motore rumble), controllo della temperatura del solenoide con un sensore TMP36, e illuminazione con LED NeoPixel WS2812B o RGB.
* **Ingressi flessibili e mappatura:** tastiera, mouse a posizionamento assoluto a 5 pulsanti e gamepad dual-stick con D-pad, tutti contemporaneamente, con ogni pulsante liberamente rimappabile.
* **WebApp e memoria interna:** configura e prova la lightgun con la **[WebApp OpenFIRE ESP32](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=it)** online o integrata. Profili di calibrazione e impostazioni sono salvati nella pistola; salva prima di scollegarla o spegnerla.
* **Display OLED:** un display I2C SSD1306 per il menu di pausa, la guida alla calibrazione, lo stato della connessione e i contatori di vite e munizioni.
* **Ampia compatibilità:** funziona con i programmi di force feedback per PC (come MAMEHOOKER, The Hook Of The Reaper e QMamehook) e con MiSTer FPGA.

## Filosofia del Progetto e Porting

<details>
<summary>Origini e sviluppo del porting ESP32</summary>

Questo porting rende disponibile una lightgun open source completa su una scheda capace di funzionare anche senza cavi. È sviluppato con PlatformIO e, a parte il collegamento senza fili, resta molto vicino al codice originale del TeamOpenFIRE:

* **Wireless trasparente:** pistola e dongle comunicano direttamente via ESP-NOW e il computer vede un normale dispositivo USB, senza latenza percepibile e senza driver o programmi aggiuntivi.
* **Tracciamento affinato:** i calcoli dei layout Square e Diamond sono stati rielaborati per un puntatore molto stabile anche vicino allo schermo e con la pistola inclinata sul proprio asse. Quando questi miglioramenti avranno dato buona prova di sé, è mia intenzione proporli al progetto originale con una Pull Request, perché ne possa beneficiare tutta la community di OpenFIRE.
* **Fedele all'originale:** a parte gli adattamenti per ESP32 e il collegamento radio, la logica di controllo segue la versione ufficiale, così miglioramenti e correzioni del TeamOpenFIRE possono continuare a confluire in questo porting.

Un ringraziamento speciale al TeamOpenFIRE per l'eccellente lavoro sul firmware originale: l'architettura di base è merito loro, e a loro va la nostra gratitudine per aver reso disponibile a tutti un sistema così avanzato.

</details>

## Microcontrollori Supportati
Il progetto è sviluppato e provato per l'**ESP32-S3**, che supporta tutte le funzionalità, compresi il collegamento wireless ESP-NOW e la porta USB OTG con cui la pistola si presenta al computer *(ad esempio ESP32-S3-WROOM1-DevKitC-1, Waveshare ESP32-S3-PICO, Waveshare ESP32-S3-ZERO, LILYGO T-Dongle-S3, ESP32-S3 Pocket Dongle S3)*.

Per la costruzione più semplice si consigliano queste schede:

| Dispositivo | Schede Consigliate | Utilizzo |
| :--- | :---: | :--- |
| **Lightgun** | <img src="assets/docs/board_scheme/ESP32S3-Devkit-C.svg" width="44%"> <img src="assets/docs/board_scheme/esp32-s3-pico.svg" width="40%"> | **ESP32-S3-DevKitC-1 / Waveshare S3-PICO**<br>Ideali dentro la scocca della pistola, con tanti pin per tutti i pulsanti, la telecamera e i dispositivi di feedback. |
| **Dongle** | <img src="assets/docs/board_scheme/LILYGO-T-Dongle-S3-ESP32-S3.svg" width="45%"> <img src="assets/docs/board_scheme/esp32-s3-pocket-dongle-s3.svg" width="45%"> | **LILYGO T-Dongle-S3 / Pocket Dongle S3**<br>Chiavette già pronte con connettore USB integrato: si inseriscono direttamente nel computer, senza cavi né saldature. |
| **Pedale** | <img src="assets/docs/board_scheme/esp32-s3-zero.svg" width="45%"> | **Waveshare ESP32-S3-ZERO**<br>Piccolissima, entra in un pedale, dove lo spazio è poco e servono pochi pin. |

**Qualsiasi scheda standard, qualsiasi ruolo:** a parte le chiavette USB (LILYGO T-Dongle, Pocket Dongle), fatte per essere inserite nel computer come ricevitori, una DevKitC-1, una PICO o una ZERO si possono usare per la lightgun, per il pedale o anche per un dongle autocostruito con un cavo USB. La guida di ogni modulo mostra i collegamenti.

> *Schede RP2040: il firmware può ancora essere compilato per le schede RP2040 originali, ma solo per il gioco via cavo USB. Lo sviluppo e tutte le funzionalità wireless sono concentrati sull'ESP32-S3.*

## Architettura del Sistema
Il progetto è composto da tre parti, ognuna con la sua guida:

<p align="center">
  <img src="assets/docs/img/architecture_it.png" alt="Architettura del sistema: il pedale wireless (facoltativo) si collega alla lightgun via ESP-NOW, la lightgun via ESP-NOW al dongle, inserito nel PC tramite USB; nel gioco via cavo la lightgun è collegata direttamente al PC con il cavo USB" width="100%">
</p>

Nel gioco senza fili il pedale comunica con la lightgun e la lightgun con il dongle inserito nel PC. Nel gioco via cavo la lightgun è collegata direttamente al PC con il cavo USB.

1. ***Lightgun Firmware***
   Il cuore del sistema: telecamera, pulsanti e dispositivi di feedback (solenoide, rumble, LED), via cavo o senza fili.
   Guida: **[Cartella Lightgun](Lightgun_IT)**

2. ***Dongle Ricevitore***
   Il ponte invisibile tra la lightgun e il PC: riceve i dati della pistola via ESP-NOW e li presenta al computer come normali dispositivi USB.
   Guida: **[Cartella Dongle](Dongle_IT)**

3. ***Pedale Wireless***
   Facoltativo, ma fondamentale per i cover shooter come Time Crisis. Comunica direttamente con la pistola con una latenza bassissima, senza cavi sul pavimento.
   Guida: **[Cartella Pedal](Pedal_IT)**

## Installazione Rapida (Web Flasher)

Il modo consigliato per installare o aggiornare il firmware di qualsiasi modulo (Lightgun, Dongle o Pedale) è il Web Flasher. Niente driver e niente programmi: funziona tutto nel browser.

* **Requisiti:** un computer con Google Chrome, Microsoft Edge o Opera.

**[AVVIA OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=it)**

> **Per utenti esperti:** se il tuo browser non supporta il Web Flasher, o preferisci la riga di comando, la guida di ogni modulo spiega come installare manualmente i file `.bin`.

## Gestione della Connettività
La pistola sceglie da sola il collegamento:

* **Cavo USB:** se all'accensione la pistola è collegata al computer con un cavo USB dati, gioca via cavo e spegne la radio.
* **Senza fili:** senza il cavo, la pistola cerca il suo dongle e si associa automaticamente; il dongle ha già scelto il canale radio con meno interferenze. Se **Pedale wireless** è attivo, la pistola cerca poi il pedale per 10 secondi. Da quel momento il computer vede la pistola esattamente come se fosse collegata via cavo.
* **Riconnessione rapida:** se spegni e riaccendi solo la pistola, si ricollega quasi all'istante al dongle e al pedale a cui era associata, purché siano rimasti accesi. Dopo aver riavviato il dongle, riavvia anche il pedale wireless, se utilizzato, e poi la pistola: il dongle potrebbe aver scelto un canale radio diverso. Se riavvii soltanto il pedale, riavvia anche la pistola.
* **Stato a colpo d'occhio:** i display di pistola e dongle mostrano icone per tipo e stato del collegamento; il pedale usa i suoi 4 LED.

La [guida lightgun](Lightgun_IT) descrive la sequenza di avvio passo per passo.

## Progetto Hardware PICON-AS
Per costruire una lightgun completamente senza fili e a batteria per questo firmware c'è il progetto di riferimento **PICON-AS**: una lightgun derivata da PICON-OG, pensata per una batteria Li-ion 21700 ricaricabile e per l'ecosistema wireless. Include istruzioni di montaggio dettagliate, file STL per la stampa 3D e schemi elettrici.

Manuale hardware: **[Sito Documentazione PICON-AS](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/)**

> [!NOTE]
> Il sito è già utilizzabile e i contenuti tecnici sono corretti; restano da completare alcune sezioni delle istruzioni. Per ora è solo in italiano e sarà tradotto in inglese quando sarà completo.

## Approfondimenti

- [Manuale operativo](Lightgun_Book_IT): pulsanti, modalità pausa, calibrazione, profili, problemi comuni e limiti noti.
- [Documentazione MAMEHOOKER](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/wiki/MAMEHOOKER_Documentation_IT): come impostare il force feedback guidato dal gioco.
- [Comandi seriali OpenFIRE](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/wiki/Serial_Commands_OpenFIRE_IT): i comandi che la pistola accetta dai programmi di force feedback.
- [Changelog](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/CHANGELOG.md#versione-italiana): cosa è cambiato in ogni versione.
- [Guida alla compilazione](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/lightgun/docs/COMPILING.md#versione-italiana): per gli sviluppatori che vogliono compilare da sé il firmware.
