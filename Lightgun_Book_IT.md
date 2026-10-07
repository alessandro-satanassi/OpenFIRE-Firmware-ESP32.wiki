# OpenFIRE - Il Manuale di utilizzo!

*... adattato per ESP32 7.0.0 dal progetto originale [OpenFIRE](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware/blob/OpenFIRE-dev/OpenFIREmain/README.md):*

## Indice:
 - [Configurazione Emettitori IR](#configurazione-emettitori-ir-italiano)
 - [Configurazione della Scheda](#configurazione-della-scheda-italiano)
   - [Configurazione con la WebApp](#configurazione-con-la-webapp)
   - [Modalità speciali all’avvio](#modalita-speciali-allavvio)
   - [Telecamera, display e impostazioni di avvio](#telecamera-display-e-impostazioni-di-avvio)
 - [Prima Configurazione](#prima-configurazione-italiano)
 - [Manuale Operativo](#manuale-operativo-italiano)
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
 - [Dettagli Tecnici e Note Varie](#dettagli-tecnici-e-note-varie-italiano)
   - [Modalità Serial Handoff (Mame Hooker)](#modalità-serial-handoff-mame-hooker-italiano)
   - [Più pistole e multigiocatore](#modifica-dell-id-usb-per-pistole-multiple-italiano)


<a id="configurazione-emettitori-ir-italiano"></a>

## Configurazione Emettitori IR

Gli emettitori IR possono essere disposti in due modi:

 - **Layout Square / rettangolare:** due LED in alto e due in basso sullo schermo, allineati su due colonne. La disposizione consigliata usa due coppie centrate sui bordi superiore e inferiore per formare un rettangolo verticale (base minore dell'altezza), come illustrato dall'assistente di allineamento. È supportato anche un rettangolo più largo con i quattro LED agli angoli dello schermo. Evita un quadrato perfetto.
 - **Layout Diamond / a diamante:** un LED al centro di ciascuno dei quattro lati dello schermo (alto, basso, sinistra e destra), non agli angoli.

**Spostando gli emettitori Square agli angoli dello schermo:** mantieni **Square** selezionato nel profilo ed esegui una **nuova calibrazione**, poi salva. Non occorre scegliere una variante verticale/orizzontale separata: il firmware ricava questa distinzione dai dati di calibrazione. Questa gestione automatica vale all'interno di Square; non sostituisce la scelta fra Square e Diamond.

Usa **emettitori IR da 940 nm per DFRobot/Wii** e **da 850 nm per PAJ7025R2/R3**. Abbina gli emettitori alla telecamera: aumentare la sensibilità non compensa una lunghezza d’onda o un posizionamento inadatti.

Con una telecamera DFRobot/Wii e un piccolo monitor per PC, puoi usare 2 barre sensore Wii; una sopra lo schermo e una sotto. Tuttavia, se giochi su una TV, dovresti prendere in considerazione la costruzione o l'acquisto di un set di LED IR neri ad alta potenza e disporli come barre sensore (più grandi) nella parte superiore e inferiore del display.

La WebApp OpenFIRE ESP32 dispone di un assistente di allineamento che può aiutarti ad allineare gli emettitori al display (selezionando *Aiuto → Apri Assistente allineamento emettitori IR*, oppure il pulsante **Allineamento Sensore** nella barra dei menu).

<table>
  <tr>
    <td valign="middle" width="33%">
      <a href="assets/lightgun/docs/img/IR_Emitter_app_001.png">
        <img src="assets/lightgun/docs/img/IR_Emitter_app_001.png">
      </a>
    </td>
    <td valign="middle" width="33%">
      <a href="assets/lightgun/docs/img/IR_Emitter_app_002.png">
        <img src="assets/lightgun/docs/img/IR_Emitter_app_002.png">
      </a>
    </td>
    <td valign="middle" width="33%">
      <a href="assets/lightgun/docs/img/IR_Emitter_monitor.jpeg">
        <img src="assets/lightgun/docs/img/IR_Emitter_monitor.jpeg">
      </a>
    </td>
  </tr>
</table>

<a id="configurazione-della-scheda-italiano"></a>

## Configurazione della Scheda

Lo strumento ufficiale di configurazione per OpenFIRE ESP32 7.0.0 è la **WebApp OpenFIRE ESP32**. Permette di configurare pin, pulsanti, telecamera, profili di calibrazione e force feedback, e di eseguire i test degli ingressi e dei punti IR. La WebApp online richiede un browser con Web Serial, come Chrome o Edge su computer; con altri browser (ad esempio Firefox, Safari o i browser dei telefoni) usa la [WebApp offline](#configurazione-con-la-webapp) contenuta nella pistola, che non richiede Web Serial e funziona con i browser attuali, anche da telefono.

Se preferisci un programma da installare, o il tuo browser è così vecchio da non aprire nessuna delle due WebApp, un'App desktop compatibile, derivata dall'App del progetto OpenFIRE originale, si può scaricare dalla [pagina Tools](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-Tools/?lang=it), raggiungibile anche dal [portale del progetto](https://alessandro-satanassi.github.io/OpenFIRE-ESP32/?lang=it); non dipende dal browser, ma richiede comunque un sistema operativo supportato dall'App. Usa la sezione **OpenFIRE App CUSTOM per firmware ESP32 7.x**: le altre build dell'App presenti in quella pagina, comprese quelle del progetto originale, usano il precedente protocollo di configurazione e non sono compatibili.

Collegando l'App, la pistola entra nello stato *Docked* di configurazione. Salva le modifiche e attendi la conferma prima di disconnettere o spegnere. Se un'operazione fallisce, segui le indicazioni di recupero mostrate e verifica le impostazioni dopo la riconnessione: un salvataggio non confermato non va considerato riuscito.

<a id="configurazione-con-la-webapp"></a>

### Configurazione con la WebApp

**Online, da computer:**

1. Avvia la lightgun normalmente, senza tenere premute combinazioni all'accensione. Collega la sua porta USB OTG con un cavo dati, oppure collega il dongle wireless associato.
2. Apri la [WebApp](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebApp/) con un browser che supporta Web Serial, come Chrome o Edge su computer.
3. Collegati e autorizza la porta seriale della lightgun (oppure quella del dongle associato). Il launcher identifica il firmware e apre la WebApp pubblicata per quella versione.
4. Configura, calibra e prova la pistola. Salva prima di disconnetterti. Chiudi altre pagine di configurazione e programmi seriali che potrebbero utilizzare lo stesso dispositivo.

**Offline, con la WebApp contenuta nella lightgun:**

Avvia tenendo premuto **B per circa 2 secondi**, come spiegato sotto. Non servono Internet né un'App di configurazione da scaricare.

- **Wi-Fi, anche da cellulare:** collegati a **OpenFIRE_Config**. Se compare la pagina di benvenuto, accetta di utilizzare la rete anche senza Internet (su alcuni Android: la voce del menu per utilizzare la rete così com'è). Poi apri il **browser normale**, non la finestra di benvenuto, e digita **http://openfire.local/** oppure **http://192.168.4.1/**. Se il nome non viene risolto, usa l'indirizzo IP. La pagina di benvenuto è volutamente semplice perché alcuni telefoni usano un browser captive portal limitato.
- **Rete USB OTG:** su un computer il cui sistema operativo supporta USB NCM, collega direttamente la lightgun e apri **http://192.168.7.1/**. Possono funzionare anche **http://openfire** o **http://openfire.local/**, secondo la risoluzione dei nomi disponibile. Per questo collegamento non serve il Wi-Fi.
- **Pistola wireless:** se alimentata a batteria, mantieni il dongle collegato e associato: trasporta gli ingressi di gioco mentre il telefono/computer accede alla rete Wi-Fi della pistola. La porta seriale del dongle rimane disponibile.
- **Limite USB:** in questa modalità speciale la rete USB della lightgun sostituisce la sua porta seriale. Il puntamento HID continua a funzionare, ma il collegamento seriale USB della pistola, la configurazione online Web Serial e gli strumenti seriali come MAMEHOOKER non sono disponibili fino al riavvio normale.

Usa una sola pagina di configurazione alla volta. Al termine salva, disconnetti l'App e **riavvia senza tenere premuti pulsanti** per tornare al funzionamento normale.

<a id="modalita-speciali-allavvio"></a>

### Modalità speciali all'avvio

Premi i pulsanti della lightgun **prima di accendere o riavviare** e mantienili premuti per circa **2 secondi**, finché parte la modalità richiesta. Queste scorciatoie richiedono una lightgun su cui sia già presente il firmware 7.0.0 e pulsanti correttamente mappati e funzionanti.

| Pulsanti tenuti premuti all'avvio | Risultato |
| --- | --- |
| Nessuno | Funzionamento normale. |
| **Grilletto + A** | Modalità aggiornamento firmware; sull'OLED, se presente, compare **Ready for firmware update**. Collega la porta USB OTG della lightgun stessa e usa il [Web Flasher](https://alessandro-satanassi.github.io/OpenFIRE-ESP32-WebFlasher/). |
| **B** | Avvia la WebApp offline integrata tramite Wi-Fi e, con il cavo USB, tramite USB NCM. Sull'OLED la barra superiore ha i colori invertiti e mostra un ingranaggio. |

L'aggiornamento firmware ha la precedenza se vengono tenute premute entrambe le combinazioni. **A/B sono i pulsanti mappati della lightgun, non il pulsante fisico BOOT della scheda.** Su una scheda vuota, con un firmware precedente o quando le scorciatoie non funzionano, usa invece la procedura BOOT/RESET della scheda. Su una lightgun che esegue normalmente la 7.0.0, il Web Flasher può anche portarla da solo in modalità flashing, e la WebApp può fare lo stesso con **Riavvia il microcontrollore in modalità aggiornamento firmware** nella scheda *Gun Tests*. Dopo questo riavvio software la porta seriale cambia: riavvia l'installazione e seleziona la nuova porta. Non si può installare il firmware attraverso il dongle wireless o la pagina di configurazione Wi-Fi.

Per l'installazione scegli l'immagine corrispondente alla **scheda e alla variante flash/PSRAM**, non alla telecamera. Aggiornamento normale e installazione pulita usano la stessa immagine; l'installazione pulita elimina tutte le impostazioni e calibrazioni. Passando dalla 6.2.1 alla 7.0.0 è consigliata un'installazione pulita: annota prima le impostazioni esistenti, poi configura e calibra nuovamente.

### Telecamera, display e impostazioni di avvio

- **Telecamera:** in **Impostazioni Gun → Modello TELECAMERA**, scegli **DFRobot SEN0158 / Wii**, **PAJ7025R2** o **PAJ7025R3** secondo l'hardware installato (abilita **Sblocca modifica TELECAMERA** se i controlli sono bloccati). Imposta anche i pin di comunicazione nel **Layout Scheda**: SDA/SCL per I2C, oppure RX (MISO), TX (MOSI), SCK e CSn per SPI. Sono collegamenti di segnale, oltre ad alimentazione e massa. Salva per applicare la selezione; ricalibra dopo aver cambiato telecamera, lente o posizione degli emettitori. La lente più ampia della R3 aiuta a distanze ridotte, ma non garantisce maggiore precisione o portata. Dopo un'installazione pulita la telecamera selezionata è **DFRobot SEN0158 / Wii**: con una PAJ7025R2 o R3, selezionala e imposta i suoi pin SPI prima di calibrare, altrimenti la WebApp può segnalare **Errore dispositivo: Fotocamera non disponibile!**
- **Display OLED:** il display è disabilitato in modo predefinito. Attiva **Abilita Display OLED (SSD1306 128x64)** in **Impostazioni Gun → Periferiche I2C** e, nel **Layout Scheda**, assegna **SDA periferiche** e **SCL periferiche** ai pin a cui è collegato il display; poi salva e riavvia. Se il display resta spento, prova **Usa Indirizzo Dispositivo Alternativo**.
- **Modalità all'avvio:** scegli **Mouse assoluto** (predefinito), **Gamepad (stick destro)** o **Gamepad (stick sinistro)** in **Impostazioni Gun → Input / Output**, poi salva. La scelta vale dal successivo avvio normale; i comandi seriali del gioco possono comunque cambiarla durante l'uso.
- **Pedale wireless** (**Impostazioni Gun → Input / Output**): abilita questa opzione solo se usi l'accessorio, lasciando non assegnati entrambi gli ingressi dei pedali cablati. Altrimenti disabilitala per evitare una ricerca inutile del pedale all'avvio. Un pedale cablato mappato ha la precedenza. Il pedale wireless funziona solo quando la pistola è collegata tramite il dongle; con la pistola collegata al computer via cavo USB, usa un pedale cablato.

<a id="prima-configurazione-italiano"></a>

## Prima Configurazione
Dopo l'installazione su una scheda nuova, o dopo un'installazione pulita, la pistola non ha ancora una calibrazione. Resta in attesa della prima calibrazione e non muove il puntatore; il LED RGB della scheda, se presente, lampeggia di arancione.

1. Collega la pistola alla WebApp. Se usi pin personalizzati, assegna almeno il *Grilletto* e il *Pulsante A* nel *Layout Scheda*; scegli la telecamera e prova i pulsanti nella scheda *Gun Tests*, poi salva.
2. Avvia la calibrazione con uno dei pulsanti *Calibra profilo* nella scheda *Profili di calibrazione*, oppure premi il grilletto per la calibrazione autonoma (vedi [Come Calibrare](#come-calibrare-italiano)).
3. Salva la calibrazione.

Se la telecamera non è disponibile (ad esempio perché è selezionato il modello sbagliato), premendo il grilletto la calibrazione non parte: correggi prima le impostazioni della telecamera nella WebApp.

<a id="manuale-operativo-italiano"></a>

## Manuale Operativo
Per impostazione predefinita, la lightgun funziona come un mouse a posizionamento assoluto (come un pennino per tablet!) finché non viene premuto il pulsante/combinazione per entrare in modalità pausa. Si può scegliere un’uscita diversa salvando l’impostazione **Modalità all’avvio**. In alternativa, si può istruire la pistola a inviare output tramite il suo corrispondente dispositivo HID Gamepad utilizzando un programma di distribuzione di feedback seriale come MAMEHOOKER - vedi la sezione [Modalità Serial Handoff](#modalità-serial-handoff-mame-hooker-italiano) per maggiori informazioni.

**Come il computer vede la pistola:** la lightgun, o il suo dongle, viene riconosciuta come normali dispositivi USB (un mouse a posizionamento assoluto, una tastiera e un gamepad): non servono driver e giochi ed emulatori possono usarla come un qualsiasi mouse o controller. Per far seguire a solenoide, rumble, LED e contatori dell'OLED ciò che accade nel gioco serve anche un programma di force feedback come MAMEHOOKER (vedi [Modalità Serial Handoff](#modalità-serial-handoff-mame-hooker-italiano)); senza, il force feedback reagisce solo al grilletto.

Qualsiasi terminale seriale (Monitor Seriale dell'IDE Arduino, *PuTTY*, *screen*, ecc.) può essere utilizzato per visualizzare le informazioni mentre la pistola è in pausa e durante la calibrazione autonoma.

Nota che i pulsanti in modalità pausa (e la combinazione per entrare in modalità pausa) si attivano quando viene rilasciato *l'ultimo pulsante* della combinazione. Questo sistema viene utilizzato per rilevare e differenziare le combinazioni di tasti dalla singola pressione.

* Nota: Al suo picco, la posizione del mouse si aggiorna a 209Hz (sia via cavo USB che via wireless), o all'incirca ogni ~4.8ms, risultando estremamente reattiva.

<a id="modalità-di-funzionamento-italiano"></a>

### Modalità di Funzionamento
La pistola ha le seguenti modalità operative:
1. **Normal** - La posizione del mouse si aggiorna a ogni frame ricevuto dalla telecamera di posizionamento IR (nessuna mediazione).
2. **Averaging** - La posizione è calcolata tramite una media mobile su 2 frame (posizione attuale + precedente).
3. **Averaging2** - La posizione è calcolata tramite una media ponderata del frame attuale e dei 2 frame precedenti.
4. **Processing** - Modalità di test da utilizzare con la WebApp (non è possibile assegnare questa modalità a un profilo).

Le modalità *Averaging* sono sottili ma riducono un po' il jitter (tremolio) del movimento senza aggiungere lag percettibile.

> Il porting di OpenFIRE per ESP32 aggiunge in automatico algoritmi avanzati anti jitter (tremolio), quindi si consiglia di impostare la modalità **Normal**.

<a id="pulsanti-predefiniti-italiano"></a>

### Pulsanti Predefiniti
- **Grilletto (Trigger):** Tasto sinistro del mouse
- **A:** Tasto destro del mouse (In modalità "low buttons", agisce da Start se premuto puntando fuori dallo schermo)
- **B:** Tasto centrale del mouse (In modalità "low buttons", agisce da Select se premuto puntando fuori dallo schermo)
- **C/Reload:** Tasto mouse 4 / Pulsante laterale 1 / Indietro
- **Pump Action (Ricarica a pompa, es. Cabela's):** Tasto destro del mouse
- **Start:** Tasto 1 della tastiera
- **Select:** Tasto 5 della tastiera
- **Su/Giù/Sinistra/Destra:** Frecce direzionali della tastiera
- **Pedale Principale:** Tasto mouse 4 / Pulsante laterale 1 / Indietro
- **Pedale Secondario (Alt):** Tasto mouse 5 / Pulsante laterale 2 / Avanti
- **C + Start:** Tasto Esc della tastiera

La **Modalità pulsanti 'fuori schermo'** (**Impostazioni Gun → Input / Output**; in inglese *Low Buttons Mode*) è pensata per pistole con pochi pulsanti: quando è attiva, A e B premuti puntando fuori dallo schermo funzionano come Start e Select.

Si può entrare in modalità Pausa premendo **C + Select** (impostazione predefinita), premendo il tasto **Home** (se presente nel layout dei pin), oppure **tenendo premuto il grilletto insieme al pulsante A senza alcun punto IR in vista** se l'opzione *hold-to-pause* è abilitata - in quest'ultimo caso si consiglia di puntare la pistola verso il pavimento.

**Quale modalità di pausa è attiva?** In modo predefinito la pistola usa la modalità di pausa **Hotkey**: una volta in pausa, ogni pulsante o combinazione elencata sotto esegue direttamente la sua funzione. Per usare invece il **Menu di Pausa Semplificato** (un elenco di opzioni da scorrere con i pulsanti, più comodo con un display OLED), attiva **Menu pausa semplice** in **Impostazioni Gun → UI e UX**. Per entrare in pausa tenendo premuti Grilletto + A serve **Abilita pausa con pressione prolungata** nello stesso gruppo, dove si imposta anche il tempo di pressione. Salva dopo aver cambiato queste opzioni.

<a id="pulsanti-predefiniti-in-modalità-pausa-hotkey-italiano"></a>

### Pulsanti Predefiniti in Modalità Pausa (Hotkey)
- **A, B, Start, Select:** Seleziona un profilo.
- **Start + A:** Modalità pistola Normal (Averaging disabilitato).
- **Start + B:** Modalità pistola Normal con Averaging, passa da una modalità di media all'altra (usa il monitor seriale per vedere l'impostazione).
- **B + Giù:** Diminuisci la sensibilità della telecamera IR (usa il monitor seriale per vedere l'impostazione).
- **B + Su:** Aumenta la sensibilità della telecamera IR (usa il monitor seriale per vedere l'impostazione).
- **C/Reload:** Esci dalla modalità pausa.
- **Sinistra:** Attiva/Disattiva Rumble *(se non viene rilevato alcuno switch fisico per il rumble)*.
- **Destra:** Attiva/Disattiva Solenoide *(se non viene rilevato alcuno switch fisico per il solenoide)*.
- **Grilletto:** Inizia la calibrazione.
- **Start + Select:** Salva le impostazioni nello spazio di archiviazione flash non volatile.

<a id="controlli-per-il-menu-di-pausa-semplificato-italiano"></a>

#### Controlli per il Menu di Pausa Semplificato
- **A o Su:** Muovi il cursore Su
- **B o Giù:** Muovi il cursore Giù
- **Grilletto:** Seleziona l'opzione
- **C:** Esci dal menu di pausa
  - *Tenendo premuto A o B per metà della durata del tempo di hold-to-pause (circa ~2 secondi di default) si uscirà anche dal menu di pausa semplice.*
  
Le opzioni disponibili nel menu di pausa semplificato sono le seguenti (dalla prima all'ultima, per poi ricominciare):
* Calibra il profilo corrente (sempre la prima opzione iniziale)
* Cambia profilo (sottomenu)
  * Scegli tra i profili 1-4 usando i pulsanti di navigazione/grilletto per selezionare, o premi C per tornare indietro.
* Salva le impostazioni nella memoria non volatile
* Attiva/Disattiva Rumble *(quando abilitato e senza switch fisico)*
* Attiva/Disattiva Solenoide *(quando abilitato e senza switch fisico)*
* Invia segnale del tasto Esc al PC

<a id="come-calibrare-italiano"></a>

### Come Calibrare
*Queste istruzioni si applicano al processo di calibrazione integrato e autonomo della pistola; le schermate di Calibrazione nella WebApp OpenFIRE ESP32 hanno una procedura simile con maggiori informazioni a schermo per guidare l'utente.*

**Prima di iniziare:** posizionati centralmente di fronte allo schermo, tieni la pistola senza ruotarla attorno alla canna e mira con cura ogni bersaglio. Nella WebApp e nell'App desktop questo promemoria resta sopra le istruzioni inferiori per tutta la calibrazione, compresa la verifica finale del puntamento.

1. Seleziona il profilo da calibrare (tramite A/B/Start/Select nella modalità Hotkey Pause, o selezionandolo nel Menu Pausa Semplificato) e premi il grilletto per iniziare la calibrazione. In alternativa, puoi avviarla dalla WebApp (scheda *Profili di calibrazione*, pulsanti *Calibra profilo*).
2. Mira al centro dello schermo e premi il grilletto mantenendo una mira stabile.
3. Il cursore si sposterà sui quattro bordi dello schermo: in alto, in basso, a sinistra e a destra. Su ogni bordo descrive un piccolo cerchio tangente al bordo. Spara nel punto in cui il cerchio tocca il bordo dello schermo, **non al centro di quel cerchio**.
4. Quando il cursore torna al centro dello schermo, mira al centro del piccolo cerchio e spara per terminare la calibrazione.
5. Il nuovo profilo di calibrazione verrà applicato e potrai testare il tracciamento. Un buon indicatore di una calibrazione corretta è il mantenimento di una precisione il più vicino possibile alla linea di vista (line-of-sight) quando si mira ai bordi e agli angoli dello schermo.
   - Se la calibrazione è buona, premi il grilletto per confermare.
   - Se desideri ricominciare la calibrazione, premi il pulsante A o B nella schermata di verifica per ripartire dal punto centrale (Passo 2).
   - La calibrazione può essere annullata del tutto premendo C/Reload in qualsiasi momento, o i pulsanti A/B in qualsiasi momento prima della verifica finale (durante la prima calibrazione dopo un'installazione pulita, questi pulsanti non annullano la procedura; dalla WebApp o dall'App desktop puoi comunque annullarla chiudendo la finestra di calibrazione).

**Cursore in movimento nella calibrazione dalla lightgun.** Di default, il puntatore del mouse descrive continuamente un piccolo cerchio mentre attende ogni tiro. Al centro dello schermo, mira al centro del cerchio; sui quattro bordi, mira al punto di contatto del cerchio con il bordo. L'animazione si interrompe durante lo spostamento verso il bersaglio successivo e nella verifica finale del puntamento. Non cambia i calcoli di calibrazione né l'interfaccia di calibrazione nella WebApp o nell'App desktop.

**Guida alla calibrazione sul display OLED.** Se è installato e abilitato un display SSD1306, la barra di stato superiore resta visibile e lo spazio sottostante guida la calibrazione. Le istruzioni sul display sono sempre in inglese.

- **Dove mirare:** una TV stilizzata e un mirino indicano la posizione del bersaglio sul monitor, non il puntamento attuale della pistola. L'avanzamento va da **1/6** a **6/6**, nell'ordine: `CENTER`, `TOP`, `BOTTOM`, `LEFT`, `RIGHT`, `CENTER` (centro, alto, basso, sinistra, destra, centro finale). `SHOOT` indica di sparare al bersaglio.
- **Verifica finale:** dopo il sesto bersaglio, `CHECK AIM` invita a verificare il puntamento sul monitor. `TRIGGER: CONFIRM` indica di premere il grilletto per confermare; `A/B: REPEAT` indica di premere A o B per ripetere la calibrazione.
- **Punti IR:** i punti bianchi restano visibili sopra le istruzioni durante la calibrazione e la verifica. Mostrano sia le posizioni degli emettitori rilevati sia quelle ricostruite, senza distinguerle: quattro punti non significano necessariamente che la telecamera veda realmente tutti e quattro gli emettitori.

Sono solo aiuti visivi: la sequenza di calibrazione, i pulsanti e la procedura di salvataggio descritti in questa guida restano invariati.

**Calibrazione dalla WebApp o dall'App desktop.** Con il firmware 7.0.0 la finestra di calibrazione avviata dalla WebApp (o dall'App desktop compatibile) controlla anche gli emettitori IR prima di ogni tiro sui bersagli:
- **Colore del mirino:** rosso quando la telecamera non vede tutti e quattro gli emettitori; altrimenti segue la luminosità dell'emettitore più debole su una scala continua, dal rosso all'arancione, poi a un giallo-verde chiaro fino al verde pieno, senza salti.
- **Mirino evidenziato:** un cerchio esterno tratteggiato sottile ruota lentamente con lo stesso colore dinamico del mirino, senza pulsazioni o variazioni di luminosità. Il mirino originale resta fermo e mantiene dimensione e posizione, anche ai bordi dello schermo. Il cerchio esterno colorato non compare durante la verifica del puntamento e resta fermo nella WebApp se il sistema chiede animazioni ridotte.
- **Avanzamento:** sei pallini sopra il titolo del passo rappresentano i bersagli: centro, alto, basso, sinistra, destra, centro finale. Quelli completati sono pieni e grigi, quello corrente è verde e gli altri hanno il contorno grigio. Questo verde indica l’avanzamento, non la qualità IR. I titoli vanno da «Calibrazione: passo 1 di 6» a «Calibrazione: passo 6 di 6», includendo il tiro iniziale al centro; tutti e sei i pallini sono pieni durante «Verifica del puntamento:».
- **Tiro accettato:** un cerchio bianco intero e fermo produce un breve flash intorno al bersaglio appena acquisito (circa 120 ms). Il mirino resta lì fino alla fine del flash, poi si sposta sul bersaglio successivo. Anche il centro finale riceve questa conferma prima che il mirino segua il cursore nella verifica del puntamento. I pallini di avanzamento non lampeggiano. Con animazioni ridotte, la WebApp mostra il cerchio bianco senza sfumarlo, per la stessa durata. Tiri rifiutati e reset non lo attivano. Conferma l’acquisizione del bersaglio, non il salvataggio della calibrazione: verifica la mira, conferma con il grilletto e poi salva le impostazioni come descritto sotto.
- **Riquadro degli emettitori:** un quadrato con angoli arrotondati in basso a destra, con la scritta «LED IR» al centro, che mostra i quattro emettitori nella loro disposizione (Square o Diamond). Dimensione e riempimento di ogni cerchio seguono la telecamera come nel [test IR](#modalità-di-test-italiano); ogni emettitore visto ha la stessa scala di colori del mirino, secondo la propria luminosità, e il mirino segue il più debole. Un emettitore non visto è un cerchio tratteggiato rosso con una X rossa.
- **Tiri rifiutati:** un tiro sui bersagli (centro, i quattro bordi e il centro finale) viene rifiutato solo quando la telecamera non vede tutti e quattro gli emettitori (mirino rosso). In quel caso la calibrazione non va avanti e la finestra spiega il motivo: controlla gli emettitori, la distanza e la [sensibilità della telecamera](#sensibilità-della-telecamera-ir-italiano), poi spara di nuovo. La conferma finale nella fase di verifica non viene controllata. Un emettitore debole (mirino arancione) non blocca la calibrazione, ma il risultato più affidabile si ottiene con il mirino verde.

La **legenda in basso a sinistra**, visibile per tutta la procedura compresa la verifica del puntamento, spiega l'intensità del segnale IR (Debole → Forte), la dimensione del punto IR (Piccolo → Grande) e il cerchio rosso tratteggiato con una X (IR non rilevato). Il colore del mirino indica l'emettitore con il segnale più debole; per acquisire ogni bersaglio devono essere rilevati tutti e quattro gli emettitori. La legenda usa un carattere normale e non cambia il funzionamento della calibrazione.

La calibrazione avviata dalla pistola stessa (modalità pausa) funziona come prima, senza questi controlli.

<p align="center">
  <img src="assets/lightgun/docs/img/webapp_calibration_ir.png" alt="Calibrazione nella WebApp: mirino rosso, riquadro con i quattro emettitori di cui uno non visto e il messaggio di tiro rifiutato perché la telecamera non vede tutti e quattro gli emettitori IR" width="70%">
</p>

Ricordati di **salvare la calibrazione** e il profilo corrente subito dopo, salvando dalla WebApp, premendo *Start+Select* nella modalità Hotkey Pause, o scegliendo la terza opzione "Save Settings" nel Menu di Pausa Semplificato.

<a id="sensibilità-della-telecamera-ir-italiano"></a>

### Sensibilità della Telecamera IR
La sensibilità della telecamera IR può essere regolata. Si consiglia di impostarla il più in alto possibile. Se la sensibilità IR è troppo bassa, la precisione del puntatore ne risentirà. Tuttavia, una sensibilità troppo elevata potrebbe far sì che la telecamera rilevi riflessi indesiderati, causando salti improvvisi del puntatore. È impossibile sapere a priori quale impostazione funzionerà meglio, poiché dipende dalle specifiche del tuo setup (luminosità degli emettitori IR, distanza, lente della telecamera ed eventuali superfici lucide che causano riflessi).

Un segno che la sensibilità IR è **troppo bassa** si verifica quando il puntatore si muove in modo "scattoso" e poco fluido, come se avesse una bassa risoluzione. Se noti questo problema nonostante la sensibilità sia impostata al massimo, è probabile che i tuoi emettitori IR non siano abbastanza luminosi.

Un segno che la sensibilità IR è **troppo alta** si verifica quando il puntatore salta in modo irregolare ed erratico. Se ciò accade solo mentre miri a determinate aree dello schermo, è un chiaro indicatore che la telecamera sta rilevando un riflesso. Se la sensibilità è al massimo, riducila su alto o minimo. Ovviamente, la soluzione migliore rimane l'eliminazione della superficie riflettente. Il test IR della WebApp (vedi [Modalità di Test](#modalità-di-test-italiano)) può aiutare a diagnosticare questo problema: mostra i punti IR visti dalla telecamera, indicando anche quanto è grande e luminoso ciascuno.

<a id="profili-italiano"></a>

### Profili
Le build principali di OpenFIRE sono configurate con 4 profili di calibrazione disponibili. Ogni profilo ha i propri dati di calibrazione, la modalità operativa (run mode) e le impostazioni di sensibilità della telecamera IR. Ogni profilo può essere richiamato dalla modalità pausa premendo il pulsante associato (A/B/Start/Select) o selezionandolo dal sottomenu dei profili nel menu di pausa semplificato. Nella WebApp la scheda **Profili di calibrazione** mostra e modifica le impostazioni di ogni profilo, comprese **Sensibilità** e **Modalità**: è il modo più semplice per controllarle, perché in modalità pausa vengono indicate solo su un monitor seriale. Salva dopo averle cambiate.

<a id="interruttori-software-toggle-italiano"></a>

### Interruttori Software (Toggle)
Le funzioni hardware possono essere attivate o disattivate in tempo reale, anche se non hai cablato degli interruttori fisici dedicati!

Mentre sei in modalità pausa, i controlli toggle sono i seguenti (il colore indica come si illumina il LED integrato sulla scheda):
- **D-Pad Sinistra: Rumble Toggle** (Salmone) - Abilita/disabilita la funzione rumble (vibrazione). Quando abilitato, il motore si attiverà per un breve periodo come conferma.
- **D-Pad Destra: Solenoid Toggle** (Giallo) - Abilita/disabilita il force feedback del solenoide. Quando abilitato, il solenoide scatterà per un breve periodo come conferma.

Queste operazioni possono essere eseguite anche dalle rispettive opzioni nel Menu di Pausa Semplificato. Lo stato corrente di queste impostazioni viene salvato nella memoria flash al momento del salvataggio manuale e ricaricato all'avvio.

<a id="salvataggio-delle-impostazioni-nella-flash-italiano"></a>

#### Salvataggio delle Impostazioni nella Flash
I dati di calibrazione, le impostazioni dei profili e le opzioni estese della pistola (come la mappatura personalizzata dei pin e l'intensità del rumble) possono essere salvati nella memoria non volatile premendo **Start + Select** nella modalità Hotkey Pause (oppure usando Save Settings nel Menu di Pausa Semplificato), o salvando e ricevendo conferma nella WebApp. Il profilo di calibrazione attualmente selezionato al momento del salvataggio viene impostato come predefinito per le successive accensioni. Le impostazioni generali della pistola (mappatura pin, force feedback, ecc.) si applicano a *tutti i profili*. Nella WebApp e nell'App desktop il pulsante **Salva e invia impostazioni** pulsa finché ci sono modifiche non salvate, per ricordare di salvare.

<a id="modalità-di-test-italiano"></a>

#### Modalità di Test
La Modalità di Test mostra i punti IR così come li vede la telecamera. Aprila dalla scheda *Gun Tests* della WebApp con **Apri Tester telecamera IR...**. È estremamente utile per allineare la telecamera durante la costruzione della lightgun, per verificare che tracci correttamente tutti e 4 i punti e per individuare eventuali riflessi. La validità della forma dei punti di test (un rettangolo nel layout Square, un diamante nel layout Diamond) dipende dal profilo attualmente in uso e dalla sua impostazione del layout IR. Salva le modifiche al layout IR o alla sensibilità della telecamera prima di aprire il test: il test usa le impostazioni memorizzate nella pistola.

Con il firmware 7.0.0 ogni cerchio degli emettitori mostra anche ciò che la telecamera misura:
- **Dimensione:** segue la grandezza della macchia di luce vista dalla telecamera. Allontanandosi dallo schermo di solito si riduce solo di poco, perché la grandezza della macchia dipende soprattutto dalla luminosità del LED e dall'ottica della telecamera.
- **Riempimento:** più intenso al centro (luminosità di picco della macchia) e sfumato verso il bordo (luminosità media). Un cerchio pieno indica un LED luminoso e ben rilevato; un cerchio quasi vuoto indica un LED debole, vicino al limite di rilevamento.
- **Cerchio tratteggiato con una X rossa:** quell'emettitore non è visto dalla telecamera; la sua posizione è solo stimata.

Il mirino grigio indica dove sta puntando la pistola e il cerchio rosso il centro dei quattro emettitori. La legenda in basso a sinistra spiega i simboli, la luminosità e la dimensione dei punti IR; il layout utilizzato dal test (Square o Diamond) è sottolineato. Verde e ciano indicano la posizione degli emettitori, non la qualità del segnale. Con la telecamera DFRobot/Wii dimensione e luminosità arrivano dal formato dati completo della telecamera e sono convertite sulla stessa scala. Con firmware precedenti vengono mostrati i cerchi classici degli emettitori.

<p align="center">
  <img src="assets/lightgun/docs/img/webapp_ir_test.png" alt="Test della telecamera IR nella WebApp: tre emettitori visti, con cerchi di dimensione e luminosità diverse, e un emettitore non visto, segnato con una X rossa" width="70%">
</p>

<a id="problemi-comuni-italiano"></a>

## Problemi Comuni

- **Dopo l'installazione la pistola non fa nulla e il puntatore non si muove:** una pistola nuova o appena installata da zero attende la prima calibrazione (il LED RGB della scheda, se presente, lampeggia di arancione). Premi il grilletto per calibrare, oppure calibra dalla WebApp; vedi [Prima Configurazione](#prima-configurazione-italiano).
- **La WebApp non trova la porta della pistola:** usa un cavo USB **dati** (alcuni cavi servono solo per la ricarica) e un browser da computer con Web Serial, come Chrome o Edge. Con i browser senza Web Serial (ad esempio Firefox, Safari o i browser dei telefoni) puoi usare la [WebApp offline](#configurazione-con-la-webapp) contenuta nella pistola; per un browser così vecchio da non aprire nessuna delle due, vedi l'App desktop in [Configurazione della Scheda](#configurazione-della-scheda-italiano). Sulle schede con due connettori USB usa quello collegato all'USB nativa dell'ESP32-S3 (OTG): sulla DevKitC-1, guardandola dall'alto con i connettori rivolti in avanti, è quello a destra, davanti al LED NeoPixel integrato (l'immagine della scheda nella sezione **Layout Scheda** della WebApp lo indica come **USB OTG**). Chiudi le altre pagine della WebApp, i monitor seriali e MAMEHOOKER, che possono tenere occupata la porta. Se la pistola è stata avviata tenendo premuto **B**, la sua porta seriale è sostituita dalla rete della WebApp offline: riavvia senza tenere premuti pulsanti.
- **Messaggio della WebApp "Errore dispositivo: Fotocamera non disponibile!":** dopo un'installazione pulita il modello di telecamera è **DFRobot SEN0158 / Wii**. Con una PAJ7025R2 o R3, selezionala in **Impostazioni Gun → Modello TELECAMERA**, imposta i suoi pin SPI nel **Layout Scheda**, poi salva e riavvia. Altrimenti controlla l'alimentazione della telecamera e che i suoi fili non siano invertiti o assegnati ad altre funzioni.
- **Nessun punto IR nel test, o ne manca qualcuno:** controlla che gli emettitori siano accesi e adatti alla telecamera (940 nm per DFRobot/Wii, 850 nm per PAJ7025R2/R3), che la telecamera veda tutta la disposizione degli emettitori e che la sensibilità della telecamera non sia troppo bassa. Salva la sensibilità prima di aprire il test.
- **La calibrazione non passa al bersaglio successivo:** in una calibrazione avviata dalla WebApp o dall'App desktop un tiro sui bersagli viene rifiutato finché la telecamera non vede tutti e quattro gli emettitori (mirino rosso). Guarda il riquadro degli emettitori in basso a destra: un emettitore segnato con una X rossa deve tornare nel campo visivo della telecamera (allontanati se ne esce ai bordi dello schermo); controlla anche l'emettitore, la distanza e la [sensibilità della telecamera](#sensibilità-della-telecamera-ir-italiano). Un emettitore mostrato in arancione è debole: il tiro viene accettato, ma migliorarlo rende la mira più stabile. Vedi [Come Calibrare](#come-calibrare-italiano).
- **Il puntatore salta o trema:** di solito è un riflesso o un'altra sorgente di luce (finestra, lampada, superficie lucida) vista come un punto IR in più. Cercalo nel [test IR](#modalità-di-test-italiano), eliminalo o coprilo, oppure riduci la [sensibilità della telecamera](#sensibilità-della-telecamera-ir-italiano). Ripeti la calibrazione dopo aver spostato gli emettitori.
- **La pistola non si associa al dongle:** inserisci prima il dongle e attendi circa 15 secondi, poi accendi la pistola senza collegarla al computer via USB (con l'USB funziona via cavo). Dopo aver scollegato o riavviato il dongle, riavvia anche la pistola. Usa un dongle per ogni pistola e firmware della stessa release per lightgun e dongle ([guida dongle](Dongle_IT)).
- **Il pedale wireless non viene trovato:** funziona solo con una pistola collegata tramite il dongle. Abilita **Pedale wireless**, lascia non assegnati entrambi gli ingressi dei pedali cablati e salva; accendi il pedale prima della pistola. Dopo aver riavviato il pedale, riavvia anche la pistola.
- **Il display OLED resta spento:** il display è disabilitato in modo predefinito; abilitalo come spiegato in [Telecamera, display e impostazioni di avvio](#telecamera-display-e-impostazioni-di-avvio).
- **La temperatura letta è troppo alta** (ad esempio circa 90 °C a temperatura ambiente): collega il TMP36 alla scheda con un proprio filo di massa, non condiviso con la telecamera ([consiglio di cablaggio](Lightgun_IT#moduli-opzionali)).
- **Il collegamento wireless si interrompe o ha poca portata:** lascia libera una piccola area intorno all'antenna della scheda della pistola, senza fili sopra o a ridosso e senza parti metalliche che la coprano ([consiglio sull'antenna](Lightgun_IT#componenti-obbligatori-essenziali)); lo stesso vale per un dongle o un pedale autocostruiti. Usa inoltre fili di alimentazione del solenoide di almeno 24 AWG, perché fili sottili possono causare disconnessioni.

Alcuni comportamenti sono limiti del sistema e non guasti: vedi [Limiti noti](#limiti-noti-italiano).

<a id="limiti-noti-italiano"></a>

## Limiti noti

- Il tracciamento affinato vale per il layout Square; il layout Diamond usa il tracciamento originale di OpenFIRE.
- Il gioco senza fili richiede una scheda ESP32-S3; sulle schede RP2040 il firmware funziona solo via cavo USB.
- Si possono usare insieme fino a quattro pistole; ognuna richiede il proprio dongle, e il pedale wireless funziona solo con una pistola collegata tramite il dongle.
- Il firmware si installa dalla porta USB di ciascun dispositivo, non tramite il dongle o la pagina di configurazione Wi-Fi.
- Nella modalità WebApp offline via USB, la porta seriale USB della pistola, e quindi MAMEHOOKER, non è disponibile fino a un riavvio normale.
- Le App di configurazione per firmware precedenti alla 7.0.0, comprese quelle del progetto OpenFIRE originale, non sono compatibili; usa la WebApp o l'App desktop compatibile (vedi [Configurazione della Scheda](#configurazione-della-scheda-italiano)).

<a id="dettagli-tecnici-e-note-varie-italiano"></a>

## Dettagli Tecnici e Note Varie

<a id="modalità-serial-handoff-mame-hooker-italiano"></a>

### Modalità Serial Handoff (Mame Hooker)

Usa l’avvio normale per avere la porta seriale USB della pistola: nella modalità speciale WebApp offline è sostituita dalla rete USB. Disconnetti l’App di configurazione prima di usare la stessa porta con MAMEHOOKER.
La pistola passerà automaticamente il controllo a un'istanza in esecuzione di Mame Hooker (o app similari collegate in seriale) non appena rileverà un codice di avvio compatibile! Se disponibile, il LED integrato sulla scheda e gli eventuali NeoPixel esterni *non statici* diventeranno di colore bianco a media intensità per segnalare l'attivazione della modalità Serial Handoff (salvo modifiche in-game che impongano colori diversi).

Se non hai familiarità con Mame Hooker, **avrai bisogno dei file `.ini` compatibili per ogni gioco che utilizzi** e **la porta COM della pistola dovrebbe essere impostata per corrispondere al numero del giocatore** (COM1 per il P1, COM2 per il P2, ecc.)! L'assegnazione della porta COM può essere fatta su Windows tramite "Gestione dispositivi", o su Linux tramite le impostazioni di registro di Wine nel prefisso in cui avvii il gioco/Mame Hooker. [Consulta la pagina wiki su MAMEHOOKER per maggiori informazioni!](MAMEHOOKER_Documentation_IT) Per gli utenti Linux che desiderano utilizzare la pistola con il force feedback nativo degli emulatori (attualmente MAME, Flycast o i relativi port su RetroArch), si consiglia di provare [QMamehook](https://github.com/SeongGino/QMamehook).

<a id="modifica-dell-id-usb-per-pistole-multiple-italiano"></a>

### Più pistole e multigiocatore
Per giocare con due (o più) lightgun OpenFIRE sullo stesso computer, ogni pistola deve presentarsi con un'identità diversa. Se più dispositivi condividono lo stesso nome e/o ID Prodotto/Venditore (PID/VID, gli **identificatori USB Implementer's Forum (USB-IF)**), le applicazioni che leggono individualmente i singoli mouse, come RetroArch e TeknoParrot, non riescono a distinguerli.

1. Collega alla WebApp una pistola alla volta e apri **Impostazioni Gun → Identificatore TinyUSB**.
2. Scegli il numero del giocatore con i pulsanti **P1**–**P4**: **P1** per la prima pistola, **P2** per la seconda, e così via. Dopo un'installazione pulita ogni pistola è **P1**. Con **Visualizzazione avanzata** puoi invece inserire un ID prodotto e un nome personalizzati.
3. Salva e riavvia la pistola.

Il numero del giocatore cambia anche i tasti Start e Select (P1: 1 e 5, P2: 2 e 6, P3: 3 e 7, P4: 4 e 8; con un ID personalizzato restano quelli di P1), viene mostrato sui display OLED e dai LED del pedale ed è il numero da usare per la porta COM di MAMEHOOKER (COM1 per P1, COM2 per P2, ecc.).

**Gioco senza fili con più pistole:** si possono usare senza fili fino a quattro pistole, ognuna con **il proprio dongle** e, se vuoi, il proprio pedale wireless; ogni dongle si associa a una sola pistola. Non importa a quale dongle si associ una pistola: il dongle assume l'identità della pistola (nome, numero del giocatore e numero di serie USB), quindi il computer vede sempre P1 come P1. L'associazione e la scelta del canale radio sono automatiche, e i dongle possono trovarsi sullo stesso canale o su canali diversi: non c'è nulla da impostare.

Se vuoi, prepara una pistola alla volta: inserisci il primo dongle, attendi circa 15 secondi, accendi la prima pistola e il suo pedale, poi fai lo stesso con la successiva. Così ogni dongle sceglie il canale valutando anche le eventuali interferenze, comprese quelle prodotte dai dongle e dalle pistole già in uso, e ogni pedale wireless si associa alla pistola giusta, perché un pedale si associa alla prima pistola che lo cerca. È un consiglio, non un obbligo.
