# Classes Description 
__________________________________________________________________________________

## Model Directory
**BattleShipsGame.cs :**  

Initial starting point of the game that allows player ships to be deployed before game starts and allow players tto swap turns in shooting.

**AttackResult.cs :**  

Provides end result after a shot has been fired.

**AIPlayer.cs :**  

Kind of player that can readily deploy ships and generate coordinates and shoot at tiles.

**AIOption.cs :**  

Marking AI difficulty level - Easy, Medium, Hard.

**AIMediumPlayer.cs :**  

Kind of AI player that only tries to shoot and kill once it has locks an enemy ship.

**AIHardPlayer.cs  :**  

Kind of AI player that determines ship locations and try to shoot at certain direction with a purpose of destroying the other ships.

## Source Directory

**EndingGameController.cs :**  

Responsible for managing interactions at the end of the a game and present win/lose state on screen.

**DiscoveryController.cs :**  
  
Battle phase is handled by this controller in order to allow player's to make attacking actions and redraw screen while in action process.

**DeploymentController.cs :**  

Main controller that maintains and observes player's actions during deployment phase.





