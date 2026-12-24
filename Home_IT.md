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
  <br><br>
  <a href="https://youtu.be/SfQCSuYQOSA"><img src="https://img.youtube.com/vi/SfQCSuYQOSA/maxresdefault.jpg" alt="OpenFIRE ESP32 Video Showcase 7" width="260"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://youtu.be/jKPUAKSfPyU"><img src="https://img.youtube.com/vi/jKPUAKSfPyU/maxresdefault.jpg" alt="OpenFIRE ESP32 Video Showcase 8" width="260"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://youtu.be/YSaIMwNO9v8"><img src="https://img.youtube.com/vi/YSaIMwNO9v8/maxresdefault.jpg" alt="OpenFIRE ESP32 Video Showcase 9" width="260"></a>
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
- **Mirino video facoltativo:** un piccolo display rotondo sulla pistola mostra il gioco ingrandito intorno al punto in cui miri, come un vero cannocchiale da fucile. Il video arriva dal PC senza fili, tramite uno **Scope Dongle** e il programma gratuito **[OpenFIRE Scope Daemon](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon#versione-italiana)**. Fino a quattro mirini, uno per giocatore.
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

Questo repository è il porting del [firmware OpenFIRE](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware) del TeamOpenFIRE sul microcontrollore **ESP32-S3**. Mantiene le funzionalità del progetto originale, con queste differenze principali:

- **Gioco senza fili tramite un dongle:** invece del Bluetooth, la pistola comunica con un piccolo dongle inserito nel computer tramite **ESP-NOW**, il protocollo radio dell'ESP32. La pistola mantiene la stessa reattività e lo stesso comportamento di quando è collegata via cavo.
- **Tracciamento affinato per i layout Square e Diamond:** meno tremolio, migliore gestione della pistola inclinata e più tolleranza quando un emettitore sparisce per un attimo dalla vista, per un puntatore più stabile, preciso fino ai bordi dello schermo e su una gamma di distanze più ampia.
- **Configurazione nel browser:** la pistola si configura con la **[WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=it)** invece che con l'App originale.
- **Mirino video:** un display rotondo facoltativo montato sulla pistola come mirino, che mostra il gioco ingrandito intorno al punto di mira ([guida dello scope](Scope_IT)). È disponibile una custodia pronta da stampare: [OpenFIRE-Scope-3D](https://github.com/alessandro-satanassi/OpenFIRE-Scope-3D#-italiano).

<a id="primi-passi"></a>

## Primi passi

Non conosci ancora OpenFIRE? Ecco cosa ti serve e i passi da seguire; ogni passo rimanda alle istruzioni dettagliate.

**Cosa ti serve:** una lightgun basata su una scheda ESP32-S3, con una telecamera IR, quattro emettitori IR e i pulsanti. Per giocare senza fili servono anche un [dongle](Dongle_IT) collegato al computer e una batteria nella pistola; il [pedale wireless](Pedal_IT) e il [mirino video](Scope_IT) sono facoltativi.

**Quanto è impegnativo?** Puoi seguire il progetto completo [PICON-AS](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/), con scocca da stampare in 3D, schemi di cablaggio e batteria ricaricabile, oppure costruire la tua pistola su una scheda di sviluppo ESP32-S3: bastano conoscenze di base di saldatura e cablaggio. Per il dongle, una chiavetta USB già pronta come la LILYGO T-Dongle-S3 richiede solo l'installazione del firmware, senza saldature ([guida dongle](Dongle_IT)).

**Due strumenti web, due compiti:** il Web Flasher installa o aggiorna il firmware di ogni dispositivo, mentre la WebApp configura e prova la lightgun. Usa prima il Web Flasher, poi la WebApp; entrambi sono raccolti anche nel [portale del progetto](https://alessandro-satanassi.github.io/OpenFIRE-ESP32/?lang=it).

1. **Costruisci la lightgun:** una scheda ESP32-S3, una telecamera IR, un grilletto e, possibilmente, i pulsanti A e B ([requisiti hardware](Lightgun_IT)). Componenti e link per l'acquisto sono sul [sito PICON-AS](https://alessandro-satanassi.github.io/OpenFIRE-PICON-AS-ESP32/). Annota l'esatta [variante della scheda](Lightgun_IT#variante-scheda), ad esempio N16R8.
2. **Installa il firmware** con il [Web Flasher](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=it) in Chrome, Edge o Opera: scegli il dispositivo, la scheda e la sua variante. Per una scheda nuova, o per ripartire dalle impostazioni predefinite, scegli **Installazione Pulita**: cancella tutte le impostazioni e le calibrazioni.
3. **Apri la [WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=it)** e collega la lightgun con un cavo USB dati ([come collegarsi](Lightgun_Book_IT#configurazione-con-la-webapp)).
4. **Imposta pin e telecamera:** assegna i pulsanti e i pin della telecamera in **Layout Scheda**, scegli la telecamera in **Impostazioni Gun → Modello TELECAMERA** (dopo un'installazione pulita è DFRobot/Wii) e, se presente, abilita il display OLED; poi salva ([dettagli](Lightgun_Book_IT#telecamera-display-e-impostazioni-di-avvio)).
5. **Monta i quattro emettitori IR** intorno allo schermo ([configurazione emettitori IR](Lightgun_Book_IT#configurazione-emettitori-ir-italiano)).
6. **Calibra** ogni profilo che usi, poi salva ([come calibrare](Lightgun_Book_IT#come-calibrare-italiano)).
7. **Prova** i pulsanti in **Gun Tests**, la telecamera con **Apri Tester telecamera IR...** e la mira con **Apri Prova puntamento...** ([modalità di test](Lightgun_Book_IT#modalità-di-test-italiano)).
8. **Gioca** con il cavo USB, oppure senza fili: inserisci il [dongle](Dongle_IT) e attendi circa 20 secondi, accendi il [pedale wireless](Pedal_IT) se lo usi, poi accendi la pistola. [La prima partita](Lightgun_Book_IT#la-prima-partita) spiega come uscire dalla configurazione e impostare i comandi del gioco. Per giocare in due, tre o quattro, vedi [più pistole](Lightgun_Book_IT#modifica-dell-id-usb-per-pistole-multiple-italiano).
9. **Aggiungi il mirino video (facoltativo):** costruisci lo [Scope](Scope_IT) e collegalo alla pistola, inserisci uno [Scope Dongle](Scope_Dongle_IT) nel computer, poi scarica ed esegui l'**OpenFIRE Scope Daemon** da **[https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon/releases/latest](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon/releases/latest)**. Accendi la pistola: il mirino si associa da solo e mostra il gioco intorno alla tua mira. Su Windows, per vedere un gioco che non manda il suo video al demone, spunta **Cattura dello schermo attiva** nel menu dell'icona del demone, oppure fai partire la cattura da sola in **Impostazioni > Cattura dello schermo**; fino ad allora il mirino mostra `NO SIGNAL`. Su Linux e macOS il mirino mostra solo i giochi che mandano il loro video al demone. Cosa fare la prima volta e ogni volta che giochi, passo per passo: [Avvio rapido del mirino](Scope_IT#avvio-rapido).

Dopo la calibrazione, prova [OpenFIRE ShootingGallery](https://alessandro-satanassi.itch.io/openfire-shootinggallery), un mini-gioco pensato per la lightgun, giocabile online oppure scaricabile per Windows, Linux e macOS.

Se qualcosa non funziona, consulta [Problemi comuni](Lightgun_Book_IT#problemi-comuni-italiano). Il [manuale operativo](Lightgun_Book_IT) spiega pulsanti, modalità pausa e profili.

## Prova il mirino video

| [<img src="assets/docs/img/sniper_protocol_it.jpg" width="420" alt="OpenFIRE – Sniper Protocol, schermata iniziale">](https://github.com/alessandro-satanassi/OpenFIRE-SniperProtocol#italiano) | [<img src="assets/docs/img/scope_3d.jpg" width="420" alt="Foto del mirino OpenFIRE stampato in 3D">](https://github.com/alessandro-satanassi/OpenFIRE-Scope-3D#-italiano) |
| :---: | :---: |
| **Gioca: OpenFIRE – Sniper Protocol** | **Costruisci: OpenFIRE-Scope-3D** |
| Uno sparatutto arcade gratuito, fatto per godersi fino in fondo il mirino video. Cerca la finestra giusta sullo schermo, poi guarda nel mirino per distinguere l'aggressore dall'ostaggio. | Il corpo del mirino, pronto da stampare in 3D. Si monta senza colla e si aggancia a una slitta Picatinny. Una guida passo passo ti porta dalla stampante al mirino finito. |
| **[Scarica il gioco](https://github.com/alessandro-satanassi/OpenFIRE-SniperProtocol/releases/latest)** · [Scopri il gioco](https://github.com/alessandro-satanassi/OpenFIRE-SniperProtocol#italiano) | **[Stampa e monta il mirino](https://github.com/alessandro-satanassi/OpenFIRE-Scope-3D#-italiano)** · [Collegamenti e firmware](Scope_IT) |

**Non hai ancora il mirino? Puoi giocare già adesso.** Il gioco funziona anche con la sola pistola o con il solo mouse: in quel caso il mirino compare sul monitor. È per Windows, Linux e macOS. Con una pistola OpenFIRE, rinculo, vibrazione, LED e munizioni sul display seguono il gioco senza installare MAMEHOOKER. Per giocare con il mirino sulla pistola bastano [tre passi](Scope_IT#provalo-con-sniper-protocol).

## Caratteristiche e Funzionalità Principali
Il firmware trasforma il microcontrollore in un controller per lightgun completo, con le funzionalità del progetto originale:

* **Tracciamento IR avanzato:** quattro punti a infrarossi con correzione prospettica in tempo reale, così la mira resta precisa anche quando non sei esattamente di fronte allo schermo. Sono supportati i layout a doppia barra (Square, consigliato) e a rombo (Diamond).
* **Supporto completo delle periferiche:** rinculo e vibrazione (solenoide e motore rumble), controllo della temperatura del solenoide con un sensore TMP36, e illuminazione con LED NeoPixel WS2812B o RGB.
* **Ingressi flessibili e mappatura:** tastiera, mouse a posizionamento assoluto a 5 pulsanti e gamepad dual-stick con D-pad, tutti contemporaneamente, con ogni pulsante liberamente rimappabile.
* **WebApp e memoria interna:** configura e prova la lightgun con la **[WebApp OpenFIRE ESP32](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=it)** online o integrata. Profili di calibrazione e impostazioni sono salvati nella pistola; salva prima di scollegarla o spegnerla.
* **Display OLED:** un display I2C SSD1306 per il menu di pausa, la guida alla calibrazione, lo stato della connessione e i contatori di vite e munizioni.
* **Ampia compatibilità:** funziona con i programmi di force feedback per PC (come MAMEHOOKER, The Hook Of The Reaper e QMamehook) e con MiSTer FPGA.

In più, il porting per ESP32 offre:

<p align="center">
  <img src="assets/lightgun/docs/img/webapp_board_layout.png" alt="WebApp OpenFIRE ESP32, scheda Layout Scheda" width="80%">
</p>

* **Configurazione nel browser:** la **[WebApp OpenFIRE ESP32](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=it)** mappa pin e pulsanti, sceglie la telecamera, calibra i profili e prova la lightgun, senza installare nulla. Usala online tramite il cavo USB o il dongle associato, oppure tieni premuto **B all'accensione per circa 2 secondi** per avviare la WebApp contenuta nella pistola, raggiungibile via Wi-Fi o rete USB, anche da telefono.
* **Aggiornamento del firmware senza aprire la pistola:** tieni premuti **Grilletto + A all'accensione per circa 2 secondi**, poi collega al computer la porta USB OTG della pistola e usa il Web Flasher. Gli aggiornamenti normali mantengono impostazioni e calibrazioni; un'installazione pulita le cancella. Usa firmware della stessa release per lightgun, dongle, pedale, scope e scope dongle.
* **Tre telecamere in un solo firmware:** DFRobot SEN0158 / Wii Cam, PixArt PAJ7025R2 e la grandangolare PAJ7025R3, da scegliere nella WebApp. Il firmware corregge la distorsione della lente grandangolare, e **Impostazioni Gun → Modello TELECAMERA → Affina lente...** misura la lente della tua telecamera passando la pistola sullo schermo (da fare prima di calibrare).
* **Calibrazione con i quattro angoli:** dieci bersagli, compresi gli angoli dello schermo, perché la mira resti sul bersaglio su tutto lo schermo. Nella WebApp il mirino è verde quando la telecamera vede bene tutti e quattro gli emettitori, arancione quando uno è debole e rosso quando ne manca uno, e il tiro viene rifiutato finché un emettitore non è visto o la pistola è troppo ruotata. Dalla pistola, il cursore disegna un piccolo cerchio su ogni bersaglio e il display OLED mostra dove si trova il bersaglio.
* **Calibrazione tollerante:** quando non puoi allontanarti abbastanza, l'opzione **Calibrazione tollerante** accetta meno emettitori ai bordi e agli angoli ([come funziona](Lightgun_Book_IT#calibrazione-tollerante-italiano)). La calibrazione standard resta quella predefinita e la più precisa.
* **Posizionamento degli emettitori:** oltre al rettangolo verticale consigliato, il layout Square funziona anche con i LED agli angoli dello schermo. L'assistente di allineamento posiziona i LED per la massima precisione alla tua distanza di gioco, e il test della telecamera IR mostra dimensione e luminosità di ogni punto luminoso.
* **Correzione della parallasse:** per le pistole con la telecamera sotto il mirino, la mira resta sul bersaglio quando giochi più vicino o più lontano dallo schermo rispetto a dove hai calibrato.
* **Prove:** **Apri Prova puntamento...** controlla insieme mira, pulsanti e rinculo su una griglia a schermo intero, e **Misura polling rate** mostra quante volte la pistola invia la mira al computer, via cavo o tramite il dongle (circa 209 volte al secondo).
* **Risparmio energetico wireless:** a batteria la pistola va in standby dopo 15 minuti senza uso (oppure 5, 30, 60 minuti, o mai), e il mirino si addormenta con lei; premi il grilletto per riprendere, ancora associata. Il pedale spegne la radio dopo 15 minuti senza pressioni e si risveglia con una pressione.
* **Potenza di trasmissione wireless:** da 2 a 20 dBm, in **Impostazioni Gun → Input / Output** (visibile con **Visualizza > Mostra Impostazioni Non Sicure**).
* **Modalità di uscita dal menu di pausa:** passa da mouse assoluto a gamepad (mira sullo stick destro o sinistro) mentre giochi, dal Simple Pause Menu oppure con Select + Su / Select + Giù nella modalità pausa Hotkey.
* **Ingressi normalmente chiusi (NC):** pulsanti, pedali e interruttori con contatto normalmente chiuso, come il caricatore Blamcon Vyper, funzionano spuntando **NC** accanto al loro pin in **Layout Scheda**.
* **Mirino video:** un display rotondo sulla pistola mostra il gioco ingrandito intorno alla mira, fino a 60 fotogrammi al secondo, con l'immagine che resta dritta quando inclini la pistola ([guida dello scope](Scope_IT)).

[Apri il portale dell'ecosistema](https://alessandro-satanassi.github.io/OpenFIRE-ESP32/?lang=it) per configurazione, installazione firmware e download.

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
Il progetto è sviluppato e provato per l'**ESP32-S3**, che supporta tutte le funzionalità, compresi il collegamento wireless ESP-NOW e la porta USB OTG con cui la pistola si presenta al computer *(ad esempio ESP32-S3-WROOM1-DevKitC-1, Waveshare ESP32-S3-PICO, Waveshare ESP32-S3-ZERO, LILYGO T-Dongle-S3, ESP32-S3 Pocket Dongle S3)*. Il mirino video e il suo Scope Dongle usano l'**ESP32-C5**, per la sua radio Wi-Fi 6 a 5 GHz *(Waveshare ESP32-C5-ZERO, LILYGO T-Dongle-C5)*.

Per la costruzione più semplice si consigliano queste schede:

| Dispositivo | Schede Consigliate | Utilizzo |
| :--- | :---: | :--- |
| **Lightgun** | <img src="assets/docs/board_scheme/ESP32S3-Devkit-C.svg" width="44%"> <img src="assets/docs/board_scheme/esp32-s3-pico.svg" width="40%"> | **ESP32-S3-DevKitC-1 / Waveshare S3-PICO**<br>Ideali dentro la scocca della pistola, con tanti pin per tutti i pulsanti, la telecamera e i dispositivi di feedback. |
| **Dongle** | <img src="assets/docs/board_scheme/LILYGO-T-Dongle-S3-ESP32-S3.svg" width="45%"> <img src="assets/docs/board_scheme/esp32-s3-pocket-dongle-s3.svg" width="45%"> | **LILYGO T-Dongle-S3 / Pocket Dongle S3**<br>Chiavette già pronte con connettore USB integrato: si inseriscono direttamente nel computer, senza cavi né saldature. |
| **Pedale** | <img src="assets/docs/board_scheme/esp32-s3-zero.svg" width="45%"> | **Waveshare ESP32-S3-ZERO**<br>Piccolissima, entra in un pedale, dove lo spazio è poco e servono pochi pin. |
| **Scope** | <img src="assets/docs/board_scheme/esp32-c5-zero.svg" width="45%"> | **Waveshare ESP32-C5-ZERO**<br>Piccolissima, entra sulla pistola dietro il display rotondo del mirino. |
| **Scope Dongle** | <img src="assets/docs/board_scheme/LILYGO-T-Dongle-C5.svg" width="45%"> <img src="assets/docs/board_scheme/esp32-c5-zero.svg" width="40%"> | **LILYGO T-Dongle-C5 / Waveshare ESP32-C5-ZERO**<br>La chiavetta LILYGO si inserisce direttamente nel computer e ha già il suo display; la scheda Waveshare si collega con un cavo USB-C. |

**Qualsiasi scheda ESP32-S3 standard, qualsiasi ruolo:** a parte le chiavette USB (LILYGO T-Dongle-S3, Pocket Dongle S3), fatte per essere inserite nel computer come ricevitori, una ESP32-S3 DevKitC-1, S3-PICO o S3-ZERO si può usare per la lightgun, per il pedale o anche per un dongle autocostruito con un cavo USB. Lo Scope e lo Scope Dongle richiedono invece una scheda ESP32-C5 (Waveshare ESP32-C5-ZERO, oppure la LILYGO T-Dongle-C5 per lo Scope Dongle). La guida di ogni modulo mostra i collegamenti.

> *Schede RP2040: il firmware può ancora essere compilato per le schede RP2040 originali, ma solo per il gioco via cavo USB. Lo sviluppo e tutte le funzionalità wireless sono concentrati sull'ESP32-S3.*

## Architettura del Sistema
Il progetto è composto da cinque parti, ognuna con la sua guida:

<p align="center">
  <img src="assets/docs/img/architecture_it.png" alt="Architettura del sistema: il pedale wireless (facoltativo) si collega alla lightgun via ESP-NOW, la lightgun via ESP-NOW al dongle, inserito nel PC tramite USB; nel gioco via cavo la lightgun è collegata direttamente al PC con il cavo USB; il mirino video (facoltativo) è collegato con fili alla lightgun e riceve il video via Wi-Fi 5 GHz dallo Scope Dongle, inserito via USB nel PC dove gira lo Scope Daemon" width="100%">
</p>

Nel gioco senza fili il pedale comunica con la lightgun e la lightgun con il dongle inserito nel PC. Nel gioco via cavo la lightgun è collegata direttamente al PC con il cavo USB. Il mirino video funziona allo stesso modo in entrambi i casi: ha il suo Scope Dongle e il suo collegamento radio.

1. ***Lightgun Firmware***
   Il cuore del sistema: telecamera, pulsanti e dispositivi di feedback (solenoide, rumble, LED), via cavo o senza fili.
   Guida: **[Lightgun](Lightgun_IT)**

2. ***Dongle Ricevitore***
   Il ponte invisibile tra la lightgun e il PC: riceve i dati della pistola via ESP-NOW e li presenta al computer come normali dispositivi USB.
   Guida: **[Dongle](Dongle_IT)**

3. ***Pedale Wireless***
   Facoltativo, ma fondamentale per i cover shooter come Time Crisis. Comunica direttamente con la pistola con una latenza bassissima, senza cavi sul pavimento.
   Guida: **[Pedal](Pedal_IT)**

4. ***Mirino Video (Scope)***
   Facoltativo: un display rotondo sulla pistola che mostra il gioco ingrandito intorno alla mira, collegato alla pistola con quattro fili (alimentazione e dati).
   Guida: **[Scope](Scope_IT)**

5. ***Scope Dongle e OpenFIRE Scope Daemon***
   Lo Scope Dongle, inserito nel computer, invia il video al mirino tramite Wi-Fi a 5 GHz. Il video arriva dall'**[OpenFIRE Scope Daemon](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon#versione-italiana)**, un programma gratuito che gira sul PC (Windows, Linux e macOS): prende dallo schermo l'immagine intorno al punto di mira (su Windows) oppure la riceve dai giochi che supportano il mirino.
   Guida: **[Scope Dongle](Scope_Dongle_IT)** · Download: **[https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon/releases/latest](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon/releases/latest)**

## Installazione Rapida (Web Flasher)

Il modo consigliato per installare o aggiornare il firmware di qualsiasi modulo (Lightgun, Dongle, Pedale, Scope o Scope Dongle) è il Web Flasher. Niente driver e niente programmi: funziona tutto nel browser.

* **Requisiti:** un computer con Google Chrome, Microsoft Edge o Opera.

**[AVVIA OPENFIRE ESP32 WEB FLASHER](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=it)**

> **Per utenti esperti:** se il tuo browser non supporta il Web Flasher, o preferisci la riga di comando, la guida di ogni modulo spiega come installare manualmente i file `.bin`.

## Gestione della Connettività
La pistola sceglie da sola il collegamento:

* **Cavo USB:** se all'accensione la pistola è collegata al computer con un cavo USB dati, gioca via cavo e spegne la radio.
* **Senza fili:** senza il cavo, la pistola cerca il suo dongle e si associa automaticamente; il dongle ha già scelto il canale radio con meno interferenze. Se **Pedale wireless** è attivo, la pistola cerca poi il pedale per 10 secondi. Da quel momento il computer vede la pistola esattamente come se fosse collegata via cavo.
* **Riconnessione rapida:** se spegni e riaccendi solo la pistola, si ricollega quasi all'istante al dongle e al pedale a cui era associata, purché siano rimasti accesi. Dopo aver riavviato il dongle, riavvia anche il pedale wireless, se utilizzato, e poi la pistola: il dongle potrebbe aver scelto un canale radio diverso. Se riavvii soltanto il pedale, riavvia anche la pistola.
* **Stato a colpo d'occhio:** i display di pistola e dongle mostrano icone per tipo e stato del collegamento; il pedale usa i suoi 4 LED.
* **Mirino video:** lo scope riceve dalla pistola il numero di giocatore e si associa da solo a uno Scope Dongle libero su un canale a 5 GHz, separato dal collegamento della pistola. Resta associato a quello finché non vengono riavviati entrambi ([guida dello scope](Scope_IT)).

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
- [Mirino video](Scope_IT) e [Scope Dongle](Scope_Dongle_IT): costruzione, installazione e uso del mirino.
- [OpenFIRE Scope Daemon](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon#versione-italiana): il programma per PC che invia il video ai mirini; per chi sviluppa giochi, spiega anche come inviare il video da un gioco.
- [Guida alla compilazione](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/lightgun/docs/COMPILING.md#versione-italiana): per gli sviluppatori che vogliono compilare da sé il firmware.
