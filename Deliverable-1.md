### ECSE223_GROUP9_Deliverable1

The overall Quoridor system acts as containment for all the classes, hence allowing us to store all past games and access them.

To start off, each game has one board, therefore linking the `Game` class to the `Board` class on a 1 to 1 relation. A game also contains two to four players. Hence, the `Game` class is connected to the `Player` class, referencing which players are currently playing. In addition, we added another association between the `Game` and `Player` to set one of the current players as the winner. These players are identified by their username. A player can either create a new username or choose an existing one from previous games. Thus linking the `Player` class to the `Username` class.

Additionally, the `Game` class contains a list of all the `Move` instances that were made within the allotted time. It also contains an enum that will indicate the result of the game whether each user lost, drew or won.

The `Move` class are records of in-game actions, it is associated to the `Position` class in order to record the new position of the specific `GamePiece`. Subclass `PawnMove` accounts for movement of a singular `Pawn` instance, `PawnMove` is additionally linked to `Position` in order to record the start position (which a wall does not have). The second subclass `WallPlacement` is in charge of placing a `Wall` onto the game `Board`, and picking it up (undo Wall).
	
The `Board` class regulates the `PawnMove` and `WallPlacement` classes, in order to prevent the players from making illegal moves; hence, it is associated with the `GamePiece` class, to know the position of the pieces currently on the board. 

`GamePiece` is a class that regroups all game pieces present on the board. Being an abstract class, only its subclasses `Wall` or `Pawn` can be instantiated.

![UML Diagram](https://user-images.githubusercontent.com/43153132/65825939-007b0e80-e24b-11e9-985b-0ea488852595.jpg)