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

[MAMEHOOKER](http://dragonking.arcadecontrols.com/static.php?page=aboutmamehooker) usa file di configurazione .ini, nella cartella `MAMEHOOKER/ini/MAME`, per associare gli eventi del gioco agli effetti di force feedback. Questa guida spiega come configurarli per OpenFIRE. Gran parte delle istruzioni vale anche per altri sistemi di lightgun compatibili; le differenze sono indicate dove necessario.

###### ([Link di download diretto per MameHooker 5.1 in caso di problemi](http://dragonking.arcadecontrols.com/files/mamehooker5.1.rar))

### Setup:
* Su Windows, MAMEHOOKER richiede l'esecuzione con i privilegi di Amministratore - altrimenti, riceverai un errore generico riguardante un file DLL.
* Su Linux, esegui MAMEHOOKER tramite Wine e installa `vbrun6` (Visual Basic 6 Runtime) con winetricks. Il gioco Windows deve essere eseguito nello stesso prefisso Wine. Per gli emulatori Linux nativi, consulta l'alternativa QMamehook indicata sotto e il manuale operativo.

Per usare MAMEHOOKER, assegna alla porta COM della pistola il numero del giocatore: COM1 per il Giocatore 1, COM2 per il Giocatore 2, e così via. MAMEHOOKER gestisce le porte da COM1 a COM4, quindi ogni pistola deve essere assegnata alla porta corrispondente.

* **Per impostare una porta COM su Windows:**
  * Con la pistola collegata, apri Gestione dispositivi ed espandi *"Porte (COM e LPT)"*. Fai clic con il tasto destro sulla porta della pistola e scegli **Proprietà**.
![Win1](assets/docs/img/mamehooker/1543d0b2fe.png)
  * Apri la scheda **Impostazioni della porta** e fai clic su **Avanzate...**
![Win2](assets/docs/img/mamehooker/73de58f681.png)
  * Nel menu **Numero porta COM**, scegli la porta corrispondente al giocatore.
![Win3](assets/docs/img/mamehooker/22c9ddf96c.png)
  * Conferma con **OK** in entrambe le finestre.

* **Per impostare una porta COM su Linux:**
  * Nel registro del prefisso Wine usato da MAMEHOOKER, configura le associazioni mostrate sotto in `HKEY_LOCAL_MACHINE\Software\Wine\Ports`. `ttyACM#` è il dispositivo seriale della scheda; `ttyS0` è normalmente associato a COM1, perciò occorre ridefinire l'associazione.
![WineReg](assets/docs/img/mamehooker/133f88b9ed.png)

Se usi gli output di DemulShooter, abilita gli *Outputs* in `DemulShooter_GUI.exe`. Avvia prima MAMEHOOKER e attendi che compaia la sua icona nell'area di notifica; poi avvia DemulShooter e infine il gioco.

Se ti serve solo il force feedback per le lightgun, puoi usare [QMamehook](https://github.com/SeongGino/QMamehook) di @SeongGino: un programma leggero, moderno e multipiattaforma che funziona in background. Le istruzioni di configurazione di MAMEHOOKER riportate sopra non si applicano a QMH; il resto della guida resta valido.
___
## Come funziona MAMEHOOKER?

Ogni gioco usa un file .ini con il nome della sua ROM MAME oppure con il nome indicato dal parametro `-rom` di DemulShooter. Per *Terminator 2 - Judgement Day* in MAME, il file è `term2.ini` nella cartella `MAMEHOOKER/ini/MAME`. Per *Sega Golden Gun* eseguito in JConfig con DemulShooter, è `sgg.ini`, come nella riga di comando `demulshooter.exe -target=ringwide -rom=sgg`.

 * MAME fornisce gli output che MAMEHOOKER inoltra ai dispositivi, ma occorre prima abilitarli in `mame.ini`:
```
#
# OSD OUTPUT OPTIONS
#
output                    windows
```
 * DemulShooter è necessario per fornire gli output per i giochi arcade basati su PC/Windows e altri sistemi compatibili. I giochi in DemulShooter forniranno solitamente un `PX_CtmRecoil` e `PX_Damaged` (PX = numero giocatore, es. P1 o P2); il primo pensato per il solenoide, il secondo per il rumble (vibrazione).
 * Supermodel e la versione nativa di Flycast forniscono *tecnicamente* gli output in modo nativo, ma supportano solo il controllo delle lampade e nessun'altra funzionalità significativa per le periferiche.

## Come funzionano i file di configurazione?

L'esempio seguente elenca gli output più comuni in un file ini compatibile con MAMEHOOKER. Ogni gioco ne supporta un insieme diverso, quindi potrebbero servirtene solo alcuni:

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
Questi comandi vengono eseguiti all'avvio del gioco: aprono le porte COM e poi passano al programma il controllo del force feedback della pistola, in quest'ordine.

### `MameStop`
Questi comandi vengono eseguiti alla chiusura del gioco: terminano la modalità di controllo seriale e poi chiudono la porta COM, in quest'ordine.

Gli altri in questa sezione non hanno importanza, almeno per le Lightgun.

## `[Output]`
In questa sezione si associano i comandi ai canali di output del gioco.
### `PX_LmpStart/LmpPanel`, `LmpBillboard`
Questi output controllano le lampade o i LED dei pulsanti Start, del pannello del giocatore e dell'insegna del cabinato (marquee). Sulla pistola puoi usare *LmpStart* per comandare i LED.

### `PX_GunRecoil`
Indica il **rinculo della pistola** del giocatore, di solito prodotto da un solenoide, *fornito direttamente dal gioco*. Con alcuni giochi gestiti da DemulShooter, come *Operation G.H.O.S.T.*, questo canale potrebbe non dare l'effetto previsto.

### `PX_GunMotor`
Indica la **vibrazione della pistola** del giocatore, *fornita direttamente dal gioco*. Può essere l'effetto principale, come in *Kidou Senshi Gundam: Spirits of Zeon*, oppure una vibrazione leggera associata a determinati eventi, come nei giochi *Haunted Museum*.

### `PX_CtmRecoil`
Indica il ***rinculo personalizzato del solenoide***, *fornito da DemulShooter*. È il canale da usare per il solenoide nei giochi Windows e nei dump arcade gestiti da DemulShooter.

### `PX_Damaged`
Indica la **vibrazione quando il giocatore subisce danni**, *fornita da DemulShooter*. Se il gioco usa già `GunMotor`, scegli quale dei due effetti utilizzare, per evitare di confonderli.

### `PX_Ammo/Life`
Questi output, *forniti da DemulShooter*, indicano **munizioni e vite del giocatore**. Ammo è il numero di munizioni rimaste; Life è il numero di vite (0-9+) oppure la percentuale di vita (0-100), secondo il gioco. Servono soprattutto a mostrare questi valori sul display OLED, se presente.

## Aprire, scrivere e chiudere le porte COM

I comandi si inviano attraverso la porta seriale della pistola.

Per inviare comandi singoli *senza* un programma dedicato, usa `echo x > y`: `x` è il comando e `y` il percorso del dispositivo. Su Windows usa `COM#`, dove `#` è il numero della porta della pistola in Gestione dispositivi. Su Linux il percorso è normalmente `/dev/ttyACM#`, dove `#` è assegnato dal kernel in base all'ordine di collegamento dei dispositivi.

In MAMEHOOKER, ogni comando specifica la porta COM e l'operazione: **OPEN** (apri) con `cmo #`, **WRITE** (scrivi) con `cmw #`, oppure **CLOSE** (chiudi) con `cmc #`. Il simbolo # indica la porta. Separa i comandi con una `,` (virgola) per eseguirli in successione.

Per **aprire** la porta COM, usa `cmo` seguito dal numero della porta e dai parametri di comunicazione. Per esempio:
```
cmo 1 baud=9600_parity=N_data=8_stop=1, cmo 2 baud=9600_parity=N_data=8_stop=1,
```
Inserisci questa sequenza in `MameStart` per aprire COM1 e COM2. Puoi quindi inviare i comandi alle pistole.

Per **scrivere** sulla porta COM, usa `cmw` seguito dal numero della porta e dal messaggio da inviare alla pistola. Dopo aver aperto le porte con `cmo`, invia il comando che passa al PC il controllo del force feedback:
```
cmw 1 S, cmw 2 S,
```
Questa sequenza avvia la modalità di controllo seriale. Per terminarla, inserisci nella riga `MameStop` la sequenza seguente.

Per **chiudere** una porta COM usa `cmc` seguito dal numero della porta. In `MameStop`, invia il comando di fine prima di chiudere la porta:
```
cmw 1 E, cmw 2 E, cmc 1, cmc 2
```
Questa sequenza invia il comando seriale END, restituisce alla pistola il controllo del force feedback e infine chiude la porta.

## Comandi seriali della Lightgun

OpenFIRE usa la sintassi dei comandi condivisa da altri sistemi di lightgun e aggiunge alcuni comandi propri. L'elenco seguente include i comandi comuni e le note specifiche per OpenFIRE.

### `S` - Comandi di Start (Avvio)
Avvia la modalità seriale (`serialMode`) e passa al programma il controllo del force feedback. Il LED integrato e/o esterno della scheda, se presente, si illumina di grigio a media intensità per segnalare il cambio. Il comando START prevede queste modalità:
 * `S0` - Avvio con solenoide abilitato
 * `S1` - Avvio con rumble abilitato
 * `S2` - Avvio con LED ROSSO abilitato
 * `S3` - Avvio con LED VERDE abilitato
 * `S4` - Avvio con LED BLU abilitato
 * `S6` - Avvio con tutto abilitato

OpenFIRE riconosce solo la `S` e ignora il numero della modalità che segue. I dispositivi di feedback utilizzati dipendono dalla configurazione.

### `E` - Comando End (Fine)
Termina la modalità seriale e restituisce alla pistola il controllo del force feedback. Gli effetti in corso si interrompono e il LED si spegne. Il comando END è uno solo:
 * `E` - Termina la comunicazione seriale

### `M` - Comandi Mode (Modalità)
Questi impostano diversi parametri sulla pistola per dirle come dovrebbe comportarsi nel gioco. Le diverse "modalità" sono:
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
   * `x1` - Come pulsante destro del mouse
   * `x2` - Come pulsante centrale del mouse (**Esclusiva OpenFIRE**)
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
   * `x2` - Fuoco rapido continuo
 * `MD` - Modalità Display (**Esclusiva OpenFIRE**)
   * `x1` - Solo Vite
   * `x2` - Solo Munizioni
   * `x3` - Vite e Munizioni in Splitscreen
     * `B` - Barra della Vita (Altrimenti icone/glifi della Vita)

OpenFIRE rileva tutti questi comandi tranne la Ricarica Automatica e qualsiasi modalità Fuori Schermo diversa da `M1x2` (Modalità Pulsante Fuori Schermo). La `B` in `MDx#` serve per determinare se l'elemento Vita è una Barra della Vita (un elemento visivo di riempimento da 0 a 100%) o Glifi della Vita (icone mostrate in quantità, da 0 a 10).

### `R` - Comandi di Sovrascrittura degli Impulsi (Pulse Override)
Questi comandi impostano durate personalizzate per gli impulsi dei dispositivi di force feedback, valide per la sessione seriale corrente. La modalità a impulsi è descritta nella sezione successiva:
 * `R0` - Solenoide
 * `R1` - Motore Rumble
 * `R2` - LED RGB Rosso
 * `R3` - LED RGB Verde
 * `R4` - LED RGB Blu
   * (Per QUALUNQUE dei dispositivi sopra elencati:) 
   * `x0x#` - Durata dell'impulso "ON", dove # è il tempo (in ms) in cui il dispositivo FFB è ATTIVATO (assorbe corrente) durante un impulso.
   * `x1x#` - Durata della pausa "OFF", dove # è il tempo (in ms) in cui il dispositivo FFB è DISATTIVATO (non assorbe corrente) tra un impulso e l'altro.
   * `x2x#` - Output "Analogico", che sembra rimanere inutilizzato per quanto ne sappiamo.

### `F` - Comandi di Force Feedback
Questi comandi attivano e disattivano direttamente le periferiche della pistola:
 * `F0` - Solenoide
   * `x0` - Spento (Off)
   * `x1` - Acceso (On)
   * `x2x#` - Impulso (la pistola gestisce on/off), dove # è il numero di impulsi da mettere in coda (da 0 a 255). NOTA: un conteggio di 0 equivale a richiedere un conteggio di 1, a patto che non ci siano impulsi attualmente in coda.
 * `F1` - Rumble
   * `x0` - Spento (Off)
   * `x1` - Acceso (On)
   * `x2x#` - Impulso (la pistola gestisce on/off), dove # è il numero di impulsi da mettere in coda (da 0 a 255). NOTA: un conteggio di 0 equivale a richiedere un conteggio di 1, a patto che non ci siano impulsi attualmente in coda.
 * `F2` - Canale RGB Rosso
 * `F3` - Canale RGB Verde
 * `F4` - Canale RGB Blu
   * (Per TUTTI i comandi RGB:)
   * `x0` - Spento (Off)
   * `x1x#` - Acceso, dove # determina l'intensità del colore (da 0=spento a 255=max)
   * `x2x#` - Impulso (la pistola gestisce on/off), dove # è il numero di impulsi da mettere in coda (da 0 a 255). NOTA: un conteggio di 0 equivale a richiedere un conteggio di 1, a patto che non ci siano impulsi attualmente in coda.
 * `FD` - Evento Display (**Esclusiva OpenFIRE**)
   * `Ax#` - Nuovo Conteggio Munizioni
   * `Lx#` - Nuovo Conteggio Vite

I comandi di accensione e spegnimento impostano direttamente lo stato della periferica; il solenoide si spegne comunque dopo il tempo massimo previsto. Nei comandi a impulsi, il numero indica quanti impulsi la pistola deve generare autonomamente, con variazioni graduali dove previste. Gli effetti LED si applicano ai LED RGB a 4 pin, ai NeoPixel integrati e a quelli esterni *non impostati come statici*.

Puoi combinare i comandi. Per esempio, per attivare insieme solenoide e motore:
```
cmw # F0x1xF1x1
```

Gli esempi precedenti impostano stati fissi. Per far variare gli effetti in base allo stato comunicato dal gioco, usa i modificatori descritti sotto.

## Modificatori Pipe e di Stato di MAMEHOOKER

Per esempio, `P1_CtmRecoil` deve accendere il solenoide durante uno sparo e spegnerlo al termine. I due stati, acceso e spento, si possono gestire nella stessa riga di configurazione.

Il modificatore `%s%` rappresenta lo stato del canale: MAMEHOOKER sostituisce `%s%` con il valore di accensione o spegnimento ricevuto dal gioco. Per il solenoide:
```
cmw 1 F0x%s%
```
Il comando diventa `F0x0` (spegni il solenoide) oppure `F0x1` (accendi il solenoide), secondo lo stato comunicato dal gioco.

Per far lampeggiare un LED non è necessario che il gioco invii lo stato `2`. Puoi associare un comando diverso a ciascuno stato ricevuto, anziché usarne direttamente il valore.

La barra verticale `|` (pipe) separa i comandi da eseguire per i diversi stati del canale. Per far lampeggiare il LED verde quando si accende la lampada del pulsante Start:
```
cmw 1 F3x0|cmw 1 F3x2x1
```
Il comando a sinistra corrisponde allo stato "spento", quello a destra allo stato "acceso": quando si accende la lampada Start, il LED verde emette un impulso; quando si spegne, si spegne anche il LED. Puoi associare più comandi anche a un valore come la vita del giocatore, per esempio al canale `P1_Health` di DemulShooter:
```
cmw 1 F2x1x255|cmw 1 F2x1x150|cmw 1 F2x1x50|cmw 1 F3x1x100|cmw 1 F3x1x255
```
Da sinistra a destra, i comandi impostano il LED rosso a luminosità piena, media e bassa, poi il verde a luminosità media e piena. Corrispondono rispettivamente a un livello di vita da 1 a 5.

Per trovare i canali disponibili, avvia un gioco compatibile: DemulShooter li rende disponibili al collegamento e MAMEHOOKER/QMamehook compilano le relative righe nel file di configurazione. Con MAME, i canali vengono rilevati durante il gioco e aggiunti al file quando compaiono per la prima volta.
