# Data Organization and Persistence

## Data format

All project data is serialized to XML via JAXB
(`jakarta.xml.bind-api` + `com.sun.xml.bind:jaxb-impl`).
No additional external dependencies are used for persistence.

## Game saves

Save files are written to:

```
<user.home>/.tacticarpg/saves/<name>.xml
```

Each file contains the complete game state at the moment of saving:
- size and content of the GridMap, with the type of each Tile
- list of all Units with position, HP, team, class and ActionState
- current turn and game phase (PLAYER_TURN / ENEMY_TURN)
- total turn counter

The `ActionState` field is included in the save so that a game
saved mid-turn is restored in exactly the same state,
with units that have already moved or are exhausted correctly preserved.

### Example save file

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

## Built-in maps

Maps are XML files included in the project resources at:

```
src/main/resources/maps/
├── map_forest.xml   # 8×8 grid with woods and mountains
└── map_plains.xml   # 6×6 grid, all plains
```

Each map file defines:
- grid size (`rows`, `cols`)
- terrain type for each non-PLAIN cell (unspecified cells default to PLAIN)
- positions and classes of the spawned units for both teams

Maps are read at runtime by `XmlMapRepository` via `getResourceAsStream`,
so they also work correctly inside the distributable fat JAR.

### Example map file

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

## Separation of responsibilities

`XmlGameRepository` only takes care of reading and writing files.
`GameStateXmlMapper` takes care of translating between domain objects and JAXB-annotated XML objects.
This separation follows the SRP principle and makes both classes testable in isolation.
