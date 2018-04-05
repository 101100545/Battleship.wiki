Need a list of all the files, and what each file is for (description). Are some files (code or resources) not being used or not needed?

# Source Code
**DeploymentController.vb**

The Deployment controller is used to control the player’s actions during the deployment stage, including the selecting the various ships and placing them on the grid provided. 

**DiscoveryController.vb**

This code is used in the state where the either player is in the attack state of the game, in this state the game needs to know where the mouse is to be able to accurately select the grid tile the player wants to attack. 

**EndingGameController.vb**

This code is responsible for any interactions at the end of the game, showing if you win/lose and then direct the user to view the score. 

**GameController.vb**

Responsible for managing user input and the display state of the game (so what you see is what you get, e.g. main menu state, the user see options and display of a main menu). 

**GameLogic.vb**

This code is used to begin the game, when the game launches, it'll create the screen, load appropriate resources and keep the game running until the player requests to quit the game. 

**GameResources.vb **

This part of the code is responsible for the loading and importing of sounds and images for the game to use. 

**GameState.vb**

This part of the code is used to check what part of the game the player is currently viewing, e.g. if the player is on the main menu, it will call for Viewing Game Menu.

**HighScoreController.vb**

This part of code basically is in charge of displaying game scoring data and collecting high score data. 

**MenuController.vb**

The menu controller handles the drawing and user interactions from the menus of the game. So it draw the menu, what goes on the menu screen that the user will see and the interactions each menu options will link to. 

**UtilityFunctions.vb**

The utility functions are responsible for the utilities the game needs for drawing and interacting with the mouse. 

# Model Codes
**AIHardPlayer.vb**

This code is responsible for the setting for the AI player. This code creates the behaviour when the AI has found at least two tiles of a battleship, it will “know” the ship’s location and continue to destroy the battleship until it is destroyed. If the AI misses and the battleship is not destroyed, it will go the opposite direction to finish destroying the battleship. 

**AIMeduimPlayer.vb**

This code is responsible for the setting for the AI player. This code creates the behaviour when the AI has found a battleship tile it will try and destroy it. The difference between AIHardPlayer and AIMeduimPlayer is that, this behaviour, the AI is still searching for the location of the battleship and is less aggressive. 

**AIOption.vb**

This code is responsible for setting the AI difficulty and how it plays against the player. 

**AIPlayer.vb**

This code is responsible for the setting for the AI player. This code creates the behaviour where the AI is at the state of locating the opponent’s battle ships, at this behaviour the AI is passive and has the functions to generate coordinates and shoot at tiles. 

**AttackResult.vb**

This code is responsible for taking in the result of the end of each move each player does. Whether the player hits or misses a ship.

**BattleShipsGame.vb**

This code is responsible for setting the game once it starts. The code makes sure to add the players into the game, all ships on both sides have been placed before beginning, take turns and checks if all of a player’s ships are destroyed. 

**Direction.vb**

This code is responsible for the orientation which the player can place/rotate their ships. 

**ISeaGrid.vb**

This code is responsible for setting each player to have a “read-only” interface of the opponent’s grid, allowing each player to see and attack their opponent’s grid. The read only grid code allows the players to see both sides of the grid (their own and the opponent’s) but are not able to view the opponent’s battleship locations. 

**Player.vb**

This code is responsible for allowing the player to view their own grid, see the enemy’s grid but without the location of their battleship placements. This code also checks if the player has deployed all ships or if all ships have been destroyed.

**ResultOfAttack.vb**

This code is responsible for the outcome of each move the player makes when selecting a tile. This includes if the chosen tile of the attack is a hit, miss, destroys a ship, has been a tile that has been already been shot at or if the last hit was the last ship to go down and resulting in a game over.  

**SeaGrid.vb**

This code is responsible for the creation of the sea grid board after the ships are deployed. Although there is already a code for the creation of the grid board, this code is used in conjunction with the SeaGridAdaptor to hide the positioning of the deployed ships. 

**SeaGridAdaptor.vb**

This code is responsible for changing the tile of the sea grid visual aspect. When a ship is presented it changed the view of the tile into a ship tile. 

**Ship.vb**

This code is responsible for setting the values and other information that each ship needs to know about itself. This code extends from, knowing it’s ship name, size, number of hits taken and the location the ship has been placed on the grid board. 

**ShipName.vb**

This code responsible for setting the names for each deployable ship. 

**Tile.vb**

This code is responsible for setting the tiles to know information about itself. TIle can know its location on the grid board, if the tile has been shot at before or if there is a ship located on it. 

**Tileview.vb**

This code is responsible for setting what the opponent sees when they hit or miss on a tile, if the player hits a ship the ship part that was hit will show, and for both players the grid tiles will show the players a sea like location divided between tiles (but on each player’s individual grid board will also show their ships). 
