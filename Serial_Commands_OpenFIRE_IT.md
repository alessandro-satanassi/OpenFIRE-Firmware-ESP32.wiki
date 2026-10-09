# Comandi seriali di OpenFIRE

> **OpenFIRE ESP32 7.0.0:** questi comandi funzionano esattamente come nell'OpenFIRE originale. Arrivano alla pistola attraverso la sua porta seriale: la porta USB della pistola, oppure quella del suo dongle quando gioca senza fili. La porta può essere usata da un solo programma alla volta, quindi chiudi prima la WebApp. Avvia la pistola normalmente: nella modalità WebApp offline (B premuto all'avvio) la sua porta seriale USB non è disponibile.


*... dal repository originale del progetto [OpenFIRE wiki](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware/wiki):*

Se stai cercando solo informazioni sull'integrazione con MAMEHOOKER, [le trovi qui!](MAMEHOOKER_Documentation_IT)

Usa i comandi qui sotto quando un programma di avvio del gioco o uno script deve cambiare la modalità di uscita, il numero del giocatore o l'intervallo dell'autofire. Per la configurazione normale usa la WebApp.

## Comandi OpenFIRE - sfrutta al massimo le tue gun!

Di seguito è riportato un elenco di tutti i comandi seriali comuni che OpenFIRE riconosce e che possono essere utilizzati al di fuori dell'integrazione di tipo MAMEHOOKER. Questi possono essere lanciati singolarmente tramite riga di comando su Windows o Linux, oppure in una sorta di script batch, per modificare alcuni aspetti di qualsiasi lightgun.

Per inviare questi comandi, usa:
 - **Windows:** `echo commandsHere > COM#`, dove # è la porta COM assegnata alla lightgun, in base a Gestione dispositivi di Windows - questi sono *valori fissi*.
 - **Linux:** `echo commandsHere > /dev/ttyACM#`, dove # è il numero assegnato all'oggetto porta seriale della lightgun, ordinato dal primo all'ultimo microcontrollore collegato - questi sono *valori dinamici* e possono cambiare a seconda dell'ordine in cui le gun sono state collegate/riconosciute dal kernel.

I comandi OpenFIRE sono i seguenti:
 * `M0x0` / `M0x1` / `M0x1L` - Modalità di uscita: mouse assoluto, gamepad con la mira sullo stick destro, gamepad con la mira sullo stick sinistro. Il cambio dura fino allo spegnimento o al cambio successivo. La modalità all'avvio si imposta nella WebApp (**Impostazioni Gun → Input / Output → Modalità all'avvio**) e anche il menu di pausa può cambiarla ([manuale operativo](Lightgun_Book_IT#pulsanti-predefiniti-in-modalità-pausa-hotkey-italiano)).
 * `XR#` - Rimappa al Giocatore (#), dove # è il numero del giocatore desiderato. Le gun usano per impostazione predefinita i tasti del numero di giocatore scelto nella WebApp (**Impostazioni Gun → Identificatore TinyUSB**), e con un Product ID personalizzato ripiegano sui tasti del Giocatore 1, `1` e `5` per Start e Select.
 * `XI#` - Imposta l'intervallo dell'Autofire (impostato tramite interruttore hardware o da un comando `M8x2`/`M8x1`); 0 per tempi di attesa OFF normali, 1 per tempi di attesa OFF raddoppiati.
 
