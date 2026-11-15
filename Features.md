# Implemented Features

## Core game
- Match on an NxM grid with different terrain types: PLAIN, FOREST (walkable), MOUNTAIN (obstacle)
- Three unit classes with balanced stats:
  - **Warrior** — 120 HP, range 3, melee attack
  - **Mage** — 70 HP, range 2, ranged attack and healing
  - **Archer** — 90 HP, range 3, ranged attack
- Alternating turn system: first the player, then the AI
- Each unit can move once and use one ability once per turn
- Exhausted units are visually marked with reduced opacity
## Per-unit action cycle
Each unit follows the cycle: `READY → MOVED → EXHAUSTED`
- **READY** — can move and use an ability
- **MOVED** — has moved, can still use an ability but cannot move again
- **EXHAUSTED** — has finished its actions for this turn

# State Diagram — ActionState

```mermaid
stateDiagram-v2
    [*] --> READY : turn start / resetForNewTurn()

    READY --> MOVED : onMoved()\n[only from READY]
    READY --> EXHAUSTED : onActed()\n[skips movement]

    MOVED --> EXHAUSTED : onActed()\n[uses ability]

    EXHAUSTED --> READY : resetForNewTurn()\n[start of next turn]

    READY --> READY : ❌ onMoved() from MOVED\nthrows IllegalStateException

    note right of READY
        The unit can move
        and use an ability
    end note

    note right of MOVED
        The unit can still
        use an ability
        but cannot move
    end note

    note right of EXHAUSTED
        The unit has finished
        its turn. No
        actions available
    end note
```


## Combat
- Three available abilities: melee attack, ranged attack, heal
- Damage is calculated based on the stats of the unit's class
- A defeated unit is removed from the map
## Artificial intelligence
- BFS pathfinding towards the nearest reachable enemy
- Attacks if an enemy is in range, otherwise ends the unit's turn
## Graphical interface
- Interactive map with clickable cells
- Highlighting of reachable cells and of the selected cell
- Side panel with stats and abilities of the selected unit
- Real-time battle event log
- "End turn" button that becomes enabled when all units have acted
## Map selection
- Start screen with a choice among the available maps
- Two built-in maps: `map_forest.xml` (8×8 with woods and mountains) and `map_plains.xml` (6×6 all plains)
## Saving and loading
- Saving and loading the game in XML format
- Saves preserve the complete state, including each unit's action cycle
- File menu with entries: New game, Save, Load, Exit
- Files are written to `~/.tacticarpg/saves/`
## End of game
- Automatic detection of victory and defeat
- Final screen with stats: turns played, enemy units defeated, allied units lost
- Button to replay the same map or return to the main menu
