<h1>Welcome to the BattleShips Wiki!</h1>

<h2>Team and Title</h2>
<table>
<tr><th>Name</th><th>Student ID</th></tr>
<tr><td>Huynh Minh</td><td>2083167</td></tr>
<tr><td>Lai Hoang Thanh Nguyen</td><td>4943910</td></tr>
<tr><td>Nguyen Anh Tu</td><td>1778064</td></tr>
</table>

<h2>List of functional issues</h2>

<ul>
	<li>Issue 1: the ship locates wrong position with mouse clicked position. </li>
	<li>Issue 2: Ship will be disappeared when it is moved to location where another ship is locating. </li>
	<li>Issue 3: Changing Ship Direction when clicking Arrow buttons. Don't need to move other place to change the  direction.</li>
	<li>Issue 4: not correct sound when hit the sound.</li>
</ul>

<h2>List of all the files</h2>
<p>DeploymentController.cs: controls the players actions during the deployment phase.</p>
<li>Involves selecting the ships, deloying ships, changing the direction of the ships to add, randomising deployment, end then ending deployment
<li>Draws the deployment screen showing the field and the ships that the player can deploy.</li>

<p>DiscoveryController.cs: The battle phase is handled by the DiscoveryController. Include:</p>
<li>Attack the location that the mouse if over.</li>
<li>Draws the game during the attack phase.</li>

<p>EndingGameController.cs: Responsible for managing the interactions at the end. Include:</p>
<li>Draw the end of the game screen, shows the win/lose state</li>
<li>Handle the input during the end of the game. Any interaction will result in it reading in the high SwinGame.</li>

<p>GameController: responsible for controlling the game, managing user input, and displaying   the current state of the game. Include:</p>
<p>GameLogic: Load the Game</p>
<p>GameReousrces: Load the resources for the game. Include:</p>
<li>Screen</li>
<li>Introduce</li>
<li>Message</li>
<li>Font</li>
<li>Music</li>
<li>Color</li>
<li>Image</li>

<p>GameState.cs: Represent the state of the Battleships game play. This is used to control the actions and view displayed to the player. Include:</p>
<li>Viewing score.</li>
<li>Setting menu.</li>
<li>Score.</li>
<li>Player win or lose.</li>

<p>HighScoreController: Controls displaying and collecting high score data.</p>
<li>Used to keep the name and score of the top players together.</li>
<li>Loads and Save the scores from the highscores text file.</li>
<li>Draws the high scores to the screen.</li>

<p>MenuController: The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.</p>

<p>Utility Functions: This includes a number of utility methods for drawing and interacting with the Mouse.</p>
<li>Draws a large field using the grid and the indicated player's ships.</li>


<h2>List of any files not being used</h2>