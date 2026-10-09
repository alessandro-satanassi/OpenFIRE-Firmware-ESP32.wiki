# Documentazione MAMEHOOKER

> **OpenFIRE ESP32 7.0.0:** questi comandi funzionano esattamente come nell'OpenFIRE originale. Arrivano alla pistola attraverso la sua porta seriale: la porta USB della pistola, oppure quella del suo dongle quando gioca senza fili. La porta può essere usata da un solo programma alla volta, quindi chiudi prima la WebApp. Avvia la pistola normalmente: nella modalità WebApp offline (B premuto all'avvio) la sua porta seriale USB non è disponibile.


*... dal repository originale del progetto [OpenFIRE wiki](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware/wiki/MAMEHOOKER-Documentation):*

### Indice:
 - [Guida all'installazione di MAMEHOOKER](#guida-allinstallazione-di-mamehooker)
 - [Come funziona MAMEHOOKER?](#come-funziona-mamehooker)
 - [Come funzionano i file di configurazione?](#come-funzionano-i-file-di-configurazione)
 - [Aprire, scrivere e chiudere le porte COM](#aprire-scrivere-e-chiudere-le-porte-com)
 - [Comandi seriali della Lightgun](#comandi-seriali-della-lightgun)
 - [Modificatori Pipe e di Stato di MAMEHOOKER](#modificatori-pipe-e-di-stato-di-mamehooker)

## Guida all'installazione di MAMEHOOKER

[MAMEHOOKER](http://dragonking.arcadecontrols.com/static.php?page=aboutmamehooker) è... *complicato,* poiché le funzionalità di force feedback sono tutte controllate da file .ini (qui definiti "file di configurazione") situati in `MAMEHOOKER/ini/MAME`. E piuttosto che mantenere i codici in chiaro un *segreto*, manteniamo qui una documentazione estensiva su tutti i dettagli per ottenere il force feedback controllato dai giochi per i sistemi di lightgun attualmente compatibili — concentrandoci principalmente su OpenFIRE, sebbene gran parte di questo valga ancora per alcuni altri sistemi, a meno che non sia specificato diversamente.

###### ([Link di download diretto per MameHooker 5.1 in caso di problemi](http://dragonking.arcadecontrols.com/files/mamehooker5.1.rar))

### Setup:
* Su Windows, MAMEHOOKER richiede l'esecuzione con i privilegi di Amministratore - altrimenti, riceverai un errore generico riguardante un file DLL.
* Su Linux, MAMEHOOKER richiede un wineprefix con il verbo winetricks `vbrun6` (Visual Basic 6 Runtime). Questo funzionerà solo con i giochi in esecuzione *nello stesso prefix* e, ovviamente, funziona solo con i giochi Windows eseguiti tramite Wine (per quanto ne so, non esiste alcun supporto per gli output in nessun programma o emulatore nativo per Linux... almeno per i due programmi che lo utilizzerebbero, MAME e RetroArch).

Per far "comunicare" MAMEHOOKER con la gun, dovrai assicurarti che la porta COM del microcontrollore sia mappata in relazione al numero del giocatore previsto - quindi se la tua gun deve essere il Giocatore 1, deve essere la COM1, il Giocatore 2 è la COM2, ecc. Mamehooker vedrà solo fino alla COM4, ed è previsto che la tua gun sia assegnata allo slot appropriato.

* **Per impostare una porta COM su Windows:**
  * Mentre il dispositivo è collegato, vai su Gestione dispositivi e sotto la categoria *"Porte (COM e LPT)"*, fai clic con il tasto destro su quella che probabilmente è la tua gun (nel mio caso, era mappata di default su COM5/6), e clicca su **Proprietà**
![Win1](assets/docs/img/mamehooker/1543d0b2fe.png)
  * Naviga nella scheda **Impostazioni della porta** nella finestra che appare, e clicca su **Avanzate...** ![Win2](assets/docs/img/mamehooker/73de58f681.png)
  * Infine, clicca sul menu a tendina **Numero porta COM**, e impostala sulla porta del giocatore che desideri per la tua gun.
![Win3](assets/docs/img/mamehooker/22c9ddf96c.png)
  * Quando hai finito, clicca su **OK** nella finestra delle impostazioni Avanzate, e **OK** sulla finestra delle proprietà del driver.

* **Per impostare una porta COM su Linux:**
  * Il Wineprefix in cui è in esecuzione Mamehooker deve semplicemente avere queste chiavi di registro assegnate nel Registro di Wine, in `HKEY_LOCAL_MACHINE\Software\Wine\Ports` - dove `ttyACM#` è il dispositivo seriale di Arduino, e `ttyS0` è integrato in Linux per impostazione predefinita (e normalmente prende il posto della COM1, da qui la necessità di ridefinirle qui).
![WineReg](assets/docs/img/mamehooker/133f88b9ed.png)

Se stai usando questo sistema con gli output forniti da DemulShooter (assicurati che gli *Outputs* siano abilitati in `DemulShooter_GUI.exe`), Mamehooker *deve essere avviato e avere la sua icona nella barra delle applicazioni prima* che parta DS, seguito dal gioco.

Nota a margine: se hai solo bisogno del force feedback per le lightgun, considera l'utilizzo dell'utility [QMamehook](https://github.com/SeongGino/QMamehook) di @SeongGino; un server in background compattato e modernizzato, creato per essere più facile da usare e multipiattaforma. Nessuna delle configurazioni descritte sopra si applica a QMH, ma il resto di questo documento sì!
___
## Come funziona MAMEHOOKER?

I giochi che devono essere gestiti da MAMEHOOKER hanno un file .ini che prende il nome dalla loro rom MAME - o in mancanza di questo, il nome abbreviato *del parametro `-rom`* usato da DemulShooter for quel gioco. Quindi, se stai configurando per *Terminator 2 - Judgement Day* in MAME, il file utilizzato sarà `term2.ini` nella directory `MAMEHOOKER/ini/MAME` - allo stesso modo, se stai configurando per *Sega Golden Gun* eseguito in JConfig con DemulShooter, il file utilizzato sarà `sgg.ini`, per corrispondere alla riga di comando di DS `demulshooter.exe -target=ringwide -rom=sgg`.

 * MAME fornisce gli output nativamente, e sono ciò che MAMEHOOKER indirizza ai dispositivi PC, ma devono essere abilitati manualmente cambiando la seguente impostazione nel `mame.ini` in:
```
#
# OSD OUTPUT OPTIONS
#
output                    windows
```
 * DemulShooter è necessario per fornire gli output per i giochi arcade basati su PC/Windows e altri sistemi compatibili. I giochi in DemulShooter forniranno solitamente un `PX_CtmRecoil` e `PX_Damaged` (PX = numero giocatore, es. P1 o P2); il primo pensato per il solenoide, il secondo per il rumble (vibrazione).
 * Supermodel e la versione nativa di Flycast forniscono *tecnicamente* gli output in modo nativo, ma supportano solo il controllo delle lampade e nessun'altra funzionalità significativa per le periferiche.

## Come funzionano i file di configurazione?

Questa è l'anatomia di base di un file ini compatibile con MAMEHOOKER - i giochi possono avere tutti gli output disponibili o solo alcuni, e dipende dal gioco se forniscono quel determinato canale di output o meno, ma questi sono quelli su cui dovrai concentrarti principalmente:

```
[General]
MameStart=
MameStop=
StateChange=
OnRotate=
OnPause=
[Output]
P1_LmpStart=
P2_LmpStart=
P1_LmpPanel=
P2_LmpPanel=
P1_GunRecoil=
P2_GunRecoil=
P1_GunMotor=
P2_GunMotor=
P1_Ammo=
P2_Ammo=
P1_Clip=
P2_Clip=
P1_CtmRecoil=
P2_CtmRecoil=
P1_Life=
P2_Life=
P1_Damaged=
P2_Damaged=
```

## `[General]`
Qui ci interessano solo due elementi:
### `MameStart`
I comandi inviati quando il programma viene agganciato inizialmente e il gioco viene avviato. È qui che stabiliamo le porte COM utilizzate, le apriamo e inviamo i codici per segnalare che la gun è in modalità di controllo seriale - rigorosamente in quest'ordine.

### `MameStop`
I comandi inviati quando il programma viene chiuso. Qui vengono inviati i segnali per terminare la comunicazione seriale con la gun e chiudere la porta COM - rigorosamente in quest'ordine.

Gli altri in questa sezione non hanno importanza, almeno per le Lightgun.

## `[Output]`
Il cuore della configurazione, è qui che associamo i comandi con i 'canali' di output che il gioco utilizza.
### `PX_LmpStart/LmpPanel`, `LmpBillboard`
Questi sono correlati alle lampade/LED dei rispettivi pulsanti Start o al Pannello del cabinato arcade originale corrispondente al lato del giocatore, e all'illuminazione del marquee (l'insegna del cabinato). Per le gun, probabilmente vorrai impostare il *LmpStart* per i LED.

### `PX_GunRecoil`
Correlato al **feedback del rinculo** della gun del rispettivo giocatore, (di solito) sotto forma di solenoide, *fornito nativamente dal gioco.* Nota che per alcuni giochi con force feedback fornito da DemulShooter, questo canale di output potrebbe non avere l'effetto previsto (*Operation G.H.O.S.T.* è un esempio in cui questo non funziona bene).

### `PX_GunMotor`
Correlato al **motore rumble (vibrazione)** della gun del rispettivo giocatore, *fornito nativamente dal gioco.* Questa può essere la forma primaria di force feedback in alcuni giochi (come *Kidou Senshi Gundam: Spirits of Zeon*), o utilizzata in modo più convenzionale come feedback sottile durante determinati eventi di gioco (come nel caso dei giochi *Haunted Museum*).

### `PX_CtmRecoil`
Correlato al ***feedback personalizzato del solenoide*** della gun del rispettivo giocatore, *fornito da DemulShooter.* Questo è il canale di feedback per i solenoidi che vorrai usare se stai giocando a un gioco nativo di Windows/dump arcade.

### `PX_Damaged`
Correlato al **feedback di vibrazione quando subiscono danni** della gun del rispettivo giocatore, *fornito da DemulShooter.* Se il tuo gioco usa già `GunMotor`, probabilmente vorrai sceglierne uno o l'altro, altrimenti non sarai in grado di notare la differenza!

### `PX_Ammo/Life`
Correlato ai **valori di stato del rispettivo giocatore,** *forniti da DemulShooter.* Ammo indica le munizioni attuali dell'arma del giocatore, e Life per il conteggio delle vite (0-9+) o la percentuale di vita (0-100), a seconda del sistema vitale del gioco - ad es. quelli con le *icone della vita* contro le barre/percentuale su 100%. Questo è usato principalmente per rappresentare questi valori sui display OLED, si disponibili.

## Aprire, scrivere e chiudere le porte COM

Ora che sai a cosa sono collegati gli output, come li usiamo?

Se desideri inviare comandi singoli *senza* usare alcuna utility, questo può essere fatto con il comando `echo x > y` - dove `x` è la stringa da inviare, e `y` è il percorso del dispositivo a cui inviarla; per i percorsi dei dispositivi, Windows usa `COM#` (dove `#` è la porta COM della gun, come indicato in Gestione dispositivi), e Linux *normalmente* usa un percorso come `/dev/ttyACM#` (dove `#` è un numero progressivo assegnato dal kernel, dal primo all'ultimo dispositivo collegato).

Per MAMEHOOKER, qualsiasi output desideriamo verrà inviato a una porta COM, e farlo è piuttosto semplice: ogni comando deve iniziare con una porta COM **OPEN** (apri) (`cmo #`), **WRITE** (scrivi) (`cmw #`), o **CLOSE** (chiudi) (`cmc #`) - dove # è la porta a cui è indirizzato. I comandi devono essere inseriti uno alla volta, con la `,` (virgola) che dice a MAMEHOOKER di eseguirli in successione.

I comandi di **OPEN** (apertura) della porta COM iniziano con `cmo`, seguiti dal numero di porta, e poi da una stringa che inizializza l'ambiente della porta com. Per semplicità,
```
cmo 1 baud=9600_parity=N_data=8_stop=1, cmo 2 baud=9600_parity=N_data=8_stop=1,
```
...è quello che userai in `MameStart` per aprire la COM1 e la COM2. Ma questo da solo non farà nulla - dobbiamo poter inviare effettivamente dei comandi.

I comandi di **WRITE** (scrittura) della porta COM iniziano con `cmw`, seguiti dal numero di porta, e poi dal "messaggio" che invierai affinché la gun lo elabori. Alla gun deve essere segnalato che il PC vuole prendere il controllo, quindi dopo i comandi di apertura COM `cmo`, scriviamo:
```
cmw 1 S, cmw 2 S,
```
...questo invia un comando base di Start alla gun, che le segnala di entrare nella modalità di controllo seriale. Facciamo la stessa cosa, solo con un comando diverso, per la riga `MameStop` per quando stiamo *terminando* la comunicazione...

I comandi di **CLOSE** (chiusura) della porta COM, pertanto, fanno esattamente questo; iniziando con `cmc`, seguiti dal numero di porta, chiudono il canale di comunicazione per la porta. Quindi per `MameStop`, useremo invece:
```
cmw 1 E, cmw 2 E, cmc 1, cmc 2
```
...questo invia il comando seriale END alla gun, dicendole che il PC ha finito di gestire il force feedback e restituisce il controllo delle sue funzioni alla gun stessa, chiudendo poi correttamente il canale.

## Comandi seriali della Lightgun

Altri sistemi di lightgun hanno già stabilito un 'linguaggio' comune, ovvero un set standardizzato di stringhe abbreviate che una gun cerca e a cui risponde. *OpenFIRE* segue la sintassi preesistente e aggiunge alcuni comandi extra specifici per questo sistema; a scopo di documentazione pubblica, l'intero 'linguaggio' verrà riportato qui, con note specifiche per OpenFIRE dove necessario.

### `S` - Comandi di Start (Avvio)
Fa esattamente quello che dice, *avvia* la modalità seriale sulla gun - OpenFIRE lo rileverà, attiverà l'interruttore `serialMode` e accenderà il LED integrato e/o esterno della scheda (se presente) con un'intensità di grigio media per indicare questo passaggio. Il comando START tecnicamente definisce delle "modalità":
 * `S0` - Avvio con solenoide abilitato
 * `S1` - Avvio con rumble abilitato
 * `S2` - Avvio con LED ROSSO abilitato
 * `S3` - Avvio con LED VERDE abilitato
 * `S4` - Avvio con LED BLU abilitato
 * `S6` - Avvio con tutto abilitato

...ma sembra più un *suggerimento* che altro, poiché, ancora una volta, è compito della configurazione determinare quali dispositivi utilizzare. L'unica cosa che OpenFIRE cerca è la `S`; tutto il resto è irrilevante.

### `E` - Comando End (Fine)
Di nuovo, fa esattamente quello che dice; segnala alla gun di uscire dalla modalità seriale e tornare a gestire il force feedback internamente. Qualsiasi force feedback in corso verrà spento e anche il LED si spegnerà. C'è solo un tipo di comando END:
 * `E` - Termina la comunicazione seriale

### `M` - Comandi Mode (Modalità)
Questi impostano diversi parametri sulla gun per dirle come dovrebbe comportarsi nel gioco. Le diverse "modalità" sono:
 * `M0` - Modalità Output Dispositivo
   * `x0` - Mouse & Keyboard (Tastiera) (su OpenFIRE ESP32 uno stick analogico usato come stick del gamepad torna anche sullo stick sinistro, come all'avvio)
   * `x1` - Gamepad, con Telecamera mappata sullo Stick Destro
     * `L` - Mappa la Telecamera sullo Stick Sinistro invece (**Esclusiva OpenFIRE**)
   * `x2` - 'Hybrid' (Ibrido)
 * `M1` - Modalità di Fuoco Fuori Schermo (Offscreen)
   * `x0` - Disabilitata (*non usata in OpenFIRE*)
   * `x1` - Fuoco nell'angolo in basso a sinistra (*non usata in OpenFIRE*)
   * `x2` - Modalità Pulsante Fuori Schermo abilitata (ovvero premere il grilletto fuori schermo genera un Clic Destro invece di un Clic Sinistro)
   * `x3` - Sparo normale (*sempre attivo quando la Modalità Pulsante Fuori Schermo non è impostata in OpenFIRE*)
 * `M2` - Mappatura Pedale
   * `x0` - Pulsante Separato (come mappato)
   * `x1` - Come Mouse Destro
   * `x2` - Come Mouse Centrale (**Esclusiva OpenFIRE**)
 * `M3` - Correzione Aspect Ratio
   * `x0` - Fullscreen (Schermo intero)
   * `x1` - Correzione 4:3
 * `M4` - Controllo Sensore Temperatura (*non usato in OpenFIRE*)
   * `x0` - Disabilitato
   * `x1` - Abilitato
 * `M5` - Ricarica Automatica (*non usata in OpenFIRE*)
   * `x0` - Disabilitata
   * `x1` - Abilitata
 * `M6` - Modalità Solo Rumble
   * `x0` - Disabilitata (Solenoide consentito)
   * `x1` - Abilitata (Solenoide disabilitato, Rumble abilitato)
 * `M8` - Modalità Autofire
   * `x0` - Disabilitata (*il fuoco prolungato viene mantenuto abilitato in OpenFIRE*) 
   * `x1` - Autofire on (*abilita il Burst Fire in OpenFIRE*)
   * `x2` - Autofire sempre attivo su rapid fire
 * `MD` - Modalità Display (**Esclusiva OpenFIRE**)
   * `x1` - Solo Vite
   * `x2` - Solo Munizioni
   * `x3` - Vite e Munizioni in Splitscreen
     * `B` - Barra della Vita (Altrimenti icone/glifi della Vita)

OpenFIRE rileva tutti questi comandi tranne la Ricarica Automatica e qualsiasi modalità Fuori Schermo diversa da `M1x2` (Modalità Pulsante Fuori Schermo). La `B` in `MDx#` serve per determinare se l'elemento Vita è una Barra della Vita (un elemento visivo di riempimento da 0 a 100%) o Glifi della Vita (icone mostrate in quantità, da 0 a 10).

### `R` - Comandi di Sovrascrittura degli Impulsi (Pulse Override)
Quando si utilizzano i dispositivi di force feedback in modalità Pulse (Impulso - maggiori dettagli nella sezione successiva), questi impostano delle sovrascritture personalizzate su come gli impulsi si comportano per la sessione seriale corrente:
 * `R0` - Solenoide
 * `R1` - Motore Rumble
 * `R2` - LED RGB Rosso
 * `R3` - LED RGB Verde
 * `R4` - LED RGB Blu
   * (Per QUALUNQUE dei dispositivi sopra elencati:) 
   * `x0x#` - Lunghezza impulso "ON", dove # è la quantità di tempo (in ms) in cui il dispositivo FFB è ATTIVATO (assorbe corrente) in un evento impulsivo.
   * `x1x#` - Lunghezza impulso "OFF", dove # è la quantità di tempo (in ms) in cui il dispositivo FFB è DISATTIVATO (non assorbe corrente) tra un impulso e l'altro.
   * `x2x#` - Output "Analogico", che sembra rimanere inutilizzato per quanto ne sappiamo.

### `F` - Comandi di Force Feedback
Questi sono i comandi che attiveranno/disattiveranno direttamente le periferiche della gun. Sono i seguenti:
 * `F0` - Solenoide
   * `x0` - Spento (Off)
   * `x1` - Acceso (On)
   * `x2x#` - Impulso (la gun gestisce on/off), dove # è il numero di impulsi da mettere in coda (da 0 a 255). NOTA: un conteggio di 0 equivale a richiedere un conteggio di 1, a patto che non ci siano impulsi attualmente in coda.
 * `F1` - Rumble
   * `x0` - Spento (Off)
   * `x1` - Acceso (On)
   * `x2x#` - Impulso (la gun gestisce on/off), dove # è il numero di impulsi da mettere in coda (da 0 a 255). NOTA: un conteggio di 0 equivale a richiedere un conteggio di 1, a patto che non ci siano impulsi attualmente in coda.
 * `F2` - Canale RGB Rosso
 * `F3` - Canale RGB Verde
 * `F4` - Canale RGB Blu
   * (Per TUTTI i comandi RGB:)
   * `x0` - Spento (Off)
   * `x1x#` - Acceso, dove # determina l'intensità del colore (da 0=spento a 255=max)
   * `x2x#` - Impulso (la gun gestisce on/off), dove # è il numero di impulsi da mettere in coda (da 0 a 255). NOTA: un conteggio di 0 equivale a richiedere un conteggio di 1, a patto che non ci siano impulsi attualmente in coda.
 * `FD` - Evento Display (**Esclusiva OpenFIRE**)
   * `Ax#` - Nuovo Conteggio Munizioni
   * `Lx#` - Nuovo Conteggio Vite

I segnali di accensione/spegnimento delle periferiche sono semplici (tenendo presente che i Solenoidi si spegneranno forzatamente dopo un tempo preimpostato di attivazione), ma la parte degli impulsi (pulses) corrisponde a quanto la gun stessa dovrebbe "pulsare" su quella specifica periferica in autonomia - o l'azione di incremento/decremento (rampa) automatica di ciascun bit, dove appropriato. OpenFIRE supporta tutti questi comandi, con gli eventi LED che si riflettono nei LED a 4 pin, nei NeoPixel integrati sulla scheda e nei NeoPixel esterni *che non sono impostati come statici*.

Questi comandi possono essere combinati - quindi se vuoi avere un comando che tiri il solenoide e avvii anche il motore, scriverai il comando così:
```
cmw # F0x1xF1x1
```

Tuttavia, questi servono solo per stati prestabiliti - molti di questi giochi hanno diversi stati in cui ogni canale di output può trovarsi. Ed è qui che vorrai usare...

## Modificatori Pipe e di Stato di MAMEHOOKER

Ad esempio, vuoi che `P1_CtmRecoil` accenda e spenga il solenoide a seconda che avvenga uno sparo. È un output molto semplice, ma ha due stati - *acceso* (on) e *spento* (off). MAMEHOOKER si occupa sia di *attivare* che di *disabilitare* le periferiche, ma c'è solo una riga per ogni canale, giusto?

È qui che torna utile il modificatore `%s%`; quando utilizzato, MAMEHOOKER sostituirà automaticamente `%s%` con il bit di accensione/spegnimento (on/off) di quel canale di output. Quindi il nostro canale base per il solenoide apparirebbe più o meno così:
```
cmw 1 F0x%s%
```
Questo agirà essenzialmente sia come `F0x0` (disabilita solenoide) *sia* come `F0x1` (abilita solenoide), in base allo stato in cui dovrebbe trovarsi come determinato dal gioco.

Tutto bellissimo per il Force Feedback, ma per quanto riguarda i LED? E se volessi farli *pulsare*? Beh, un gioco normalmente non fornisce un bit di stato `2` (per quanto ne so), ma noi *possiamo* sostituire ciò che fanno le funzioni "on" e "off" senza dover necessariamente corrispondere al bit di stato inviato dal gioco!

Questo è il motivo per cui esiste `|` (la barra verticale o pipe); quando usata, indicherà a MAMEHOOKER che questi sono comandi diversi utilizzati per stati diversi di quel canale di output, e possiamo definire singolarmente cosa fanno questi stati. Quindi, si vuoi che il LED verde pulsi solo quando la lampada del pulsante start è impostata su on, faresti così:
```
cmw 1 F3x0|cmw 1 F3x2x1
```
Il lato sinistro in questo caso corrisponde a "spento", il lato destro ad "acceso". Quindi, quando la lampada del pulsante Start si accenderà, invierà un segnale a impulsi al canale di emissione RGB verde - altrimenti, invierà un comando di spegnimento RGB verde. Oppure, se vuoi che il LED venga utilizzato per corrispondere alla salute del giocatore, come per il canale di output `P1_Health` di DemulShooter, faresti:
```
cmw 1 F2x1x255|cmw 1 F2x1x150|cmw 1 F2x1x50|cmw 1 F3x1x100|cmw 1 F3x1x255
```
Questo significa, da sinistra a destra: imposta il LED Rosso tutto acceso, semi-acceso, debolmente illuminato, poi il LED Verde diventa semi-acceso, poi tutto acceso per corrispondere al giocatore che ha da 1 a 5 punti ferita rimasti in quell'ordine.

Come fai a scoprire quali canali di feedback sono disponibili? DemulShooter li esporrà tutti quando si aggancia inizialmente a un gioco compatibile, e MAMEHOOKER/QMamehook compileranno automaticamente queste righe nel file di configurazione per quel gioco. In mancanza di questo, per MAME, i canali di feedback verranno esposti man mano che il gioco viene giocato, e qualsiasi nuovo canale trovato verrà registrato nel file di configurazione.
