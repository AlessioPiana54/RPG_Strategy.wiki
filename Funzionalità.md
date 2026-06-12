``# Funzionalità implementate
 
## Gioco base
- Partita su griglia NxM con terreni di tipo diverso: PLAIN, FOREST (percorribile), MOUNTAIN (ostacolo)
- Tre classi di unità con statistiche bilanciate:
  - **Guerriero** — 120 HP, gittata 3, attacco corpo a corpo
  - **Mago** — 70 HP, gittata 2, attacco a distanza e cura
  - **Arciere** — 90 HP, gittata 3, attacco a distanza
- Sistema di turni alternati: prima il giocatore, poi l'IA
- Ogni unità può muoversi una volta e usare un'abilità una volta per turno
- Le unità esaurite vengono segnalate visivamente con opacità ridotta
## Ciclo di azione per unità
Ogni unità segue il ciclo: `READY → MOVED → EXHAUSTED`
- **READY** — può muoversi e usare un'abilità
- **MOVED** — si è mossa, può ancora usare un'abilità ma non muoversi di nuovo
- **EXHAUSTED** — ha terminato le azioni per questo turno

# Diagramma degli Stati — ActionState
 
```mermaid
stateDiagram-v2
    [*] --> READY : inizio turno / resetForNewTurn()
 
    READY --> MOVED : onMoved()\n[solo da READY]
    READY --> EXHAUSTED : onActed()\n[salta il movimento]
 
    MOVED --> EXHAUSTED : onActed()\n[usa abilità]
 
    EXHAUSTED --> READY : resetForNewTurn()\n[inizio turno successivo]
 
    READY --> READY : ❌ onMoved() da MOVED\nlancia IllegalStateException
 
    note right of READY
        L'unità può muoversi
        e usare un'abilità
    end note
 
    note right of MOVED
        L'unità può ancora
        usare un'abilità
        ma non muoversi
    end note
 
    note right of EXHAUSTED
        L'unità ha terminato
        il turno. Nessuna
        azione disponibile
    end note
```


## Combattimento
- Tre abilità disponibili: attacco corpo a corpo, attacco a distanza, cura
- Il danno è calcolato in base alle statistiche della classe dell'unità
- Un'unità sconfitta viene rimossa dalla mappa
## Intelligenza artificiale
- Pathfinding BFS verso il nemico più vicino raggiungibile
- Attacca se un nemico è in range, altrimenti termina il turno dell'unità
## Interfaccia grafica
- Mappa interattiva con celle cliccabili
- Evidenziazione delle celle raggiungibili e della cella selezionata
- Pannello laterale con statistiche e abilità dell'unità selezionata
- Log degli eventi di battaglia in tempo reale
- Pulsante "Fine turno" che si abilita quando tutte le unità hanno agito
## Selezione mappa
- Schermata iniziale con selezione tra le mappe disponibili
- Due mappe predefinite: `map_forest.xml` (8×8 con bosco e montagne) e `map_plains.xml` (6×6 tutto pianura)
## Salvataggio e caricamento
- Salvataggio e caricamento della partita in formato XML
- I salvataggi preservano lo stato completo incluso il ciclo di azione di ogni unità
- Menu File con voci: Nuova partita, Salva, Carica, Esci
- I file vengono scritti in `~/.tacticarpg/saves/`
## Fine partita
- Rilevamento automatico di vittoria e sconfitta
- Schermata finale con statistiche: turni giocati, unità nemiche sconfitte, unità alleate perse
- Pulsante per rigiocare la stessa mappa o tornare al menu principale