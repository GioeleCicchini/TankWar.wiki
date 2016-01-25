# CO1: iniziaNuovaStrategia#

**Operazione** iniziaNuovaStrategia()

**Riferimenti** casi d'uso: Creare Strategia

**Precondizioni** none

**Postcondizioni:** 

* è stata creata un'istanza s di Strategia (creazione di istanza).
* s è stata associata con il Player (associazione formata).
* sono stati messi a disposizione dell'utente i blocchi Condizioni e Azioni da assemblare
* s.isComplete è stata inizializzata a false

# CO2: scegliCondizione#

**Operazione** scegliCondizione(Strategia s)

**Riferimenti** casi d'uso: Creare Strategia

**Precondizioni** è in corso l'ideazione di una strategia

**Postcondizioni:**

* è stata creata un'istanza c di Condizione (creazione di istanza).
* c è stata associata ad s nella giusta sequenza (associazione formata).

# CO3: associaAzione#

**Operazione** associaAzione(Strategia s, Condizione c)

**Riferimenti** casi d'uso: Creare Strategia

**Precondizioni** è in corso l'ideazione di una strategia

**PostCondizioni:**

* è stata creata un'istanza a di Azione (creazione di istanza).
* a è stata associata ad c (associazione formata).

# CO4: scegliAzioneDefault#

**Operazione** scegliAzioneDefault(Strategia s)

**Riferimenti** casi d'uso: Creare Strategia

**Precondizioni** è in corso l'ideazione di una strategia

**PostCondizioni:**

* è stata creata un'istanza a di Azione (creazione di istanza).
* è stata creata un'istanza cv di Condizione (sempre vera) (creazione di istanza).
* a è stata associata ad cv (associazione formata).


