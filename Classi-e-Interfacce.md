# Classi e Interfacce
 
## Package `model`
 
| Classe / Interfaccia | Tipo | Responsabilità |
|---|---|---|
| `Combatant` | interfaccia | Contratto comune per qualsiasi entità che partecipa al combattimento |
| `Unit` | classe | Combattente concreto: posizione, classe, team, HP e stato del turno |
| `ActionState` | enum | Stato dell'unità nel turno corrente: READY, MOVED, EXHAUSTED |
| `UnitClass` | enum | Archetipo dell'unità con statistiche base: WARRIOR, MAGE, ARCHER |
| `Team` | enum | Squadra di appartenenza: PLAYER o ENEMY |
| `GamePhase` | enum | Fase corrente della battaglia: PLAYER_TURN, ENEMY_TURN, VICTORY, DEFEAT |
| `Ability` | sealed interface | Contratto sigillato per le abilità: permits MeleeAttack, RangedAttack, HealAbility |
| `MeleeAttack` | final class | Attacco corpo a corpo con danno fisso e contraccolpo opzionale |
| `RangedAttack` | final class | Attacco a distanza con gittata configurabile |
| `HealAbility` | final class | Cura un'unità alleata ripristinando una quantità fissa di HP |
| `GridMap` | classe | Griglia di gioco NxM: contiene i Tile e gestisce il posizionamento delle unità |
| `GridMap.TileData` | inner class | DTO per la serializzazione JAXB dei tile (row, col, type) |
| `Tile` | classe | Singola cella della griglia con tipo di terreno e occupante opzionale |
| `TileType` | enum | Tipo di terreno: PLAIN (percorribile), FOREST (percorribile), MOUNTAIN (ostacolo) |
| `Position` | record | Coordinata immutabile (row, col) con distanza di Manhattan |
| `PositionAdapter` | classe | Adattatore JAXB per serializzare il record immutabile `Position` |
| `GameState` | classe | Stato centrale della battaglia: mappa, unità, turno corrente e fase |
| `ScenarioFactory` | final class | Costruisce un GameState iniziale a partire da una XmlMap deserializzata |
 
## Package `controller`
 
| Classe / Interfaccia | Tipo | Responsabilità |
|---|---|---|
| `GameController` | interfaccia | Contratto per tutte le azioni di gioco (selezione, movimento, abilità, fine turno) |
| `DefaultGameController` | classe | Implementazione della logica di gioco con supporto all'annullamento dell'ultimo comando |
| `MoveValidator` | classe | Valida se un'unità può muoversi o agire in base al suo ActionState |
| `TurnManager` | classe | Gestisce l'ordine di attivazione delle unità all'interno di un round |
| `BattleEngine` | classe | Esegue movimento e abilità, calcola esiti e notifica gli observer registrati |
| `GameCommand` | interfaccia | Pattern Command: incapsula un'azione eseguibile e annullabile |
| `MoveCommand` | final class | Comando di movimento: supporta execute() e undo() |
| `AbilityCommand` | final class | Comando di uso abilità: supporta solo execute() (gli effetti sugli HP non sono annullabili) |
| `AIStrategy` | interfaccia | Pattern Strategy: contratto per qualsiasi strategia dell'avversario |
| `SimpleAIStrategy` | classe | Strategia base con pathfinding BFS: avvicina ogni unità al nemico più vicino e attacca |
| `GameEventListener` | interfaccia | Observer combinato che estende UnitEventListener e TurnEventListener |
| `UnitEventListener` | interfaccia | Observer per eventi sulle unità: onUnitMoved, onUnitAttacked, onUnitDefeated |
| `TurnEventListener` | interfaccia | Observer per i cambi di turno: onTurnChanged |
 
## Package `view`
 
| Classe / Interfaccia | Tipo | Responsabilità |
|---|---|---|
| `MainView` | classe | Layout radice BorderPane: MenuBar, MapView, UnitInfoPanel, ActionBar |
| `MapSelectionView` | classe | Schermata iniziale di selezione mappa con lista delle mappe disponibili |
| `MapView` | classe | Griglia visuale cliccabile con overlay per celle raggiungibili e bersagliabili |
| `UnitInfoPanel` | classe | Pannello laterale con nome, classe, HP e pulsanti abilità dell'unità selezionata |
| `ActionBar` | classe | Barra inferiore con pulsanti "Fine turno" e "Annulla" e log degli eventi |
| `EndGameView` | classe | Schermata di fine partita con esito, statistiche e pulsanti Rivai / Menu principale |
| `LoadDialog` | classe | Dialogo di caricamento con lista dei salvataggi e data di ultima modifica |
| `GameViewController` | classe | Collega la view al controller e implementa GameEventListener per aggiornare la GUI |
 
## Package `persistence`
 
| Classe / Interfaccia | Tipo | Responsabilità |
|---|---|---|
| `Repository<T>` | interfaccia | Contratto generico per save, load, listSaves e delete |
| `MapRepository` | interfaccia | Contratto per il caricamento delle mappe e il listing delle mappe disponibili |
| `XmlGameRepository` | classe | Implementa Repository<GameState> con serializzazione JAXB in ~/.tacticarpg/saves/ |
| `XmlGameRepository.SaveEntry` | record | Informazioni su un salvataggio: nome e data di ultima modifica |
| `XmlMapRepository` | classe | Implementa MapRepository caricando file XML da resources/maps/ |
| `SaveManager` | classe | Facade di persistenza esposta dalla view per salvare e caricare la partita corrente |
| `MapLoadException` | classe | Eccezione checked per errori nel caricamento o parsing delle mappe |
| `XmlMap` | classe | DTO JAXB radice di un file mappa: righe, colonne, tile e spawn |
| `XmlTile` | classe | DTO JAXB per un singolo tile in un file mappa |
| `XmlUnitSpawn` | classe | DTO JAXB per una posizione di spawn in un file mappa |
 
## Classe principale
 
| Classe | Tipo | Responsabilità |
|---|---|---|
| `Main` | classe | Punto di ingresso JavaFX: costruisce il grafo delle dipendenze e gestisce la navigazione tra le schermate |