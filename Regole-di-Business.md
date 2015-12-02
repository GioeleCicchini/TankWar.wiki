##RB1: 
Ogni Player può avere UN Tank ed ha a disposizione N algoritmi.
* **Modificablità**: Si può pensare in futuro di dare la possibilità di avere più Tank.
* **Sorgente**: Ideazione del gioco.

##RB2: 
La partita si svolge a turni. Il sistema esegue tutti i turni in successione.
* **Modificablità**: Nessuna
* **Sorgente**: Ideazione del gioco.

##RB3: 
I tank dei 2 giocatori eseguono il turno in mutua esclusione. prima uno poi l’altro.
* **Modificablità**: Nessuna
* **Sorgente**: Ideazione del gioco.

## RB: 
la partita ha massimo 500 turni.
## RB: 
Il campo di battaglia è composto da una griglia 50x50
## RB:
 il numero dei colpi del tank è infinito
## RB:
 Ogni vittoria il tank avanza di un livello. Ogni sconfitta il tank perde un livello.
## RB: 
i tank sono individuati dal nome (dal livello in caso di scelta casuale dell avversario)
## RB:
 il tank ha una vita proporzionale al suo livello
## RB:
 quando un colpo va a segno toglie un numero predefinito di punti vita (proporzionale al livello raggiunto)



## RB: 
il turno del Player finisce quando viene eseguita una delle seguenti azioni:
* movimento in avanti
* movimento indietro
* girarsi di 90 gradi
* sparare
* decisa dall’utente (Stop)

## RB: 
In ciascun turno, ogni Tank può svolgere le seguenti azioni:
Attuazione Sensore: Rileva la presenza di nemici nel suo raggio di azione (idealmente una “+” con al centro il Tank stesso)
Rilevamento: Rilevare alcuni attributi propri o dell’avversario come la vita, orientamento etc..
In questo modo il Tank ha a disposizione una lista di nemici/ostacoli presenti lungo le 4 direzioni (Nord, Sud, Ovest, Est).
Sulla base di queste informazioni, si potrà programmare il proprio Tank facendogli fare una ed una sola di queste azioni:
* Girarsi: Il Tank può volgere la sua direzione in una qualsiasi delle 4 direzioni (Nord ,Sud, Ovest, Est)
* Avanzare: Il Tank avanza sul campo di gioco di un numero predefinito di passi (proporzionale al livello raggiunto)
* Sparare: Il Tank spara un colpo con una gittata proporzionale al suo livello