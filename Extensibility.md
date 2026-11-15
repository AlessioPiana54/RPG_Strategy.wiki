# Extensibility

The project is designed to be extended without modifying existing code,
following the Open/Closed principle.

## New abilities

Implement the `Ability` interface with the `getName()`, `getDescription()`
and `apply(Unit source, Unit target)` methods, then register the new class in the `JAXBContext`
via `@XmlSeeAlso` in `Unit`. No changes to `BattleEngine` or the controller are needed.

## New AI strategy

Implement the `AIStrategy` interface with the `playTurn(GameState, GameController)` method
and pass the new implementation to the `DefaultGameController` constructor.
`SimpleAIStrategy` can coexist without conflicts.

## New save format

Implement the `Repository<GameState>` interface (for example for an SQLite database)
and pass the new implementation through the `SaveManager` constructor.
`XmlGameRepository` is left untouched.

## New maps

Add an XML file to `src/main/resources/maps/` following the existing schema.
`XmlMapRepository` automatically detects new files through `listAvailableMaps()`
without any code change.

## New terrain types

Add a value to the `TileType` enum. `GridMap` and `MapView` iterate over tiles
without knowing their type by name, so they update automatically.
The only required change is adding the corresponding color in `MapView`.

## Web or mobile interface

The `controller` package has no JavaFX dependencies: it can be reused directly
on a Spring Boot backend or exposed through a REST API.
It would be enough to create a new `GameEventListener` implementation that sends
updates over WebSocket instead of updating the GUI.

## Multiplayer

`TurnManager` is already separated from the player input logic.
Adding a second, remote `GameController` that receives commands over the network
would require no changes to the model or to `BattleEngine`.
