# OpenFIRE - Il Manuale di utilizzo!

*... adattato per ESP32 dal progetto originale [OpenFIRE](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware/blob/OpenFIRE-dev/OpenFIREmain/README.md).*

Questo manuale ti accompagna da una pistola con il firmware appena installato alla prima partita: posizionamento degli emettitori IR, configurazione, calibrazione e tutto quello che puoi fare dalla pistola mentre giochi.

## Indice:
 - [Configurazione Emettitori IR](#configurazione-emettitori-ir-italiano)
 - [Configurazione della Scheda](#configurazione-della-scheda-italiano)
   - [Configurazione con la WebApp](#configurazione-con-la-webapp)
   - [Ingressi normalmente chiusi (NC)](#ingressi-normalmente-chiusi-nc)
   - [Salvare il layout dei pin in un file](#salvare-il-layout-dei-pin-in-un-file)
   - [Modalità speciali all'avvio](#modalita-speciali-allavvio)
   - [Telecamera, display e impostazioni di avvio](#telecamera-display-e-impostazioni-di-avvio)
   - [Mirino video](#mirino-video)
 - [Prima Configurazione](#prima-configurazione-italiano)
 - [Manuale Operativo](#manuale-operativo-italiano)
   - [La prima partita](#la-prima-partita)
   - [Modalità di Funzionamento](#modalità-di-funzionamento-italiano)
   - [Pulsanti Predefiniti](#pulsanti-predefiniti-italiano)
   - [Pulsanti Predefiniti in Modalità Pausa](#pulsanti-predefiniti-in-modalità-pausa-hotkey-italiano)
   - [Controlli per il Menu di Pausa Semplificato](#controlli-per-il-menu-di-pausa-semplificato-italiano)
   - [Come Calibrare](#come-calibrare-italiano)
   - [Sensibilità della Telecamera IR](#sensibilità-della-telecamera-ir-italiano)
   - [Profili](#profili-italiano)
   - [Interruttori Software (Toggle)](#interruttori-software-toggle-italiano)
   - [Salvataggio delle Impostazioni nella Flash](#salvataggio-delle-impostazioni-nella-flash-italiano)
   - [Modalità di Test](#modalità-di-test-italiano)
 - [Problemi Comuni](#problemi-comuni-italiano)
 - [Limiti noti](#limiti-noti-italiano)
 - [Programmi di force feedback e multigiocatore](#dettagli-tecnici-e-note-varie-italiano)
   - [Modalità Serial Handoff (Mame Hooker)](#modalità-serial-handoff-mame-hooker-italiano)
   - [Più pistole e multigiocatore](#modifica-dell-id-usb-per-pistole-multiple-italiano)


<a id="configurazione-emettitori-ir-italiano"></a>

## Configurazione Emettitori IR

La pistola rileva il puntamento osservando quattro emettitori a infrarossi posizionati intorno allo schermo. Si possono disporre in due modi:

 - **Layout Square / rettangolare (consigliato):** due LED sopra e due sotto lo schermo, allineati su due colonne. Un rettangolo verticale lascia più libertà di movimento con una camera dal campo visivo stretto. Un rettangolo più largo, anche con i LED agli angoli, può migliorare la precisione quando tutti gli emettitori rimangono visibili. L'assistente di allineamento suggerisce una distanza fra i LED adatta alla tua configurazione. Evita un quadrato o un rettangolo quasi quadrato.
 - **Layout Diamond / a rombo:** un LED al centro di ciascun lato dello schermo (alto, basso, sinistra e destra), non agli angoli.

**Se sposti gli emettitori Square agli angoli dello schermo:** mantieni **Quadrato** (Square) selezionato nel profilo, calibra di nuovo e salva. Non serve scegliere tra rettangolo verticale e orizzontale: la disposizione viene riconosciuta durante la calibrazione.

Usa **emettitori IR da 940 nm per DFRobot/Wii** e **da 850 nm per PAJ7025R2/R3**. La lunghezza d'onda deve corrispondere alla telecamera: aumentare la sensibilità non rimedia a LED sbagliati o a un posizionamento scorretto.

Con una telecamera DFRobot/Wii e un piccolo monitor per PC bastano due barre sensore Wii, una sopra lo schermo e una sotto. Su una TV costruisci o acquista un set di LED IR ad alta potenza e disponili come barre sensore più grandi, sopra e sotto lo schermo.

La **WebApp OpenFIRE ESP32** ha un assistente di allineamento che mostra dove posizionare gli emettitori sul tuo schermo: aprilo con il pulsante **Allineamento Sensore** nella barra dei menu, oppure da ***Aiuto → Apri Assistente allineamento emettitori IR***.

Nell'assistente a schermo intero scegli formato e dimensioni dello schermo, camera ed eventuale lente aggiuntiva. All'apertura, la distanza di gioco parte dal minimo con un buon margine di movimento; cambiando le impostazioni o passando fra Square e Diamond, la distanza scelta rimane invariata. Puoi regolarla a passi di 10 cm, fino a 10 m, oppure premere **Imposta distanza minima ideale**, sotto il cursore, per ritrovarla in base alle scelte attuali. Se entro questo limite non si ottiene un buon margine, il pulsante imposta 10 m con il relativo avviso.

Le posizioni **Square** e le quote in centimetri si aggiornano con la distanza di gioco, privilegiando la precisione di mira e poi la visibilità dei LED. Aumentando la distanza, i LED restano fermi oppure si allontanano fra loro, quando la stima indica un vantaggio. Se sei troppo vicino per qualsiasi disposizione, l'assistente mostra la prima utilizzabile da più lontano; il colore ne descrive i limiti alla distanza che hai scelto. **Diamond** resta al centro dei quattro lati. Nascondi i controlli per vedere meglio i riferimenti di montaggio. L'assistente funziona anche senza pistola collegata e non ne modifica le impostazioni.

**Forza posizione legacy**, sotto il gruppo della distanza, blocca e attenua le impostazioni: Square usa il rapporto base/altezza fisso di 0,711, mentre Diamond resta al centro dei lati. Scegli Square o Diamond prima di attivarlo. Premi di nuovo il pulsante per ripristinare le tue scelte e il posizionamento automatico. Queste posizioni dei LED funzionano più che bene nella maggior parte delle situazioni, ma non sono ottimizzate per la tua postazione. La modalità legacy non valuta la copertura della camera e non suggerisce una distanza di gioco.

Il **verde** verifica quattro LED con la pistola dritta e almeno tre con rotazioni fino a 15° per lato, lasciando margine per spostarsi lateralmente e fare un piccolo passo avanti. L'**arancione** indica meno libertà di movimento; il **rosso** avvisa che alcuni LED possono uscire dalla vista anche con la pistola dritta. Le lenti aggiuntive usano il fattore indicato, combinato con il campo visivo nativo della camera. Sono stime geometriche, non una garanzia della portata di rilevamento. Verifica i quattro angoli nel test della camera IR. Puoi calibrare da più lontano e poi giocare alla distanza scelta senza spostare i LED; se invece li sposti, ripeti la calibrazione.

<table>
  <tr>
    <td valign="middle" width="33%">
      <a href="https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/lightgun/docs/img/IR_Emitter_app_001.png">
        <img src="assets/lightgun/docs/img/IR_Emitter_app_001.png">
      </a>
    </td>
    <td valign="middle" width="33%">
      <a href="https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/lightgun/docs/img/IR_Emitter_app_002.png">
        <img src="assets/lightgun/docs/img/IR_Emitter_app_002.png">
      </a>
    </td>
    <td valign="middle" width="33%">
      <a href="https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/lightgun/docs/img/IR_Emitter_monitor.jpeg">
        <img src="assets/lightgun/docs/img/IR_Emitter_monitor.jpeg">
      </a>
    </td>
  </tr>
</table>

<a id="configurazione-della-scheda-italiano"></a>

## Configurazione della Scheda

Tutto si configura con la **WebApp OpenFIRE ESP32**: pin e pulsanti, telecamera, profili di calibrazione, force feedback, oltre ai test degli ingressi, dei feedback e della telecamera IR. Puoi aprirla in due modi:

- **online**, dal browser di un computer con supporto Web Serial, come Chrome o Edge;
- **[offline](#configurazione-con-la-webapp)**, dalla WebApp contenuta nella pistola stessa. Funziona con qualsiasi browser attuale, compresi Firefox, Safari e i browser dei telefoni, e non richiede Internet.

Se preferisci un programma da installare o il tuo browser non supporta le WebApp, puoi scaricare un'App desktop compatibile, basata su quella del progetto OpenFIRE originale, dalla [pagina Tools](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-Tools/?lang=it) (raggiungibile anche dal [portale del progetto](https://alessandro-satanassi.github.io/OpenFIRE-ESP32/?lang=it)). Usa la sezione **OpenFIRE App CUSTOM per firmware ESP32 7.x**: le altre App di quella pagina, comprese quelle del progetto originale, non funzionano con questo firmware.

Mentre una pagina di configurazione è collegata, la pistola è in modalità configurazione e non funziona come mouse o controller. Salva le modifiche e attendi la conferma prima di scollegarla o spegnerla. Se un salvataggio non viene confermato, segui il messaggio mostrato, ricollegati e controlla le impostazioni: non darlo per riuscito.

<a id="configurazione-con-la-webapp"></a>

### Configurazione con la WebApp

**Online, da computer:**

1. Accendi la lightgun normalmente, senza tenere premuti pulsanti. Collega la sua porta USB OTG con un cavo dati, oppure inserisci il dongle wireless associato.
2. Apri la [WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/?lang=it) con Chrome o Edge.
3. Fai clic su **Collega una lightgun** e scegli la porta seriale della lightgun (o del suo dongle). La pagina riconosce la versione del firmware e apre la WebApp della stessa versione.
4. Configura, calibra e prova la pistola, poi salva. Chiudi altre pagine di configurazione e programmi seriali che potrebbero usare la stessa porta.

**Offline, con la WebApp contenuta nella lightgun:**

Accendi la pistola tenendo premuto **B** per circa 2 secondi (vedi [Modalità speciali all'avvio](#modalita-speciali-allavvio)). Niente Internet e niente da scaricare.

- **Wi-Fi, anche da telefono:** collegati alla rete **OpenFIRE_Config**. Se compare una pagina di benvenuto, scegli di restare connesso anche senza Internet (su alcuni Android: la voce del menu per usare la rete così com'è). Poi apri il **browser normale**, non la finestra di benvenuto, e vai su **http://openfire.local/**, oppure su **http://192.168.4.1/** se questo indirizzo non funziona.
- **Cavo USB:** su un computer che supporta la rete via USB (NCM), collega direttamente la pistola e apri **http://192.168.7.1/** (può funzionare anche **http://openfire.local/**). Il Wi-Fi non serve.
- **Pistola a batteria:** tieni il dongle inserito e associato: senza cavo USB la pistola completa l'avvio, e attiva la rete **OpenFIRE_Config**, solo dopo essersi collegata al dongle. Per configurarla via Wi-Fi non serve il cavo USB. Quando colleghi la WebApp la pistola entra in modalità configurazione: il gioco normale è sospeso fino alla disconnessione.
- **Disconnetti:** **Disconnetti**, nella barra di stato, rimette la pistola nel gioco normale senza chiudere la pagina, e la pagina smette di collegarsi da sola; **Connetti** la collega di nuovo, senza porte da scegliere.
- **Porta seriale:** in questa modalità la porta seriale USB della pistola è sostituita dal collegamento di rete. La configurazione online e i programmi seriali come MAMEHOOKER non sono disponibili sulla porta USB della pistola finché non la riavvii normalmente. Il dongle mantiene la propria porta seriale, ma non usarla con un altro programma mentre la WebApp è collegata alla pistola.

Usa una sola pagina di configurazione alla volta. Al termine salva, chiudi la pagina e **riavvia la pistola senza tenere premuti pulsanti** per tornare al gioco normale.

<a id="ingressi-normalmente-chiusi-nc"></a>

### Ingressi normalmente chiusi (NC)

Pulsanti, pedali e interruttori sono normalmente aperti: collegano il loro pin a GND quando sono premuti o accesi. Un dispositivo **normalmente chiuso**, come l'interruttore del caricatore della Blamcon Vyper, fa il contrario. Per usarlo, in **Layout Scheda** della WebApp o dell'App desktop:

1. Spunta **Usa pin personalizzati**.
2. Attiva **Visualizza > Mostra Impostazioni Non Sicure**, poi spunta **Modifica ingressi NC** per mostrare le caselle **NC** accanto ai pin. Quando questa opzione è disattivata, sui pin invertiti compare solo la scritta **NC**. L'opzione non viene salvata: si disattiva a ogni connessione e quando disattivi **Mostra Impostazioni Non Sicure**, per evitare modifiche accidentali. Le inversioni già impostate vengono mantenute.
3. Spunta **NC** accanto all'ingresso, poi **Salva e invia impostazioni**.

La casella **NC** compare solo per pulsanti, pedali collegati alla pistola (non il pedale wireless) e gli interruttori Rumble, Solenoide e Autofire. L'inversione appartiene alla funzione, quindi la segue se la sposti su un altro pin. Se togli la funzione dal pin, la casella NC viene deselezionata. Con il layout predefinito della scheda (Usa pin personalizzati disattivato) nessun ingresso è invertito. L'inversione vale anche per le scorciatoie all'avvio (Grilletto + A, B).

Dopo il salvataggio controlla il risultato nella scheda **Gun Tests**: un pulsante si accende solo mentre è premuto e un interruttore è verde solo quando è acceso, qualunque sia il tipo di contatto.

<a id="salvare-il-layout-dei-pin-in-un-file"></a>

### Salvare il layout dei pin in un file

Con **Usa pin personalizzati** spuntato, **Layout Utente → Esporta layout personalizzato...** in **Layout Scheda** salva in un file l'assegnazione dei pin, caselle NC comprese. **Importa layout personalizzato...** la ricarica, per esempio dopo un'installazione pulita o su un'altra pistola con la stessa scheda. L'importazione sostituisce l'assegnazione dei pin e le caselle NC con quelle del file; poi controlla i pin e fai clic su **Salva e invia impostazioni**. La WebApp e l'App desktop usano gli stessi file.

Un file che non si può usare viene rifiutato e non viene cambiato nulla: **La scheda non corrisponde** di solito indica un file creato per un'altra scheda, **Errore di lettura del file** un file danneggiato o incompleto.

I file di layout esportati dal firmware OpenFIRE originale usano un formato diverso e non si possono importare (**Errore di lettura del file**): reimposta i pin in **Layout Scheda**, poi esporta un nuovo file.

<a id="modalita-speciali-allavvio"></a>

### Modalità speciali all'avvio

Tieni premuti i pulsanti **prima di accendere o riavviare** la pistola e mantienili per circa **2 secondi**, finché la modalità non parte. Queste scorciatoie richiedono una pistola che esegue già questo firmware, con i pulsanti mappati e funzionanti.

| Pulsanti tenuti premuti all'avvio | Risultato |
| --- | --- |
| Nessuno | Funzionamento normale. |
| **Grilletto + A** | Modalità aggiornamento firmware; sull'OLED, se presente, compare **Ready for firmware update**. Collega la porta USB OTG della pistola stessa e usa il [Web Flasher](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/?lang=it). |
| **B** | WebApp offline via Wi-Fi e, con il cavo USB, via rete USB. Sull'OLED la barra superiore ha i colori invertiti e mostra un ingranaggio. |

Se tieni premute entrambe le combinazioni, ha la precedenza l'aggiornamento del firmware. **A e B sono i pulsanti della pistola, non il pulsante BOOT della scheda.** Su una scheda vuota, con un firmware precedente o quando le scorciatoie non funzionano, usa invece i pulsanti BOOT/RESET della scheda.

La scorciatoia non serve sempre: su una pistola in funzionamento normale il Web Flasher può portarla da solo in modalità aggiornamento, e lo stesso fa **Riavvia il microcontrollore in modalità aggiornamento firmware** nella scheda *Gun Tests* della WebApp. Dopo questo riavvio la porta seriale cambia: avvia di nuovo l'installazione e scegli la nuova porta. Il firmware non si può installare attraverso il dongle wireless o via Wi-Fi.

Per l'installazione scegli il file della tua **scheda e della sua variante flash/PSRAM**; la telecamera non conta. **Aggiornamento Base** conserva le impostazioni, **Installazione Pulita** cancella tutte le impostazioni e calibrazioni e scrive lo stesso firmware. Se sulla scheda c'era prima un altro firmware, è consigliata un'installazione pulita: annota prima le impostazioni, poi configura e calibra di nuovo.

### Telecamera, display e impostazioni di avvio

- **Telecamera:** in **Impostazioni Gun → Modello TELECAMERA** scegli **DFRobot SEN0158 / WiiCam**, **PixArt PAJ7025 R2** o **PixArt PAJ7025 R3** secondo la tua telecamera (attiva **Sblocca modifica TELECAMERA** se la scelta è bloccata). Poi assegna i suoi pin nel **Layout Scheda**: **SDA telecamera** e **SCL telecamera** per la DFRobot/Wii, oppure **SPI MISO**, **MOSI**, **SCK** e **CS telecamera** per le PixArt, oltre ad alimentazione e massa. Salva, e calibra di nuovo dopo aver cambiato telecamera, lente o posizione degli emettitori. L'ottica grandangolare della R3 aiuta quando si gioca vicino allo schermo; da sola non garantisce più precisione o portata. Dopo un'installazione pulita la telecamera impostata è **DFRobot SEN0158 / WiiCam**: con una PAJ7025R2 o R3 selezionala e imposta i suoi pin prima di calibrare, altrimenti la WebApp segnala **Errore dispositivo: Fotocamera non disponibile!**
- **Correzione parallasse (telecamera sotto il mirino):** nello stesso riquadro **Modello TELECAMERA**, anch'essa dietro **Sblocca modifica TELECAMERA**. Corregge la mira quando la telecamera è più in basso del mirino e giochi più vicino o più lontano dallo schermo rispetto a dove hai calibrato: senza, la mira sale quando ti allontani e scende quando ti avvicini. Lascia **0** se la telecamera è sulla linea del mirino. **Valore di partenza**, per ogni cm tra telecamera e mirino: circa **3** su un monitor da 27", circa **1,5** su una TV da 55" (valore esatto: cm tra telecamera e mirino × 100 / cm tra il LED in alto e quello in basso). **Regolazione fine**: calibra, allontanati fino a circa una volta e mezza quella distanza e mira un punto; cursore sopra il punto: aumenta il valore di 1, cursore sotto: diminuiscilo di 1. Calibra una volta ogni profilo dopo averla impostata.
- **Affinamento della lente della telecamera (facoltativo):** nello stesso riquadro **Modello TELECAMERA**, dietro **Sblocca modifica TELECAMERA**. Misura la lente della tua telecamera; utile soprattutto con la grandangolare PAJ7025 R3. Va fatto **prima** di calibrare, con il modello di telecamera già salvato. Premi **Affina lente...**: una finestra a schermo intero ti guida in tre passi, con una sola indicazione per volta sullo schermo: (1) muovi lentamente la pistola su tutto lo schermo finché ogni quadrato è verde; (2) porta il mirino bianco nel cerchio giallo, avvicinandoti o allontanandoti quando richiesto; (3) ruota la pistola sul suo asse, come per girare una chiave, verso un lato e, tenendola così, muovi lentamente il mirino finché quel lato diventa verde, poi fai lo stesso dall'altro lato. I passi già coperti vengono saltati; quando tutto è verde il calcolo parte da solo (**Esc** annulla in qualsiasi momento). Il risultato mostra i valori attuali accanto a quelli calcolati: **Applica** quando sono stati trovati valori migliori; **Tieni attuali** (consigliato) quando i valori calcolati non migliorano in modo sicuro quelli attuali; **Chiudi** quando non serve cambiare niente o non è stata trovata una modifica affidabile; **ERRORE** al posto dei valori calcolati quando il calcolo non riesce (**Ripeti**). Dopo aver applicato, **salva** e **calibra di nuovo ogni profilo che usi**. I valori appartengono alla telecamera, non a un profilo: scegliendo un altro modello di telecamera tornano i suoi valori predefiniti, e lo stesso fa **Valori predefiniti**. Dettagli: [correzione della lente, paragrafo 12](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/blob/main/lightgun/lib/OpenFIREPosition/OpenFIRE-Lens-Correction-EN-IT.md#italiano).
- **Display OLED:** disattivato per impostazione predefinita. Attiva **Abilita Display OLED (SSD1306 128x64)** in **Impostazioni Gun → Periferiche I2C**, assegna nel **Layout Scheda** **SDA periferiche** e **SCL periferiche** ai pin a cui è collegato il display, poi salva e riavvia. Se il display resta spento, prova **Usa Indirizzo Dispositivo Alternativo**.
- **Modalità all'avvio:** scegli **Mouse assoluto** (predefinito), **Gamepad (stick destro)** o **Gamepad (stick sinistro)** in **Impostazioni Gun → Input / Output**, poi salva. È l'uscita usata al successivo avvio normale; puoi comunque cambiarla dalla modalità pausa, fino allo spegnimento, e un programma di force feedback o uno script possono cambiarla con i comandi seriali `M0x0` (mouse assoluto), `M0x1` (gamepad, stick destro) e `M0x1L` (gamepad, stick sinistro).
- **Pedale wireless** (**Impostazioni Gun → Input / Output**): attivalo solo se usi il pedale wireless e lascia non assegnati entrambi gli ingressi dei pedali cablati; altrimenti disattivalo, così la pistola non cerca un pedale a ogni avvio. Un pedale cablato mappato ha sempre la precedenza. Il pedale wireless funziona quando la pistola gioca tramite il dongle; con la pistola collegata al computer via cavo USB, usa un pedale cablato.
- **Risparmio energetico wireless** (**Impostazioni Gun → Input / Output → Risparmio energetico wireless, standby dopo:**): quando la pistola funziona a batteria e gioca tramite il dongle, risparmia la batteria entrando in standby.
  - **Impostazione:** la pistola entra in standby dopo il periodo di inattività selezionato, per esempio quando la appoggi. Scegli **5**, **15** (predefinito), **30** o **60 minuti**, oppure **Disabilitato** per tenerla sempre attiva. La modifica ha effetto dopo il salvataggio, senza riavviare. La pistola non va mai in standby con il cavo USB, mentre è collegata alla WebApp, in modalità pausa o durante la calibrazione.
  - **In standby:** la radio e il display OLED si spengono, rumble e solenoide restano fermi, e il LED RGB integrato della scheda (o, se presente, il primo LED della striscia NeoPixel esterna) lampeggia debolmente in ambra ogni 3 secondi.
  - **Risveglio:** **premi il grilletto**. La pistola si ricollega in un attimo allo stesso dongle, e questa pressione non arriva al gioco come sparo. Gli altri pulsanti e il pedale wireless non la risvegliano. Se il dongle non risponde più (computer spento, dongle scollegato o riavviato), la pistola riparte come all'accensione e lo cerca di nuovo.

- **Potenza di trasmissione wireless** (**Impostazioni Gun → Input / Output → Potenza di trasmissione wireless:**, visibile solo con **Visualizza > Mostra Impostazioni Non Sicure**): la potenza con cui la pistola trasmette al dongle e al pedale in modalità wireless. Scegli uno dei livelli che la radio dell'ESP32-S3 usa davvero: 2, 5, 7, 8,5, 11, 13, 14, 15, **16,5** (predefinito), 18 o 20 dBm. Più bassa consuma meno batteria ma riduce la portata; più alta aumenta la portata. Salva, poi riavvia la pistola: vale dal prossimo avvio. A batteria è anche la potenza della rete **OpenFIRE_Config**, che usa la stessa radio.

<a id="mirino-video"></a>

### Mirino video

L'**OpenFIRE Scope** è un display rotondo facoltativo montato sulla pistola come mirino: mostra il gioco ingrandito intorno al punto in cui miri. Il video arriva dal PC tramite uno **Scope Dongle** e l'**OpenFIRE Scope Daemon**; la pistola dà al mirino solo il numero di giocatore e quanto inclini la pistola, così l'immagine resta dritta. Come costruire lo scope e il suo dongle è spiegato nella [guida dello scope](Scope_IT).

1. **Collegamento:** collega lo scope alla pistola con 4 fili: **5V** a 5V, **GND** a GND, il **GPIO 10** (TX) dello scope a un pin libero della pistola e il **GPIO 9** (RX) dello scope a un altro pin libero. TX va su RX e RX va su TX.
2. **Pin:** in **Layout Scheda**, assegna **UART RX SCOPE** al pin collegato al GPIO 10 dello scope e **UART TX SCOPE** al pin collegato al GPIO 9 dello scope. Salva e riavvia la pistola.
3. **Uso:** lo scope funziona sia con la pistola sul cavo USB sia tramite il dongle. Mostra lo stesso numero di giocatore della pistola (`P1`–`P4`, vedi [Più pistole e multigiocatore](#modifica-dell-id-usb-per-pistole-multiple-italiano)), e va in standby e si risveglia insieme alla pistola.
4. **Video:** inserisci uno Scope Dongle nel computer, poi scarica l'OpenFIRE Scope Daemon ed eseguilo: **[https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon/releases/latest](https://github.com/alessandro-satanassi/OpenFIRE-Scope-Daemon/releases/latest)**. Cosa fare la prima volta e ogni volta che giochi, passo per passo: [Avvio rapido del mirino](Scope_IT#avvio-rapido).

<a id="prima-configurazione-italiano"></a>

## Prima Configurazione
Dopo una nuova installazione, o un'installazione pulita, la pistola non ha ancora una calibrazione: attende la prima e non muove il puntatore; il LED RGB della scheda, se presente, lampeggia in arancione.

1. Collega la pistola alla WebApp. Se il tuo cablaggio è diverso dal pinout predefinito, assegna almeno il *Grilletto* e il *Pulsante A* nel *Layout Scheda*; scegli la telecamera, prova i pulsanti nella scheda *Gun Tests*, poi salva.
2. Avvia la calibrazione con uno dei pulsanti *Calibra profilo* nella scheda *Profili di calibrazione*. Se preferisci calibrare dalla pistola, disconnetti l'App, riavvia normalmente e premi il grilletto per avviare la procedura (vedi [Come Calibrare](#come-calibrare-italiano)).
3. Dopo aver accettato la calibrazione nell'App, salva e attendi la conferma. La prima calibrazione eseguita dalla pistola, quando non ne è presente una salvata, viene memorizzata automaticamente dopo la conferma.

Se la telecamera non è disponibile (ad esempio perché è selezionato il modello sbagliato), premendo il grilletto la calibrazione non parte: correggi prima le impostazioni della telecamera nella WebApp.

<a id="manuale-operativo-italiano"></a>

## Manuale Operativo
La pistola funziona come un mouse a posizionamento assoluto: dove miri, va il puntatore. Con l'impostazione **Modalità all'avvio** puoi scegliere invece un'uscita gamepad, e un programma di force feedback come MAMEHOOKER può cambiarla durante il gioco (vedi [Modalità Serial Handoff](#modalità-serial-handoff-mame-hooker-italiano)). Puoi cambiarla anche dalla modalità pausa, fino allo spegnimento.

**Come il computer vede la pistola:** il computer riconosce la pistola, collegata direttamente o tramite dongle, come mouse a posizionamento assoluto, tastiera e gamepad USB: non servono driver; giochi ed emulatori la usano come un qualsiasi mouse o controller. La posizione viene aggiornata 209 volte al secondo, circa ogni 4,8 ms, sia via USB sia senza fili. Puoi verificarlo sul tuo computer con **Misura polling rate**, nella barra dei menù della WebApp e della sua pagina iniziale sul web (non nella pagina contenuta nella pistola, dove il browser non vede ogni report) o accanto alla Porta COM nell'App desktop: con la pistola non collegata all'App e in uscita mouse, continua a muoverla dentro il test; la media dovrebbe essere di circa 209 Hz. Per far reagire solenoide, rumble, LED e contatori dell'OLED agli eventi del gioco serve anche un programma di force feedback come MAMEHOOKER. Senza questo programma, il force feedback reagisce solo al grilletto.

I pulsanti in modalità pausa, e la combinazione per entrarci, agiscono quando rilasci l'ultimo pulsante della combinazione: così la pistola distingue una combinazione da una pressione singola.

Mentre la pistola è in pausa, e durante la calibrazione avviata dalla pistola, qualsiasi terminale seriale (il Monitor Seriale dell'IDE Arduino, *PuTTY*, *screen*...) mostra informazioni aggiuntive, come la sensibilità attuale della telecamera.

### La prima partita

Per una prima prova usa una sola pistola con l'uscita predefinita **Mouse Assoluto**:

1. Salva le impostazioni, disconnetti e chiudi l'App di configurazione. Se hai avviato la WebApp offline tenendo premuto B, riavvia la pistola senza tenere premuti pulsanti.
2. Mira sul desktop per controllare che il puntatore segua la tua mira, poi apri il gioco o l'emulatore.
3. Nelle impostazioni dei comandi del gioco abilita l'ingresso mouse/lightgun e seleziona la pistola per il puntamento del giocatore 1, se il gioco permette di scegliere il dispositivo. Associa il grilletto allo sparo e A/B alla ricarica o alle azioni richieste dal gioco. Per impostazione predefinita inviano rispettivamente i pulsanti sinistro, destro e centrale del mouse; vedi [Pulsanti Predefiniti](#pulsanti-predefiniti-italiano).
4. Prova puntamento e pulsanti nel gioco. Alcuni giochi hanno una propria calibrazione o richiedono una particolare modalità di ingresso: segui le loro istruzioni. Se il puntamento funziona sul desktop ma non nel gioco, controlla i comandi del gioco prima di ripetere la calibrazione della pistola.

**Prova la pistola con OpenFIRE ShootingGallery**

Dopo aver configurato e calibrato la pistola, salva le impostazioni e chiudi la WebApp. Puoi provarla con **OpenFIRE ShootingGallery**, un mini-gioco arcade creato appositamente per verificare il puntamento e lo sparo. Usa la modalità **Mouse assoluto**: con i pulsanti predefiniti, il grilletto spara e A ricarica.

[Gioca online o scarica il gioco per Windows, Linux e macOS](https://alessandro-satanassi.itch.io/openfire-shootinggallery) · [Guarda la demo](https://youtu.be/WzNxs4hhthE)

Per mirare e sparare non serve MAMEHOOKER. Puoi configurare in seguito il [force feedback comandato dal gioco](#modalità-serial-handoff-mame-hooker-italiano), se vuoi che rinculo, luci e contatori seguano la partita. Per più pistole vedi [Più pistole e multigiocatore](#modifica-dell-id-usb-per-pistole-multiple-italiano).

<a id="modalità-di-funzionamento-italiano"></a>

### Modalità di Funzionamento
Ogni profilo usa una di queste modalità:
1. **Normale** (**Normal**) - la posizione segue ogni frame della telecamera, senza medie.
2. **Media 1 frame** (**Averaging**) - la posizione è la media del frame attuale e di quello precedente.
3. **Media 2 frame** (**Averaging2**) - la posizione è una media ponderata del frame attuale e dei due precedenti.

Le modalità con media riducono un po' il tremolio senza aggiungere ritardo percepibile. Il porting ESP32 filtra già il tremolio da solo, quindi la modalità consigliata è **Normale** (**Normal**).

<a id="pulsanti-predefiniti-italiano"></a>

### Pulsanti Predefiniti
- **Grilletto (Trigger):** tasto sinistro del mouse
- **A:** tasto destro del mouse (con la modalità pulsanti 'fuori schermo', Start se premuto puntando fuori dallo schermo)
- **B:** tasto centrale del mouse (con la modalità pulsanti 'fuori schermo', Select se premuto puntando fuori dallo schermo)
- **C/Reload:** tasto mouse 4 / pulsante laterale 1 / Indietro
- **Pump Action (ricarica a pompa, es. Cabela's):** tasto destro del mouse
- **Start:** tasto 1 della tastiera
- **Select:** tasto 5 della tastiera
- **Su/Giù/Sinistra/Destra:** frecce direzionali della tastiera
- **Pedale:** tasto mouse 4 / pulsante laterale 1 / Indietro
- **Pedale alternativo:** tasto mouse 5 / pulsante laterale 2 / Avanti
- **C + Start:** tasto Esc della tastiera
- **Home:** entra in modalità pausa

La **Modalità pulsanti 'fuori schermo'** (**Impostazioni Gun → Input / Output**; in inglese *Low Buttons Mode*) è pensata per pistole con pochi pulsanti: quando è attiva, A e B premuti puntando fuori dallo schermo funzionano come Start e Select. Ogni pulsante si può rimappare nella scheda **Mappatura Pulsanti**.

**Stick analogico:** con **Stick analogico X** e **Stick analogico Y** assegnati in **Layout Scheda**, il riquadro **Stick Analogico** della scheda **Mappatura Pulsanti** sceglie se lo stick funziona come stick del gamepad, D-pad o frecce della tastiera. Se una direzione risulta invertita, per esempio spingendo in su il movimento va in giù, attiva **Inverti asse X** (sinistra/destra) o **Inverti asse Y** (su/giù) e salva; la scheda **Gun Tests** mostra subito il risultato.

**Entrare in modalità pausa:** premi **C + Select** (impostazione predefinita), il pulsante **Home** se lo hai, oppure, se la pausa con pressione prolungata è attiva, tieni premuti il grilletto e A **puntando fuori dallo schermo** (verso il pavimento va benissimo).

**Quale modalità di pausa è attiva?** Per impostazione predefinita la pistola usa la modalità di pausa **Hotkey**: una volta in pausa, ogni pulsante o combinazione elencata sotto esegue direttamente la sua funzione. Per usare invece il **Menu di Pausa Semplificato** (un elenco di opzioni da scorrere con i pulsanti, più comodo con un display OLED), attiva **Menu pausa semplice** in **Impostazioni Gun → UI e UX**. Per entrare in pausa con Grilletto + A serve **Abilita pausa con pressione prolungata** nello stesso gruppo, dove imposti anche il tempo di pressione. Salva dopo aver cambiato queste opzioni.

<a id="pulsanti-predefiniti-in-modalità-pausa-hotkey-italiano"></a>

#### Pulsanti Predefiniti in Modalità Pausa (Hotkey)
- **A, B, Start, Select:** seleziona un profilo.
- **Start + A:** modalità Normal (senza medie).
- **Start + B:** medie attive, passando da una modalità di media all'altra (un terminale seriale mostra quale).
- **B + Giù:** diminuisce la sensibilità della telecamera IR (un terminale seriale mostra il livello).
- **B + Su:** aumenta la sensibilità della telecamera IR (un terminale seriale mostra il livello).
- **C/Reload:** esce dalla modalità pausa.
- **Sinistra:** attiva/disattiva il rumble *(solo senza interruttore fisico per il rumble)*.
- **Destra:** attiva/disattiva il solenoide *(solo senza interruttore fisico per il solenoide)*.
- **Grilletto:** avvia la calibrazione.
- **Start + Select:** salva le impostazioni nella memoria della pistola.
- **Select + Su / Select + Giù:** modalità di uscita successiva / precedente (Mouse assoluto, Gamepad stick destro, Gamepad stick sinistro). La riga in alto del display OLED e il LED mostrano la nuova modalità (verde: mouse, blu: stick destro, azzurro: stick sinistro); vale fino allo spegnimento e non viene salvata.

<a id="controlli-per-il-menu-di-pausa-semplificato-italiano"></a>

#### Controlli per il Menu di Pausa Semplificato
- **A o Su:** sposta il cursore in su
- **B o Giù:** sposta il cursore in giù
- **Grilletto:** seleziona l'opzione
- **C:** esce dalla modalità pausa
  - *Tenendo premuto A o B per metà del tempo di pausa con pressione prolungata (poco più di un secondo con i 2,5 secondi predefiniti) si esce anche dal menu.*

Le opzioni, dalla prima all'ultima, prima che l'elenco ricominci:
* **Calibrate** - calibra il profilo corrente (sempre la prima opzione)
* **Profile Select** - cambia profilo (sottomenu)
  * Scegli il profilo 1-4 con i pulsanti di navigazione e il grilletto, oppure premi C per tornare indietro.
* **Output Mode** - modalità di uscita (sottomenu)
  * Scegli Mouse assoluto (Absolute Mouse), Gamepad stick destro (Gamepad Right Stick) o Gamepad stick sinistro (Gamepad Left Stick) con i pulsanti di navigazione e il grilletto, oppure premi C per tornare indietro. La modalità in uso è segnata con un asterisco. Vale fino allo spegnimento e **Save Gun Settings** non la memorizza: la modalità all'avvio si imposta nella WebApp.
* **Save Gun Settings** - salva le impostazioni nella memoria della pistola
* **Rumble Toggle** - attiva/disattiva il rumble *(quando il rumble è abilitato e non c'è l'interruttore fisico)*
* **Solenoid Toggle** - attiva/disattiva il solenoide *(quando il solenoide è abilitato e non c'è l'interruttore fisico)*
* **Send Escape Keypress** - invia il tasto Esc al PC

<a id="come-calibrare-italiano"></a>

### Come Calibrare

La calibrazione insegna alla pistola dove sono i bordi del tuo schermo, così il puntatore arriva esattamente dove miri. Ogni profilo ha la sua calibrazione; ripetila dopo aver spostato gli emettitori o cambiato telecamera o lente.

**Prima di iniziare:** mettiti di fronte al centro dello schermo, alla tua solita distanza di gioco (ma non più vicino della distanza qui sotto), tieni la pistola dritta senza ruotarla attorno alla canna e mira con cura a ogni bersaglio.

**Distanza:** mentre calibri, la telecamera deve vedere tutti e quattro gli emettitori anche quando miri ai bordi e agli angoli dello schermo: più vicino di così i tiri ai bordi vengono rifiutati. La tabella indica la distanza minima dallo schermo, con circa il 10% di margine, nel caso peggiore (emettitori agli angoli dello schermo, oppure al centro dei suoi lati con Diamond). Se giochi più vicino, calibra da questa distanza e poi avvicinati: la pistola si adatta alla distanza, solo vicino ai bordi lavora con meno emettitori in vista. Se non puoi calibrare da questa distanza, usa la [calibrazione tollerante](#calibrazione-tollerante-italiano) della WebApp.

| Schermo 16:9 | DFRobot / Wii | PixArt PAJ7025 R2 | PixArt PAJ7025 R3 |
| --- | --- | --- | --- |
| 24" | 2,0 m | 1,8 m | 0,6 m |
| 32" | 2,7 m | 2,3 m | 0,8 m |
| 43" | 3,6 m | 3,2 m | 1,1 m |
| 55" | 4,6 m | 4,0 m | 1,4 m |
| 65" | 5,5 m | 4,8 m | 1,6 m |
| 75" | 6,3 m | 5,5 m | 1,8 m |

Per qualsiasi altro schermo: la sua larghezza × 3,8 (DFRobot / Wii), × 3,3 (PAJ7025 R2), × 1,1 (PAJ7025 R3, dai dati nominali della sua lente).

Puoi calibrare dalla WebApp (o dall'App desktop), che ti guida e controlla gli emettitori IR a ogni tiro, oppure direttamente dalla pistola.

**Dalla WebApp o dall'App desktop**

Apri la scheda *Profili di calibrazione* e fai clic sul pulsante *Calibra profilo* del profilo che vuoi. Una finestra a schermo intero mostra dieci bersagli uno dopo l'altro: centro, bordo superiore, bordo inferiore, bordo sinistro, bordo destro, i quattro angoli (in alto a destra, in basso a destra, in basso a sinistra, in alto a sinistra) e di nuovo centro. Spara a ogni bersaglio con il grilletto. Gli angoli misurano anche come sono messi gli emettitori attorno allo schermo e correggono piccole differenze nel loro posizionamento.

- **Colore del mirino:** verde quando la telecamera vede bene tutti e quattro gli emettitori, il momento migliore per sparare; arancione quando un emettitore è debole (il tiro viene accettato, ma un emettitore più luminoso dà una mira più stabile); rosso quando un emettitore non viene rilevato.
- **Tiri rifiutati:** finché il mirino è rosso il tiro viene rifiutato e la finestra spiega il motivo. Riporta in vista l'emettitore mancante (allontanati se ai bordi dello schermo esce dalla vista), oppure controlla l'emettitore, la distanza e la [sensibilità della telecamera](#sensibilità-della-telecamera-ir-italiano), poi spara di nuovo. Può succedere anche con il mirino verde, se un emettitore sparisce per un istante: tieni la mira ferma e spara di nuovo.
- **Lightgun troppo ruotata:** un tiro viene rifiutato anche quando la pistola è ruotata attorno alla canna oltre circa 15 gradi con uno schermo 16:9 (18 con 4:3), ben prima che possa confondere gli emettitori, e la finestra della WebApp lo segnala. Tieni la pistola dritta e spara di nuovo.
- **Riquadro LED IR**, in basso a destra: i quattro emettitori nella loro disposizione (Square o Diamond), ognuno con la stessa scala di colori del mirino; il mirino prende il colore del più debole. Un emettitore non rilevato è un cerchio rosso tratteggiato con una X rossa.
- **Avanzamento:** dieci pallini sopra il titolo indicano a quale bersaglio sei. Un breve lampo bianco sul mirino conferma il tiro accettato; poi il bersaglio scorre veloce al punto successivo. In questo momento la calibrazione non è ancora salvata.
- **Legenda**, in basso a sinistra: spiega l'intensità del segnale, la dimensione dei punti IR e il simbolo di emettitore non rilevato.

Dopo l'ultimo bersaglio la finestra passa alla verifica del puntamento: mira in vari punti dello schermo, soprattutto ai bordi e agli angoli, e controlla che il puntatore resti sulla tua linea di mira. Premi il grilletto per accettare, A o B per ripetere la calibrazione, oppure C per uscire senza modifiche (nella WebApp funziona anche il tasto ESC della tastiera). Poi **salva**.

<p align="center">
  <img src="assets/lightgun/docs/img/webapp_calibration_ir.png" alt="Calibrazione nella WebApp: mirino rosso, riquadro con i quattro emettitori di cui uno non visto e il messaggio di tiro rifiutato perché la telecamera non vede tutti e quattro gli emettitori IR" width="70%">
</p>

<a id="calibrazione-tollerante-italiano"></a>
**Calibrazione tollerante**

Se non puoi allontanarti abbastanza e i tiri ai bordi continuano a essere rifiutati, prima di iniziare spunta **Calibrazione tollerante** sotto i pulsanti *Calibra profilo*. È disattivata a ogni apertura della WebApp, così la calibrazione standard resta quella predefinita.

- **Cosa accetta:** i due tiri al centro richiedono ancora tutti e quattro gli emettitori. Ai quattro bordi bastano due emettitori in vista (di solito i due dal lato a cui miri), agli angoli anche meno. Gli emettitori fuori vista vengono ricostruiti dall'ultima forma completa vista.
- **Colore del mirino:** ai bordi, con meno di due emettitori visti il mirino diventa rosso; altrimenti il suo colore indica l'intensità del segnale, come nella calibrazione standard (anche un emettitore molto debole può renderlo rosso). In un angolo con meno di due emettitori diventa invece grigio: puoi sparare e proseguire lo stesso, ma quell'angolo non entra nel calcolo.
- **Controlli che restano attivi:** ai bordi, con almeno due emettitori in vista, un tiro viene rifiutato quando la pistola è troppo ruotata attorno alla canna, quando la mira è ancora lontana dal bersaglio (*mira al bersaglio prima di sparare*) o quando la posizione non è ancora stata aggiornata (*tieni la mira sul bersaglio e spara di nuovo*; `HOLD AIM STEADY` sul display OLED). Se uno di questi rifiuti persiste mentre miri al bersaglio, mira per un attimo verso il centro dello schermo, finché la camera vede almeno tre emettitori, poi torna al bersaglio (*se persiste, mira un attimo verso il centro, poi torna sul bersaglio*). Un tiro a un angolo non viene mai rifiutato: con meno di due emettitori, o quando uno di questi controlli non è superato, viene accettato, ma quell'angolo non entra nel calcolo. Non riconoscono invece un piccolo scostamento dal bersaglio: mira con cura a ognuno.
- **Precisione:** quando la telecamera vede almeno due emettitori anche agli angoli, il risultato è di solito molto vicino alla calibrazione standard. Con meno angoli misurati la calibrazione dispone di meno informazioni e può risultare meno precisa. Se i dati non bastano, la schermata di verifica mostra *Calibrazione non completata*: premi A o B e ripetila, tenendo la mira ferma prima di ogni tiro e, se serve, allontanandoti un po'.

Usala solo quando la calibrazione standard non si riesce a completare dalla tua posizione di gioco: quando si riesce, quella standard resta la più precisa.

**Dalla pistola**

Al primo avvio dopo una nuova installazione o un'installazione pulita, premi il grilletto una volta per avviare la procedura. Questa prima pressione non è un tiro di calibrazione: seguono **dieci tiri sui bersagli** (centro, alto, basso, sinistra, destra, i quattro angoli partendo da in alto a destra in senso orario, centro), poi una pressione del grilletto per confermare la verifica del puntamento. Per le calibrazioni successive entra in pausa e seleziona il profilo come descritto sotto. La calibrazione dalla pistola è sempre quella standard.

1. Seleziona il profilo da calibrare, con A/B/Start/Select nella modalità pausa Hotkey o dal Menu di Pausa Semplificato, e premi il grilletto.
2. Mira al centro dello schermo e premi il grilletto mantenendo la mira ferma.
3. Il cursore si sposta sui quattro bordi uno dopo l'altro: alto, basso, sinistra e destra. Su ogni bordo descrive un piccolo cerchio che tocca il bordo: spara **al punto in cui il cerchio tocca il bordo dello schermo**, non al centro del cerchio.
4. Poi il cursore si sposta sui quattro angoli uno dopo l'altro: in alto a destra, in basso a destra, in basso a sinistra e in alto a sinistra. Su ogni angolo il piccolo cerchio tocca i due bordi: spara **all'angolo esatto dello schermo**, dove i due bordi si incontrano, non al centro del cerchio.
5. Quando il cursore torna al centro, mira al centro del suo piccolo cerchio e spara.
6. La nuova calibrazione viene applicata, così puoi verificarla: mira ai bordi e agli angoli e controlla che il puntatore resti sulla tua linea di mira.
   - Premi il grilletto per accettare la calibrazione.
   - Premi A o B per ricominciare dal passo 2.
   - Premi C/Reload in qualsiasi momento, oppure A/B prima della verifica finale, per annullare e mantenere la calibrazione precedente. Durante la primissima calibrazione dopo un'installazione pulita i pulsanti non la annullano; nella WebApp il tasto ESC chiude comunque la finestra di calibrazione.

Con un display OLED, lo schermo sotto la barra di stato ti guida: una piccola TV con un mirino mostra dove si trova il bersaglio corrente sul monitor, insieme al passo (da **1/10** a **10/10**), al bersaglio (`CORNER` per i quattro angoli) e a `SHOOT`. Alla fine mostra `CHECK AIM`, `TRIGGER: CONFIRM` e `A/B: REPEAT`. I punti bianchi sul display sono le posizioni degli emettitori seguite dalla pistola; alcune possono essere stimate, quindi quattro punti non garantiscono che la telecamera veda davvero tutti e quattro gli emettitori. I controlli dettagliati sugli emettitori (colore del mirino, riquadro LED IR) sono disponibili solo nelle finestre della WebApp e dell'App desktop, ma anche dalla pistola un tiro su un bersaglio viene rifiutato quando la telecamera non vede tutti e quattro gli emettitori o quando la pistola è troppo ruotata attorno alla canna: per qualche secondo la riga in alto del display mostra `LED NOT SEEN` o `HOLD GUN UPRIGHT` al posto del profilo. Riporta in vista l'emettitore (allontanati se ai bordi dello schermo esce dalla vista) o tieni la pistola dritta, poi spara di nuovo.

La prima calibrazione eseguita dalla pistola, quando non ne è presente una salvata, viene **memorizzata automaticamente** alla conferma. Una calibrazione avviata dalla pausa resta attiva solo fino allo spegnimento: **salvala**, con Start + Select nella modalità pausa Hotkey, con Save Settings nel Menu di Pausa Semplificato, oppure dalla WebApp. Altrimenti al riavvio viene ripristinata la calibrazione salvata in precedenza.

<a id="sensibilità-della-telecamera-ir-italiano"></a>

### Sensibilità della Telecamera IR
La sensibilità della telecamera si regola per ogni profilo. Tienila il più alta possibile: troppo bassa e il puntatore perde precisione, troppo alta e la telecamera può rilevare riflessi che fanno saltare il puntatore. Il valore migliore dipende dalla tua installazione: luminosità degli emettitori, distanza, lente della telecamera e superfici lucide vicine.

- **Troppo bassa:** il puntatore si muove a scatti, come se avesse una bassa risoluzione. Se succede con la sensibilità al massimo, gli emettitori non sono abbastanza luminosi.
- **Troppo alta:** il puntatore salta in modo irregolare. Se succede solo mirando a certe zone dello schermo, la telecamera vede un riflesso. Abbassa la sensibilità di un livello o, meglio, elimina o copri la superficie riflettente.

Il test IR della WebApp (vedi [Modalità di Test](#modalità-di-test-italiano)) mostra ogni punto IR che la telecamera vede, con la sua dimensione e luminosità, e rende facile trovare i riflessi.

<a id="profili-italiano"></a>

### Profili
La pistola ha 4 profili di calibrazione, ognuno con la propria calibrazione, modalità di funzionamento, sensibilità della telecamera IR e layout IR. Scegline uno dalla modalità pausa con il suo pulsante (A/B/Start/Select) o dal sottomenu dei profili del Menu di Pausa Semplificato. La scheda **Profili di calibrazione** della WebApp mostra e modifica tutte le impostazioni dei profili, comprese **Sensibilità** e **Modalità**, che in modalità pausa vengono indicate solo su un terminale seriale. Salva dopo averle cambiate.

<a id="interruttori-software-toggle-italiano"></a>

### Interruttori Software (Toggle)
Quando non c'è un interruttore fisico, rumble e solenoide si attivano e disattivano dalla modalità pausa (il LED integrato della scheda mostra il colore):
- **D-Pad Sinistra: Rumble** (salmone) - quando si attiva, il motore gira per un istante.
- **D-Pad Destra: Solenoide** (giallo) - quando si attiva, il solenoide scatta per un istante.

Il Menu di Pausa Semplificato ha le stesse opzioni. Lo stato viene conservato quando salvi e ripristinato all'avvio successivo.

<a id="salvataggio-delle-impostazioni-nella-flash-italiano"></a>

#### Salvataggio delle Impostazioni nella Flash
Calibrazioni, impostazioni dei profili e opzioni della pistola come la mappatura dei pin e l'intensità del rumble si salvano nella memoria della pistola con **Start + Select** nella modalità pausa Hotkey, con Save Settings nel Menu di Pausa Semplificato, oppure salvando nella WebApp e attendendo la conferma. Il profilo selezionato al momento del salvataggio diventa quello usato all'avvio successivo; le impostazioni della pistola (pin, force feedback, ecc.) valgono per *tutti i profili*. Nella WebApp e nell'App desktop **Salva e invia impostazioni** pulsa finché ci sono modifiche non salvate.

<a id="modalità-di-test-italiano"></a>

#### Modalità di Test
La scheda *Gun Tests* della WebApp mostra gli ingressi in tempo reale mentre la pistola è collegata. Un riquadro diventa rosso mentre premi il suo pulsante, e il riquadro **Stick Analogico** mostra dove punta lo stick. La riga **Switch** mostra gli interruttori Rumble, Solenoide e Autofire: verde quando l'interruttore è acceso, grigio quando è spento, tratteggiato quando non ha un pin assegnato. Pulsanti e interruttori tengono conto dell'impostazione **NC**, quindi un contatto normalmente chiuso appare come uno normalmente aperto. Se è montato un TMP36, la temperatura è mostrata accanto agli interruttori.

Il test della telecamera IR mostra i punti IR come li vede la telecamera. Aprilo dalla scheda *Gun Tests* della WebApp con **Apri Tester telecamera IR...**. Serve per allineare la telecamera durante la costruzione, per verificare che tutti e quattro gli emettitori siano seguiti e per trovare i riflessi. Il test usa le impostazioni memorizzate nella pistola, quindi salva le modifiche al layout IR o alla sensibilità prima di aprirlo; la forma che unisce i punti (un rettangolo per Square, un rombo per Diamond) segue il layout del profilo corrente.

Ogni cerchio degli emettitori mostra ciò che la telecamera misura:
- **Dimensione:** segue la grandezza della macchia di luce. Se ti allontani dallo schermo si riduce solo di poco, perché dipende soprattutto dalla luminosità del LED e dall'ottica della telecamera.
- **Riempimento:** più intenso al centro e sfumato verso il bordo. Un cerchio pieno è un LED luminoso e ben rilevato; uno quasi vuoto è un LED debole, vicino al limite di rilevamento.
- **Cerchio tratteggiato con una X rossa:** la telecamera non vede quell'emettitore; la sua posizione è solo stimata.

Il mirino grigio indica dove punta la pistola e il cerchio rosso il centro dei quattro emettitori. La legenda in basso a sinistra spiega ogni simbolo e sottolinea il layout in uso. Verde e ciano servono solo a distinguere gli emettitori: non dicono nulla sulla qualità del segnale.

<p align="center">
  <img src="assets/lightgun/docs/img/webapp_ir_test.png" alt="Test della telecamera IR nella WebApp: tre emettitori visti, con cerchi di dimensione e luminosità diverse, e un emettitore non rilevato, segnato con una X rossa" width="70%">
</p>

La prova puntamento controlla insieme la mira, i pulsanti e il rinculo, su una griglia a schermo intero con nove bersagli (centro, metà dei bordi e angoli). Aprila dalla scheda *Gun Tests* con **Apri Prova puntamento...**, accanto al tester della telecamera IR, nella WebApp o nell'App desktop. Come il test della telecamera IR, la mira usa le impostazioni memorizzate nella pistola, mentre solenoide e rumble seguono le opzioni dell'App, comprese le modifiche non ancora salvate. Il mirino rosso segue il punto in cui mira la pistola con la calibrazione del profilo corrente: diventa arancione quando la telecamera vede solo due o tre emettitori e la mira è stimata, e si attenua con *Emettitori IR non visti* o *Puntamento non disponibile* quando la mira non è utilizzabile, ad esempio subito dopo che gli emettitori sono usciti dalla vista. **FUORI SCHERMO** compare quando la pistola punta fuori dallo schermo. Il grilletto fa lampeggiare il mirino, lascia un segno che svanisce in due secondi (solo quando la mira è valida) e aziona il solenoide, oppure il rumble, se attivo, quando il solenoide è disattivato; gli altri pulsanti mostrano il loro nome intorno al mirino. **H** nasconde la riga dei tasti, **F** disattiva e riattiva il rinculo, **Esc** chiude la prova.

<a id="problemi-comuni-italiano"></a>

## Problemi Comuni

- **Dopo l'installazione la pistola non fa nulla e il puntatore non si muove:** una pistola nuova o dopo un'installazione pulita attende la prima calibrazione (il LED RGB della scheda, se presente, lampeggia in arancione). Premi il grilletto per calibrare, oppure calibra dalla WebApp; vedi [Prima Configurazione](#prima-configurazione-italiano).
- **La WebApp non trova la porta della pistola:** usa un cavo USB **dati** (alcuni cavi servono solo per la ricarica) e Chrome o Edge su computer; gli altri browser possono usare la [WebApp offline](#configurazione-con-la-webapp), e per un browser troppo vecchio per entrambe vedi l'App desktop in [Configurazione della Scheda](#configurazione-della-scheda-italiano). Sulle schede con due connettori USB usa quello collegato all'USB dell'ESP32-S3 (OTG): sulla DevKitC-1, vista dall'alto con i connettori rivolti lontano da te, è quello a destra, davanti al LED NeoPixel integrato (l'immagine della scheda nella sezione **Layout Scheda** della WebApp lo indica come **USB OTG**). Chiudi le altre pagine della WebApp, i monitor seriali e MAMEHOOKER, che possono tenere occupata la porta. Se la pistola è stata avviata tenendo premuto **B**, la sua porta seriale è sostituita dalla rete della WebApp offline: riavvia senza tenere premuti pulsanti.
- **Messaggio della WebApp "Errore dispositivo: Fotocamera non disponibile!":** dopo un'installazione pulita la telecamera impostata è **DFRobot SEN0158 / WiiCam**. Con una PAJ7025R2 o R3 selezionala in **Impostazioni Gun → Modello TELECAMERA**, imposta i suoi pin nel **Layout Scheda**, poi salva e riavvia. Altrimenti controlla l'alimentazione della telecamera e che i suoi fili non siano invertiti né assegnati ad altre funzioni.
- **Nessun punto IR nel test, o ne manca qualcuno:** controlla che gli emettitori siano accesi e adatti alla telecamera (940 nm per DFRobot/Wii, 850 nm per PAJ7025R2/R3), che la telecamera veda tutta la disposizione e che la sensibilità non sia troppo bassa. Salva la sensibilità prima di aprire il test.
- **La calibrazione non passa al bersaglio successivo:** nella WebApp o nell'App desktop (mirino rosso) e dalla pistola (`LED NOT SEEN` sul display) un tiro su un bersaglio viene rifiutato finché la telecamera non vede tutti e quattro gli emettitori. Nel riquadro LED IR, un emettitore segnato con una X rossa deve tornare in vista (allontanati se ai bordi dello schermo esce dalla vista); controlla anche quell'emettitore, la distanza e la [sensibilità della telecamera](#sensibilità-della-telecamera-ir-italiano). Un tiro viene rifiutato anche quando la pistola è troppo ruotata attorno alla canna (`HOLD GUN UPRIGHT` sul display): tienila dritta. Se non puoi allontanarti abbastanza, usa la [calibrazione tollerante](#calibrazione-tollerante-italiano) della WebApp. Vedi [Come Calibrare](#come-calibrare-italiano).
- **Il puntatore non segue il mirino della pistola:** calibra di nuovo stando di fronte al centro dello schermo, senza ruotare la pistola, e controlla che il profilo usi il layout IR giusto (**Quadrato** / Square o **Rombo** / Diamond).
- **Il puntatore salta o trema:** di solito è un riflesso o un'altra sorgente di luce (finestra, lampada, superficie lucida) vista come un punto IR in più. Cercalo nel [test IR](#modalità-di-test-italiano), eliminalo o coprilo, oppure riduci la [sensibilità della telecamera](#sensibilità-della-telecamera-ir-italiano). Calibra di nuovo dopo aver spostato gli emettitori.
- **La pistola non si associa al dongle:** inserisci prima il dongle e attendi circa 20 secondi, poi accendi la pistola senza il cavo USB collegato al computer (con il cavo usa il collegamento USB). Dopo aver scollegato o riavviato il dongle, spegni la pistola e il pedale wireless, se utilizzato. Attendi che il dongle sia pronto per l'associazione, poi accendi prima il pedale (se utilizzato) e infine la pistola. Usa un dongle per ogni pistola, con firmware della stessa release per lightgun e dongle ([guida dongle](Dongle_IT)).
- **Dopo un po' la pistola non risponde e il suo LED lampeggia debolmente in ambra:** è in standby per il risparmio energetico wireless. Premi il grilletto per riprendere. Per cambiare il tempo o disattivarlo, vedi **Risparmio energetico wireless** in [Telecamera, display e impostazioni di avvio](#telecamera-display-e-impostazioni-di-avvio).
- **Il pedale wireless non viene trovato:** funziona solo con una pistola che gioca tramite il dongle. Attiva **Pedale wireless**, lascia non assegnati entrambi gli ingressi dei pedali cablati e salva; accendi il pedale prima della pistola. Dopo aver riavviato il pedale, riavvia anche la pistola.
- **Il display OLED resta spento:** è disattivato per impostazione predefinita; attivalo come spiegato in [Telecamera, display e impostazioni di avvio](#telecamera-display-e-impostazioni-di-avvio).
- **La temperatura letta è troppo alta** (ad esempio circa 90 °C a temperatura ambiente): collega il TMP36 alla scheda con un proprio filo di massa, non condiviso con la telecamera ([consiglio di cablaggio](Lightgun_IT#moduli-opzionali)).
- **Il collegamento wireless si interrompe o ha poca portata:** lascia libera una piccola area intorno all'antenna della scheda della pistola, senza fili sopra o a ridosso e senza metallo che la copra ([consiglio sull'antenna](Lightgun_IT#componenti-obbligatori-essenziali)); lo stesso vale per un dongle o un pedale autocostruiti. Usa inoltre fili di alimentazione del solenoide di almeno 24 AWG, perché fili più sottili possono causare disconnessioni.
- **Un pulsante risulta sempre premuto, o un interruttore funziona al contrario:** probabilmente ha un contatto normalmente chiuso (NC). Spunta **NC** accanto al suo pin; vedi [Ingressi normalmente chiusi (NC)](#ingressi-normalmente-chiusi-nc). La scheda **Gun Tests** mostra ogni ingresso come lo legge la pistola.
- **L'importazione di un file di layout dà "Errore di lettura del file" o "La scheda non corrisponde":** il file è danneggiato, è stato esportato dal firmware OpenFIRE originale o è stato creato per un'altra scheda. Reimposta i pin ed esporta un nuovo file; vedi [Salvare il layout dei pin in un file](#salvare-il-layout-dei-pin-in-un-file).
- **Il mirino video resta su `WAIT`:** non riceve il numero di giocatore dalla pistola. Controlla che TX e RX siano incrociati, che il GND sia collegato e che **UART RX SCOPE** e **UART TX SCOPE** siano assegnati ai pin giusti in **Layout Scheda**; vedi [Mirino video](#mirino-video).
- **Il mirino video mostra `NO SIGNAL`:** è abbinato ma il demone non manda video. Su Windows spunta **Cattura dello schermo attiva** nel menu dell'icona del demone, oppure fai partire la cattura da sola in **Impostazioni > Cattura dello schermo**; su Linux e macOS si vedono solo i giochi che mandano il loro video al demone.

Alcuni comportamenti sono limiti del sistema e non guasti: vedi [Limiti noti](#limiti-noti-italiano).

<a id="limiti-noti-italiano"></a>

## Limiti noti

- Il gioco senza fili richiede una scheda ESP32-S3; sulle schede RP2040 il firmware funziona solo via cavo USB.
- Possono giocare insieme fino a quattro pistole; ogni pistola senza fili richiede il proprio dongle, e il pedale wireless funziona solo con una pistola che gioca tramite il dongle.
- Il firmware si installa dalla porta USB di ciascun dispositivo, non tramite il dongle o via Wi-Fi.
- Mentre la pistola esegue la WebApp offline (B premuto all'avvio), la sua porta seriale USB, e quindi MAMEHOOKER su quella porta, non è disponibile fino a un riavvio normale.
- Le App di configurazione del progetto OpenFIRE originale non funzionano con questo firmware; usa la WebApp o l'App desktop compatibile (vedi [Configurazione della Scheda](#configurazione-della-scheda-italiano)).

<a id="dettagli-tecnici-e-note-varie-italiano"></a>

## Programmi di force feedback e multigiocatore

<a id="modalità-serial-handoff-mame-hooker-italiano"></a>

### Modalità Serial Handoff (Mame Hooker)

I programmi di force feedback comunicano con la pistola attraverso la sua porta seriale USB (o quella del dongle): avvia quindi la pistola normalmente (non nella modalità WebApp offline) e chiudi la WebApp prima di avviarli.

Quando MAMEHOOKER, o un programma simile, invia il suo codice di avvio, la pistola gli passa il controllo dei feedback. Il LED della scheda e gli eventuali NeoPixel esterni *non statici* diventano bianchi a media intensità per segnalarlo, finché il gioco non invia i propri comandi ai LED.

Se è la prima volta che usi MAMEHOOKER: **serve un file ini compatibile per ogni gioco** e **la porta COM della pistola deve corrispondere al numero del giocatore** (COM1 per P1, COM2 per P2, ecc.). Imposta la porta COM in Gestione dispositivi di Windows, oppure su Linux nel registro di Wine del prefisso in cui girano il gioco e MAMEHOOKER. Windows mantiene la stessa porta COM per la stessa pistola, anche con un'altra porta USB o tramite il suo dongle. [La pagina wiki su MAMEHOOKER spiega tutto passo per passo.](https://github.com/alessandro-satanassi/OpenFIRE-Firmware-ESP32/wiki/MAMEHOOKER_Documentation_IT) Su Linux, per usare il force feedback degli emulatori nativi (attualmente MAME, Flycast o i loro core RetroArch), prova [QMamehook](https://github.com/SeongGino/QMamehook).

<a id="modifica-dell-id-usb-per-pistole-multiple-italiano"></a>

### Più pistole e multigiocatore
Per giocare con più pistole sullo stesso computer, assegna a ciascuna un numero di giocatore diverso nella WebApp: P1, P2, P3 o P4. Ogni pistola avrà così un Product ID diverso, che permette a programmi come RetroArch e TeknoParrot di distinguerle. Non serve cambiare il Vendor ID.

1. Collega alla WebApp una pistola alla volta e apri **Impostazioni Gun → Identificatore TinyUSB**.
2. Scegli il giocatore con i pulsanti **P1**–**P4**: **P1** per la prima pistola, **P2** per la seconda, e così via. Dopo un'installazione pulita ogni pistola è **P1**. Con **Visualizzazione avanzata** puoi invece inserire un ID prodotto e un nome personalizzati.
3. Salva e riavvia la pistola.

Il numero del giocatore imposta anche i tasti Start e Select (P1: 1 e 5, P2: 2 e 6, P3: 3 e 7, P4: 4 e 8; con un ID personalizzato restano quelli di P1), compare sui display OLED, sui LED del pedale e sul mirino video ed è il numero da usare per la porta COM di MAMEHOOKER (COM1 per P1, COM2 per P2, ecc.).

**Gioco senza fili con più pistole:** possono giocare senza fili fino a quattro pistole, ognuna con **il proprio dongle** e, se vuoi, il proprio pedale wireless; ogni dongle si associa a una sola pistola. Non importa a quale dongle si associ una pistola: il dongle assume l'identità della pistola (nome, numero del giocatore e numero di serie USB), quindi il computer vede sempre P1 come P1. Associazione e canali radio sono automatici: non c'è nulla da impostare.

Se vuoi, prepara una pistola alla volta: inserisci il primo dongle, attendi circa 20 secondi, accendi il primo pedale e poi la prima pistola, quindi fai lo stesso con la successiva. Così ogni dongle sceglie il canale tenendo conto delle interferenze dei dongle e delle pistole già in uso, e ogni pedale si associa alla pistola giusta, perché un pedale si associa alla prima pistola che lo cerca.
