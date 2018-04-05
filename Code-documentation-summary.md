# Code documentation summary. #
<br>
**DeploymentController.vb**
* A module called DeploymentController which is meant to control the players actions during the deployment phase.
* Features a public sub HandleDeploymentInput which handles the deployment phase. Explains this is used for placing and confirming the ships placement.
* Features a private sub DoDeployClick which helps with deploying ships on the grid. Has minor explanations for code.
* Features a public sub DrawDeployment which is said to show the grid and the ships the player can deploy. Has unused/alternate code left in the code as a comment.
* Has a private function which is used to select ships from the selection panel.
Code gives a very brief summary with what is happening and isn’t not explained very well. <br>
**DiscoveryController.vb**
* A module called DiscoveryController which detects inputs during the discovery phase, which is attacking using left mouse click and looking at the game menu via esc key.
* Features a module DoAttack which is responsible for attacking the location the mouse is over, explains that two lines of code are used to calculate the row and columns the mouse is in.
* Has a public sub which “draws the game during the attack phase”? This sub only contains the summary quoted before when it comes to documentation.
Code once again gives a very brief summary with what is happening and isn’t not explained very well.<br>
**EndingGameController.vb**
* A module called EndingGameController which the documentation claims is used for handing interactions at the end of the game.
*Has a sub DrawEndofGame which is told to show if the player wins or loses.
* Features a sub HandleEndOfGameInput which it says is only used to handle an interaction with the player to “read in highSwinGame” likely to mean high scores.
The code only has very small summaries of it’s module and subs and has no documentation within them. However they are rather simple and wouldn’t require much documentation to being with.<br>
**Gamecontroller.vb**
* A module which is said to be responsible for controlling the game by managing user input and showing what is happening.
* Has a public read only property called CurrentState which “returns the state of the game” and shows “which screen is being used”.
* Has a public read only property named HumanPlayer which “returns the human player”? It may mean gives he turn back to the player.
* Has a public read only property named ComputerPlayer which “returns the computer player”.
* Features a private sub called New which quits the game if the go to the menu?
* Has a public sub called StartGame creates an AI based on the AI player settings.
* Has a sub called Endgame which is responsible for making sure that the previous game is not looked upon when a new game is created.
* Contains a private sub GridChanged which checks for changes in the game and changes the graphics accordingly
* Has two private subs PlayHitSequence and PlayMissSequence which have no documentation at all. However, they are rather self-explanatory.
* Has a private sub AttackCompleted which is responsible for checking if attacks have finished as well as displaying the player a message, playing sounds and displaying new visual information.
* Has a public sub Attack that gets the player to attack the chosen row and column as well as checking the result of said attack
* Has a Private sub CheckAttackResult, which checks attacks and ends the game if it results in a game over.
* Contains a public sub “Handles the user Swingame”? This reads inputs and turns them into actions, and actions depend on the current state of the game.
* Contains a public sub DrawScreen which is said to be responsible for drawing the game screen.
* Contains a public sub SwitchState which is said to be responsible for changing the state of the game.
* Contains a public sub EndCurrentState which returns the state to the previous one.
* Has a public sub SetDifficulty which sets the difficulty for the next game.
Contains a lot of small subroutines, while most are poorly explained one can get a rough idea using given summaries and looking at nearby code.<br>
**Gamelogic.vb**
* A module GameLogic, which contains the main sub which simply calls a handful of other subs with self-explanatory names.
Code documentation is somewhat redundant and too basic, not every thing is explained however some things have meaning less explanations.<br>
**GameResources.vb**
* A module called Gameresources which has no explanation describing the module unlike most other modules, however one can guess that this module is responsible for managing resources used within the game. 
* Within the Private Sub LoadImages each section is categorized via comments.
* Explains that public functions GameFont, GameImage, GameSound, GameMusic all get fonts, images sounds and music respectively from the Resources.
* Numerous subroutines have no documentation at all and a few also have unused code left as comments.
A module with many small subroutines undocumented.<br>
**GameState.vb**
* Contains the Public Enumeration Gamestate. Explains what the gamestate is used for and what It does, “used to control the actions and view displayed to the player”.
* Explains all 8 game states with comments.<br>
**HighscoreController.vb**
* A module called HighScoreController which is explained to be responsible for collecting and showing high score data.
* While summaries are brief and give someone a basic understanding of what each subroutine does.<br>
**MenuController.vb**
* A module which handles drawing and reacting to user’s inputs within menus.
* Every subroutine has been given a summary here however the larger more complex subroutines should have more clarification within the code.
* Some subroutines contain unused code.<br>
**UtilityFunction.vb**
* A module containing methods for drawing and interacting with the mouse.
* Some sub routines have no explanations to them, summaries are minimal and only say what the code does for the most part.
* Unused code is left as comments again.
Overall most subroutines are explained very briefly, however most don’t provide much insight in how the code actually works.
