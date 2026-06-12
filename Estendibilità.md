# Estendibilità
 
Il progetto è progettato per essere esteso senza modificare il codice esistente,
seguendo il principio Open/Closed.
 
## Nuove abilità
 
Implementare l'interfaccia `Ability` con i metodi `getName()`, `getDescription()`
e `apply(Unit source, Unit target)`, poi registrare la nuova classe in `JAXBContext`
tramite `@XmlSeeAlso` in `Unit`. Nessuna modifica a `BattleEngine` o al controller.
 
## Nuova strategia AI
 
Implementare l'interfaccia `AIStrategy` con il metodo `playTurn(GameState, GameController)`
e passare la nuova implementazione al costruttore di `DefaultGameController`.
`SimpleAIStrategy` può coesistere senza conflitti.
 
## Nuovo formato di salvataggio
 
Implementare l'interfaccia `Repository<GameState>` (ad esempio per un database SQLite)
e passare la nuova implementazione tramite il costruttore di `SaveManager`.
`XmlGameRepository` non viene toccata.
 
## Nuove mappe
 
Aggiungere un file XML in `src/main/resources/maps/` seguendo lo schema esistente.
`XmlMapRepository` rileva automaticamente i nuovi file tramite `listAvailableMaps()`
senza alcuna modifica al codice.
 
## Nuovi tipi di terreno
 
Aggiungere un valore all'enum `TileType`. `GridMap` e `MapView` iterano sui tile
senza conoscerne il tipo per nome, quindi si aggiornano automaticamente.
L'unica modifica necessaria è aggiungere il colore corrispondente in `MapView`.
 
## Interfaccia web o mobile
 
Il package `controller` non ha dipendenze da JavaFX: può essere riusato direttamente
su un backend Spring Boot o esposto via API REST.
Basterebbe creare una nuova implementazione di `GameEventListener` che invia
aggiornamenti via WebSocket invece di aggiornare la GUI.
 
## Multiplayer
 
`TurnManager` è già separato dalla logica di input del giocatore.
Aggiungere un secondo `GameController` remoto che riceve comandi via rete
non richiederebbe modifiche al model o al `BattleEngine`.