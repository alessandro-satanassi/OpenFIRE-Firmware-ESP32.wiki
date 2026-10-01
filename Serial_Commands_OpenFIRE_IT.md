# Comandi seriali di OpenFIRE

**OpenFIRE ESP32 7.0.0:** questi comandi di gioco/seriali restano separati dal nuovo protocollo dell'App di configurazione. Disconnetti l'App prima di usare la stessa porta seriale. Per la seriale USB diretta avvia normalmente la lightgun: la modalità speciale WebApp offline USB NCM sostituisce quella porta con una rete. Il dongle associato mantiene la sua porta seriale.


*... dal repository originale del progetto [OpenFIRE wiki](https://github.com/TeamOpenFIRE/OpenFIRE-Firmware/wiki):*

Se stai cercando solo informazioni sull'integrazione con MAMEHOOKER, [le trovi qui!](MAMEHOOKER_Documentation_IT)

Qui è dove troverai varie informazioni correlate riguardanti OpenFIRE (all'occorrenza).

## Comandi OpenFIRE - sfrutta al massimo le tue gun!

Di seguito è riportato un elenco di tutti i comandi seriali comuni che OpenFIRE riconosce e che possono essere utilizzati al di fuori dell'integrazione di tipo MAMEHOOKER. Questi possono essere lanciati singolarmente tramite riga di comando su Windows o Linux, oppure in una sorta di script batch, per modificare alcuni aspetti di qualsiasi lightgun.

Per inviare questi comandi, usa:
 - **Windows:** `echo commandsHere > COM#`, dove # è la porta COM assegnata alla lightgun, in base a Gestione dispositivi di Windows - questi sono *valori fissi*.
 - **Linux:** `echo commandsHere > /dev/ttyACM#`, dove # è il numero assegnato all'oggetto porta seriale della lightgun, ordinato dal primo all'ultimo microcontrollore collegato - questi sono *valori dinamici* e possono cambiare a seconda dell'ordine in cui le gun sono state collegate/riconosciute dal kernel.

I comandi OpenFIRE sono i seguenti:
 * `XR#` - Rimappa al Giocatore (#), dove # è il numero del giocatore desiderato. Le gun usano per impostazione predefinita i rispettivi bind (tasti assegnati) della tastiera in base al Basic TinyUSB Identifier selezionato nell'App OpenFIRE, altrimenti ripiegano sui bind del Giocatore 1 `1` e `5` per Start e Select per qualsiasi Product ID personalizzato.
 * `XI#` - Imposta l'intervallo dell'Autofire (impostato tramite interruttore hardware o da un comando `M8x2`/`M8x1`); 0 per tempi di attesa OFF normali, 1 per tempi di attesa OFF raddoppiati.
 
