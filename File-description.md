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

**SeaGridAdapter.cs: **
allows for the change in a sea grid view. After each turn the grid display changes and it is controlled by this function. 

**Ship.cs:**
contains the properties of the ship stored within this function. The properties such as name, size, number of hits taken, location etc.

**Shipname.cs:**
 stores the name of the different type of ships.

**Tile.cs:**
it is location on the grid, it can be occupied by the ship or can be left empty.

**Tileview.cs:**
 enables the player to see his board from above. It is changed every turn by the sea grid adapter. 

## Source Directory

**EndingGameController.cs :**  

Responsible for managing interactions at the end of the a game and present win/lose state on screen.

**DiscoveryController.cs :**  
  
Battle phase is handled by this controller in order to allow player's to make attacking actions and redraw screen while in action process.

**DeploymentController.cs :**  

Main controller that maintains and observes player's actions during deployment phase.

**Highscorecontroller.cs:**
 stores the highest score after each match that has been played. It also compares the recent value with the previous to make change in the high score.

**Menucontroller.cs:**
The control functions to select menus by mouse and to enter the menus in the game. Like main menu, settings and settings menu.

**UtilityFunctions.cs:**
 It contains a number of utility methods for playing and interacting with the mouse. 



