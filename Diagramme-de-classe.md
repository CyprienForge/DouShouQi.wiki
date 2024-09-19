**To improve visibility into this diagram, we chose not to indicate packages here but, there is package diagram into this wiki**


We advise you to consult the class diagram with persistance directly.

![image](Images/Diagrammes/diagramme_de_classes.PNG)


```plantuml
hide circle
allowmixing
skinparam classAttributeIconSize 0
skinparam classBackgroundColor #ffffb9
skinparam classBorderColor #800000
skinparam classArrowColor #800000
skinparam classFontColor #black
skinparam classFontName Tahoma
@startuml
Class Plateau {
    # AddAnimal(x : int, y : int, a : Animal) : bool
    # RemoveAllAnimals() : void
    + IsNextRiver(x : int, y : int) : bool
    + IsRiver(x : int, y : int) : bool
    + IsTrap(x : int, y : int) : bool
    + IsDen(x : int, y : int) : bool
    + IsAdjacentCase(x : int, y : int, x2 : int, y2 : int) : bool
    + IsDiagonalDeplacementOnRiver(x : int, y : int, x2 : int, y2 : int) : bool
    + IsRathOnPath(x : int, y : int, x2 : int, y2 : int) : bool
    + IsElephantAtExit(int rowStart, int colStart, int rowDest, int colDest) : bool
}

Class Case {
	+/ bool : IsOccupied
}

Enum Ground <<Enum>> {
	NONE = 0
    RIVER = 1
    TRAP = 2     
    DEN = 3
}

Class Animal {
	+/int : Id {readOnly}
	+/int : Strength {readOnly}
	+/bool : JumpRiver {readOnly}
	+/bool : WalkRiver {readOnly}
}

Class Player {
	+/int : Id {readOnly}
	+/String : Name {readOnly}
}

Interface IGameManager <<Interface>> {
	+ CreateGame(namePlayer1 : string, namePlayer2 : string) : void
	+ ChangeCurrentPlayer() : void
	+ SelectPlayer(namePlayer1 : ref string, namePlayer2 : ref string) : void
	+ SelectMove(rowStart : ref int, colStart : ref int, rowDest : ref int, colDest : ref int) : void
    + CheckMove(rowStart : ref int, colStart : ref int, rowDest : ref int, colDest : ref int, currentPlayer : Player, board : Plateau, errorMessage : ref string) : bool
    + MoveAnimal(rowStart : ref int, colStart : ref int, rowDest : ref int, colDest : ref int, currentPlayer : Player, board : Plateau) : bool
    + IsGameOver(player1 : Player, player2 : Player, board : Plateau) : bool
}

class GameMaster {

}

Interface IMoveManager <<Interface>> {
+ CheckMove(rowStart : ref int, colStart : ref int, rowDest : ref int, colDest : ref int, currentPlayer : Player, board : Plateau, errorMessage : ref string) : bool
+ MoveAnimal(rowStart : ref int, colStart : ref int, rowDest : ref int, colDest : ref int, currentPlayer : Player, board : Plateau) : bool
}

class MoveMaster {

}

Interface IVictoryManager <<Interface>> {
	+IsGameOver(player1 : Player, player2 : Player, board : Plateau) : bool
}

class VictoryConditions {

}

class EventArgs {
}

class BoardChangedEventArgs <<event>> {
	
}

class PlayersSelectFailedEventArgs <<event>> {
	+/String : ErrorMessage {readonly}
}

class SelectMoveFailedEventArgs <<event>> {
	+/String : ErrorMessage {readonly}
}

class ValueSelectingEventArgs <<event>> {
	+/String : Message {readonly}
}


Plateau *--> "+/Cases *" Case
Case --> "+/GroundType 1" Ground
Case --> "+/Inhabitant 0,1" Animal
Case --> "+/Habitant 0,1" Player
Animal --> "+/PlayerOwner {readOnly} , 1" Player
IGameManager --> "+/CurrentPlayer , 1"Player
IGameManager --> "+/Player2 , 1" Player
IGameManager --> "+/Player1 , 1" Player
IGameManager --> "+/Board , 1" Plateau
IGameManager --> "-/ MoveManager {readOnly} , 1" IMoveManager
IGameManager --> "-/ VictoryManager {readOnly} , 1" IVictoryManager
GameMaster ..|> IGameManager
MoveMaster ..|> IMoveManager
VictoryConditions ..|> IVictoryManager
ValueSelectingEventArgs --|> EventArgs
SelectMoveFailedEventArgs --|> EventArgs
PlayersSelectFailedEventArgs --|> EventArgs
BoardChangedEventArgs --|> EventArgs
BoardChangedEventArgs --> "+/ Board , 1" Plateau
@enduml