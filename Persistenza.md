# Organizzazione dei dati e persistenza
 
## Formato dei dati
 
Tutti i dati del progetto sono serializzati in XML tramite JAXB
(`jakarta.xml.bind-api` + `com.sun.xml.bind:jaxb-impl`).
Non vengono usate dipendenze esterne aggiuntive per la persistenza.
 
## Salvataggi di partita
 
I file di salvataggio vengono scritti in:
 
```
<user.home>/.tacticarpg/saves/<nome>.xml
```
 
Ogni file contiene lo stato completo della partita al momento del salvataggio:
- dimensioni e contenuto della GridMap con il tipo di ogni Tile
- lista di tutte le Unit con posizione, HP, team, classe e ActionState
- turno corrente e fase di gioco (PLAYER_TURN / ENEMY_TURN)
- contatore turni totali
Il campo `ActionState` è incluso nel salvataggio in modo che una partita
salvata a metà turno venga ripristinata esattamente nello stesso stato,
con le unità già mosse o esaurite correttamente.
 
### Esempio di file di salvataggio
 
```xml
<?xml version="1.0" encoding="UTF-8"?>
<gameState turn="3" phase="PLAYER_TURN">
  <units>
    <unit name="Guerriero" team="PLAYER" unitClass="WARRIOR"
          hp="90" row="2" col="3" actionState="MOVED"/>
    <unit name="Mago" team="PLAYER" unitClass="MAGE"
          hp="70" row="0" col="1" actionState="READY"/>
  </units>
  <map rows="8" cols="8">
    <tile row="1" col="2" type="FOREST"/>
    <tile row="3" col="5" type="MOUNTAIN"/>
  </map>
</gameState>
```
 
## Mappe predefinite
 
Le mappe sono file XML inclusi nelle risorse del progetto in:
 
```
src/main/resources/maps/
├── map_forest.xml   # griglia 8×8 con bosco e montagne
└── map_plains.xml   # griglia 6×6 tutto pianura
```
 
Ogni file mappa definisce:
- dimensioni della griglia (`rows`, `cols`)
- tipo di terreno per ogni cella non PLAIN (le celle non specificate sono PLAIN di default)
- posizioni e classi delle unità di spawn per entrambi i team
Le mappe vengono lette a runtime da `XmlMapRepository` tramite `getResourceAsStream`,
quindi funzionano correttamente anche all'interno del fat JAR distribuibile.
 
### Esempio di file mappa
 
```xml
<?xml version="1.0" encoding="UTF-8"?>
<map rows="8" cols="8">
  <tiles>
    <tile row="0" col="2" type="FOREST"/>
    <tile row="1" col="2" type="FOREST"/>
    <tile row="4" col="4" type="MOUNTAIN"/>
  </tiles>
  <spawns>
    <spawn row="0" col="0" unitClass="WARRIOR" team="PLAYER"/>
    <spawn row="0" col="1" unitClass="MAGE"    team="PLAYER"/>
    <spawn row="0" col="3" unitClass="ARCHER"  team="PLAYER"/>
    <spawn row="7" col="7" unitClass="WARRIOR" team="ENEMY"/>
    <spawn row="7" col="6" unitClass="MAGE"    team="ENEMY"/>
    <spawn row="7" col="4" unitClass="ARCHER"  team="ENEMY"/>
  </spawns>
</map>
```
 
## Separazione delle responsabilità
 
`XmlGameRepository` si occupa solo di leggere e scrivere file.
`GameStateXmlMapper` si occupa di tradurre tra oggetti di dominio e oggetti XML annotati con JAXB.
Questa separazione rispetta il principio SRP e rende entrambe le classi testabili in isolamento.