## RB0: 
Vogliamo realizzare un code-game basato sulla programmazione di carri armati robot. Il gioco consiste nel programmare dei Tank e farli combattere in un campo di battaglia virtuale. Gli utenti, in un primo momento, programmeranno i propri Tank. Verranno fornite agli utenti delle istruzioni atomiche, basate su sistemi di sensori e cannoni, le quali potranno essere combinate in modo da formare degli algoritmi di battaglia.
Una volta creato il Tank, questo sarà pronto a scendere in battaglia ed eseguirà automaticamente l’algoritmo impostato dall’utente. I campi da gioco saranno tutti riconducibili a griglie bidimensionali. Il sistema assegnerà un avversario ed un campo di battaglia, con un sistema di matchmaking, sulla base del livello raggiunto dal Tank.
Vincendo battaglie, infatti, il Tank salirà di livello. Potrà disporre di armi sempre più potenti e di algoritmi più performanti, ma affronterà, in questo modo, avversari sempre più temibili e combatterà in terreni sempre più complessi. Viceversa scenderà di livello se verrà sconfitto in battaglia.
La flessibilità è intrinseca nel meccanismo di gaming:
Tank customizzabili dall’utente in molteplici combinazioni
Strategie di gioco dipendenti dagli algoritmi-utente


## RB: 
Ogni Player può avere N Tank.
## RB:
 La partita si svolge a turni. Il sistema esegue tutti i turni in rapida successione.
## RB:
 I tank dei 2 giocatori eseguono il turno in mutua esclusione. prima uno poi l’altro.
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