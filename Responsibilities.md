# System Responsibilities

The system is divided into four main areas of responsibility, organized into separate packages with no circular dependencies.

## Model — domain representation
Contains the game entities: units, map, abilities, game state.
It does not depend on any other package of the project.
No model class knows about JavaFX or the persistence logic.

## Controller — application logic
Coordinates player and AI actions, validates moves,
manages the turn cycle and notifies the view through events.
It depends only on the model, never on the view or on persistence.

## View — graphical interface
Displays the game state and collects player input.
It depends on the controller through an interface, not on the concrete class.
It contains no game logic: everything is delegated to the controller.

## Persistence — reading and writing data
Handles saving games and loading maps in XML.
It depends only on the model, to know what to serialize.
The controller depends on the `Repository` and `MapRepository` interfaces,
not on the concrete XML implementations.

## Package dependencies

```
view  ──►  controller  ──►  model  ◄──  persistence
```

The arrow means "depends on". The model depends on nothing,
the controller depends neither on the view nor on persistence,
and the view and persistence both depend only on the model and the controller.
