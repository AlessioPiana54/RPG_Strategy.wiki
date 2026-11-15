# Classes and Interfaces

## Package `model`

| Class / Interface | Kind | Responsibility |
|---|---|---|
| `Combatant` | interface | Common contract for any entity taking part in combat |
| `Unit` | class | Concrete combatant: position, class, team, HP and turn state |
| `ActionState` | enum | State of the unit in the current turn: READY, MOVED, EXHAUSTED |
| `UnitClass` | enum | Unit archetype with base stats: WARRIOR, MAGE, ARCHER |
| `Team` | enum | Team the unit belongs to: PLAYER or ENEMY |
| `GamePhase` | enum | Current battle phase: PLAYER_TURN, ENEMY_TURN, VICTORY, DEFEAT |
| `Ability` | sealed interface | Sealed contract for abilities: permits MeleeAttack, RangedAttack, HealAbility |
| `MeleeAttack` | final class | Melee attack with fixed damage and optional recoil |
| `RangedAttack` | final class | Ranged attack with configurable range |
| `HealAbility` | final class | Heals an allied unit, restoring a fixed amount of HP |
| `GridMap` | class | NxM game grid: holds the Tiles and manages unit placement |
| `GridMap.TileData` | inner class | DTO for JAXB serialization of tiles (row, col, type) |
| `Tile` | class | Single grid cell with a terrain type and an optional occupant |
| `TileType` | enum | Terrain type: PLAIN (walkable), FOREST (walkable), MOUNTAIN (obstacle) |
| `Position` | record | Immutable coordinate (row, col) with Manhattan distance |
| `PositionAdapter` | class | JAXB adapter to serialize the immutable `Position` record |
| `GameState` | class | Central battle state: map, units, current turn and phase |
| `ScenarioFactory` | final class | Builds an initial GameState from a deserialized XmlMap |

## Package `controller`

| Class / Interface | Kind | Responsibility |
|---|---|---|
| `GameController` | interface | Contract for all game actions (selection, movement, abilities, end turn) |
| `DefaultGameController` | class | Game logic implementation with support for undoing the last command |
| `MoveValidator` | class | Validates whether a unit can move or act based on its ActionState |
| `TurnManager` | class | Manages the activation order of units within a round |
| `BattleEngine` | class | Executes movement and abilities, computes outcomes and notifies registered observers |
| `GameCommand` | interface | Command pattern: encapsulates an executable and undoable action |
| `MoveCommand` | final class | Movement command: supports execute() and undo() |
| `AbilityCommand` | final class | Ability-use command: supports only execute() (HP effects cannot be undone) |
| `AIStrategy` | interface | Strategy pattern: contract for any opponent strategy |
| `SimpleAIStrategy` | class | Basic strategy with BFS pathfinding: moves each unit towards the nearest enemy and attacks |
| `GameEventListener` | interface | Combined observer extending UnitEventListener and TurnEventListener |
| `UnitEventListener` | interface | Observer for unit events: onUnitMoved, onUnitAttacked, onUnitDefeated |
| `TurnEventListener` | interface | Observer for turn changes: onTurnChanged |

## Package `view`

| Class / Interface | Kind | Responsibility |
|---|---|---|
| `MainView` | class | Root BorderPane layout: MenuBar, MapView, UnitInfoPanel, ActionBar |
| `MapSelectionView` | class | Initial map selection screen with the list of available maps |
| `MapView` | class | Clickable visual grid with overlays for reachable and targetable cells |
| `UnitInfoPanel` | class | Side panel with name, class, HP and ability buttons of the selected unit |
| `ActionBar` | class | Bottom bar with the "End turn" and "Undo" buttons and the event log |
| `EndGameView` | class | End-of-game screen with outcome, stats and Replay / Main menu buttons |
| `LoadDialog` | class | Load dialog with the list of saves and their last-modified date |
| `GameViewController` | class | Connects the view to the controller and implements GameEventListener to update the GUI |

## Package `persistence`

| Class / Interface | Kind | Responsibility |
|---|---|---|
| `Repository<T>` | interface | Generic contract for save, load, listSaves and delete |
| `MapRepository` | interface | Contract for loading maps and listing the available maps |
| `XmlGameRepository` | class | Implements Repository<GameState> with JAXB serialization in ~/.tacticarpg/saves/ |
| `XmlGameRepository.SaveEntry` | record | Information about a save: name and last-modified date |
| `XmlMapRepository` | class | Implements MapRepository by loading XML files from resources/maps/ |
| `SaveManager` | class | Persistence facade exposed to the view to save and load the current game |
| `MapLoadException` | class | Checked exception for errors while loading or parsing maps |
| `XmlMap` | class | Root JAXB DTO of a map file: rows, columns, tiles and spawns |
| `XmlTile` | class | JAXB DTO for a single tile in a map file |
| `XmlUnitSpawn` | class | JAXB DTO for a spawn position in a map file |

## Main class

| Class | Kind | Responsibility |
|---|---|---|
| `Main` | class | JavaFX entry point: builds the dependency graph and handles navigation between screens |


# Class Diagram (UML)

```mermaid
classDiagram
    %% ── INTERFACES AND ABSTRACTIONS ──────────────────────────────────────────

    class Combatant {
        <<interface>>
        +getName() String
        +getHp() int
        +getMaxHp() int
        +isAlive() boolean
        +getTeam() Team
    }

    class Ability {
        <<sealed interface>>
        +getName() String
        +getDescription() String
        +apply(Unit, Unit)
        +isValidTarget(Unit, Unit) boolean
    }

    class GameController {
        <<interface>>
        +startGame()
        +selectUnit(Position)
        +moveSelectedUnit(Position)
        +useAbility(Ability, Position)
        +endTurn()
        +getGameState() GameState
    }

    class GameCommand {
        <<interface>>
        +execute()
        +undo()
    }

    class AIStrategy {
        <<interface>>
        +playTurn(GameState, GameController)
    }

    class GameEventListener {
        <<interface>>
    }

    class UnitEventListener {
        <<interface>>
        +onUnitMoved(Unit, Position, Position)
        +onUnitAttacked(Unit, Unit, int)
        +onUnitDefeated(Unit)
    }

    class TurnEventListener {
        <<interface>>
        +onTurnChanged(Team, int)
    }

    class Repository {
        <<interface>>
        +save(T, String)
        +load(String) T
        +listSaves() List
        +delete(String)
    }

    class MapRepository {
        <<interface>>
        +loadMap(String) GameState
        +listAvailableMaps() List
    }

    %% ── MODEL ────────────────────────────────────────────────────────────────

    class Unit {
        -String name
        -UnitClass classeUnita
        -Team team
        -int hp
        -int maxHp
        -Position posizione
        -ActionState actionState
        -List~Ability~ abilita
        +onMoved()
        +onActed()
        +resetForNewTurn()
        +takeDamage(int)
        +heal(int)
        +useAbility(Ability, Unit)
    }

    class GameState {
        -GridMap mappa
        -List~Unit~ unita
        -int turnoCorrente
        -GamePhase fase
        +nextTurn()
        +checkVictory()
        +isOver() boolean
        +getUnitaVive(Team) List
    }

    class GridMap {
        -int righe
        -int colonne
        -Tile[][] griglia
        +getUnit(Position) Optional
        +placeUnit(Unit, Position)
        +removeUnit(Position)
        +isWalkable(Position) boolean
        +getAdjacentPositions(Position) List
    }

    class MeleeAttack {
        -String name
        -int danno
        -int contraccolpo
    }

    class RangedAttack {
        -String name
        -int danno
        -int gittata
    }

    class HealAbility {
        -String name
        -int quantitaCura
    }

    class ScenarioFactory {
        <<final>>
        +build(XmlMap)$ GameState
    }

    %% ── CONTROLLER ───────────────────────────────────────────────────────────

    class DefaultGameController {
        -GameState gameState
        -BattleEngine battleEngine
        -AIStrategy aiStrategy
        -TurnManager turnManager
        -MoveValidator moveValidator
        -Deque~GameCommand~ commandHistory
        -Unit selectedUnit
        +undoLastCommand() boolean
        +isEndTurnAvailable() boolean
    }

    class BattleEngine {
        -List~UnitEventListener~ unitListeners
        -List~TurnEventListener~ turnListeners
        +executeMove(Unit, Position, GridMap)
        +executeAbility(Unit, Ability, Unit, GridMap)
        +addListener(GameEventListener)
        +fireTurnChanged(Team, int)
    }

    class MoveValidator {
        +canMove(Unit, Position, GridMap) boolean
        +canAct(Unit) boolean
    }

    class TurnManager {
        +getCurrentTeam() Team
        +getCurrentUnit() Unit
        +nextUnit() Unit
        +resetTurn()
    }

    class MoveCommand {
        <<final>>
        -Unit unit
        -Position target
        -Position previousPosition
    }

    class AbilityCommand {
        <<final>>
        -Unit attacker
        -Ability ability
        -Unit target
    }

    class SimpleAIStrategy {
        -findBestMovePosition(Unit, Position, GridMap) Position
        -findOffensiveAbility(Unit, Unit, GridMap) Optional
    }

    %% ── PERSISTENCE ──────────────────────────────────────────────────────────

    class XmlGameRepository {
        -Path savesDir
        +save(GameState, String)
        +load(String) GameState
        +listSaveEntries() List
        +getContext()$ JAXBContext
    }

    class XmlMapRepository {
        +loadMap(String) GameState
        +listAvailableMaps() List
    }

    class SaveManager {
        -XmlGameRepository repository
        -GameController controller
        +save(String)
        +load(String) GameState
        +listSaveEntries() List
    }

    %% ── RELATIONSHIPS ────────────────────────────────────────────────────────────

    Combatant <|.. Unit
    GameController <|.. DefaultGameController
    GameCommand <|.. MoveCommand
    GameCommand <|.. AbilityCommand
    AIStrategy <|.. SimpleAIStrategy
    GameEventListener --|> UnitEventListener
    GameEventListener --|> TurnEventListener
    Repository <|.. XmlGameRepository
    MapRepository <|.. XmlMapRepository
    Ability <|.. MeleeAttack
    Ability <|.. RangedAttack
    Ability <|.. HealAbility

    DefaultGameController --> BattleEngine
    DefaultGameController --> MoveValidator
    DefaultGameController --> TurnManager
    DefaultGameController --> AIStrategy
    DefaultGameController --> GameState

    BattleEngine --> UnitEventListener
    BattleEngine --> TurnEventListener

    GameState --> GridMap
    GameState --> Unit
    Unit --> Ability
    Unit --> ActionState
    Unit --> UnitClass
    Unit --> Team
    GridMap --> Tile

    SaveManager --> XmlGameRepository
    SaveManager --> GameController
    XmlMapRepository --> ScenarioFactory
```
