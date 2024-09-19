This first diagram represents a situation who a user want to deplace a piece on the board.
He start by give coordinates of piece to the GameMaster. Next, the GameMaster verify if this coordinates are valid.

If it is true, he call IMoveManager to check if the request movement is possible. 
If is possible, the IMoveManager realize the deplacement, else GameMaster asks at the user the move again.

So, at the end of each movement, IVictoryManager it's called by GameMaster to check if the victory conditions are met or not.

This cycle is repeat while this conditions are not met.

![image](Images/Diagrammes/DIAGRAMME_DE_SEQUENCE.png)
![image](Images/createGameDiagram.png)
