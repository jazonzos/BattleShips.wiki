<h1>Welcome to the BattleShips Wiki!</h1>

<h2>Team and Title</h2>
<table>
<tr><th>Name</th><th>Student ID</th></tr>
<tr><td>Huynh Minh</td><td>2083167</td></tr>
<tr><td>Lai Hoang Thanh Nguyen</td><td>4943910</td></tr>
<tr><td>Nguyen Anh Tu</td><td>1778064</td></tr>
</table>

<h2>List of functional issues</h2>
<h4>Sprint Backlog 1</h4>
<ul>
	<li>
		Issue 1: the ship locates wrong position with mouse clicked position. <br/><br/>
	</li>
	<li>
		<strong>Issue 2:</strong> Ship will be disappeared when it is moved to location where another ship is locating. <br />
		<strong>Solution:</strong> 	If a ship is moved to a location where other ship is locating, the ship location will be stored to keep the previous location. <br />
		<strong>Code:</strong><br/>
		<strong>SeaGrid.cs</strong><br />
		<pre><code>
    private void AddShip(int row, int col, Direction direction, Ship newShip, Direction? oldDirection = null, int oldRow = -99, int oldCol = -99)
	{
		try {
			int size = newShip.Size;
			int currentRow = row;
			int currentCol = col;
			int dRow = 0;
			int dCol = 0;

            if (direction == Direction.LeftRight)
            {
                dRow = 0;
                dCol = 1;
            }
            else if (direction == Direction.UpDown)
            {
                dRow = 1;
                dCol = 0;
            }

			//place ship's tiles in array and into ship object
			int i = 0;
			for (i = 0; i <= size - 1; i++) {
				if (currentRow < 0 | currentRow >= Width | currentCol < 0 | currentCol >= Height) {
					throw new InvalidOperationException("Ship can't fit on the board");
				}

				_GameTiles[currentRow, currentCol].Ship = newShip;

				currentCol += dCol;
				currentRow += dRow;
			}
            //@Lai Hoang Thanh Nguyen 16/09/2015 
            //fixed error wrong passing row and col variables
			newShip.Deployed(direction, row, col);
		} catch (Exception e) {
            //@Issue2 @LaiHoang Thanh Nguyen 16/09/2015 re-generate old position instead of deleting a new wrong position. 
            if (oldRow != -99 && oldDirection != null)
            {
                newShip.Remove();
                AddShip(oldRow, oldCol, oldDirection.Value, newShip); 
            }
            else
            {
                newShip.Remove();
            }
                //if fails remove the ship
            throw new ApplicationException(e.Message);

		} finally {
			if (Changed != null) {
				Changed(this, EventArgs.Empty);
			}
		}
	}
	
	public void MoveShip(int row, int col, ShipName ship, Direction direction)
	{
		Ship newShip = _Ships[ship];
        //@Issue2 @Lai Hoang Thanh Nguyen 16/09/2015 keep old position when ship location having error
        int oldRow = newShip.Row;
        int oldColumn = newShip.Column;
        Direction oldDirection = newShip.Direction;
        newShip.Remove();
		AddShip(row, col, direction, newShip, oldDirection, oldRow, oldColumn);
	}
	</code></pre>
	</li>
	<li><strong>Issue 3</strong>: Changing Ship Direction when clicking Arrow buttons. Don't need to move other place to change the  direction. <br/>
	<strong>Solution:</strong> 	Add a function to handle changeing ship direction. <br />
		<strong>Code:</strong><br/>
		<strong>DevelopmentController.cs</strong><br />
		<pre><code>
			
			private static void DoChangeDirection()
			{
				try
				{
					HumanPlayer.PlayerGrid.ChangeShipDirection(_selectedShip, _currentDirection);
				}
				catch (Exception ex)
				{
					Audio.PlaySoundEffect(GameSound("Error"));
					Message = ex.Message;
				}
			}
		</code></pre> <br />
		<strong>SeaGrid.cs</strong><br />
		<pre><code>
			 public void ChangeShipDirection(ShipName ship, Direction direction)
			{
				Ship newShip = _Ships[ship];
				int oldRow = newShip.Row;
				int oldColumn = newShip.Column;
				Direction oldDirection = newShip.Direction;
				newShip.Remove();
				AddShip(oldRow, oldColumn, direction, newShip, oldDirection, oldRow, oldColumn);
			}
		</code></pre>
	</li>
	<li><strong>Issue 4:</strong> not correct sound when hit the sound. (8 Hours)</li>
<p><strong>Solution:</strong> There are no Siren.wav file, have to put a new file to sounds folder.
GameResources.cs
<pre><code>
	private static void LoadSounds()
	{
		NewSound("Error", "error.wav");
		NewSound("Hit", "hit.wav");
		NewSound("Sink", "sink.wav");
		NewSound("Siren", "siren.wav");
		NewSound("Miss", "watershot.wav");
		NewSound("Winner", "winner.wav");
		NewSound("Lose", "lose.wav");
	}
</pre></code>

[[Images/Folder.png]]
</p>

</ul>
<br />
<h4>Sprint Backlog 2</h4>
<ul>
	<li>
		<strong>Issue 5:</strong>  Play a new game during playing. Add a new button like reset which allows users can play a new game so they don't have to wait until the game is finished. The score is still keep until they lose. (5 Hours). <br/><br/>
	</li>
	<li>
		<strong>Issue 6:</strong>  Issue 6: move the winner and loser into the middle of the game application, at the moment they are in the bottom of the app. (5 hours). <br/><br/>
		<p><strong>Solution:</strong> Change location of the texts.  </p>

		<pre><code>
	public static void DrawEndOfGame()
	{
		DrawField(ComputerPlayer.PlayerGrid, ComputerPlayer, true);
		DrawSmallField(HumanPlayer.PlayerGrid, HumanPlayer);
	///Fix Win/Lose Notitication
		if (HumanPlayer.IsDestroyed) {
			SwinGame.DrawTextLines("YOU LOSE!", Color.Red, Color.Transparent, 
									GameFont("ArialLarge"), FontAlignment.AlignCenter, 150, 150,
				 					(SwinGame.ScreenWidth()/2), (SwinGame.ScreenHeight()/2));
		} else {
			SwinGame.DrawTextLines("YOU WIN!", Color.Green, Color.Transparent, 
									GameFont("ArialLarge"), FontAlignment.AlignCenter, 150, 150, 
									(SwinGame.ScreenWidth()/2), (SwinGame.ScreenHeight()/2));
		}
	}
		</code></pre>
	</li>


	<li>
		<strong>Issue 7:</strong> Issue 7: Enter the name when the game finished | Save to text file. <br />
		<strong>Solution:</strong> Call  SaveScores() function. <br />
		<strong>Code:</strong><br/>
		<strong>HighScoreController.cs</strong><br />
		<pre><code>
			public static void ReadHighScore(int value)
			{
				const int ENTRY_TOP = 500;
		
				if (_Scores.Count == 0)
					LoadScores();
		
				//is it a high score
				if (value > _Scores[_Scores.Count - 1].Value) {
					Score s = new Score();
					s.Value = value;
		
					AddNewState(GameState.ViewingHighScores);
		
					int x = 0;
					x = SCORES_LEFT + SwinGame.TextWidth(GameFont("Courier"), "Name: ");
		
					SwinGame.StartReadingText(Color.White, NAME_WIDTH, GameFont("Courier"), x, ENTRY_TOP);
		
					//Read the text from the user
					while (SwinGame.ReadingText()) {
						SwinGame.ProcessEvents();
		
						DrawBackground();
						DrawHighScores();
						SwinGame.DrawText("Name: ", Color.White, GameFont("Courier"), SCORES_LEFT, ENTRY_TOP);
						SwinGame.RefreshScreen();
					}
		
					s.Name = SwinGame.TextReadAsASCII();
		
					if (s.Name.Length < 3) {
						s.Name = s.Name + new string(Convert.ToChar(" "), 3 - s.Name.Length);
					}
		
					_Scores.RemoveAt(_Scores.Count - 1);
					_Scores.Add(s);
					_Scores.Sort();
					//@Issue7 @Lai Hoang Thanh Nguyen 30/09/2015 call SaveScore function to save update score to txt files
					SaveScores();
					EndCurrentState();
				}
			}
	</code></pre>
	</li>
</ul>
<h4>Sprint Backlog 3</h4>
<ul>
	<li>
		<strong>Issue 5:</strong>  Play a new game during playing. Add a new button like reset which allows users can play a new game so they don't have to wait until the game is finished. The score is still keep until they lose. (5 Hours). <br/><br/>
	</li>
	<li>
		<p><strong>Issue 8:</strong> AI Level Problem. There are there level of the game included Easy, Medium and Hard but it doesn't work.  </p>

<p><strong>Solution:</strong> Edit the file MenuController.cs player can choose right level. Edit file GameController.cs supplement Easy Level. Finally, Creating new file AIEasyPlayer.cs that all shot that are taken are random.</p>

MenuController.cs
<pre><code>
//Levels in the Menu
	private static void PerformSetupMenuAction(int button)
	{
		switch (button) {
			case SETUP_MENU_EASY_BUTTON:
				SetDifficulty(AIOption.Easy);
				break;
			case SETUP_MENU_MEDIUM_BUTTON:
				SetDifficulty(AIOption.Medium);
				break;
			case SETUP_MENU_HARD_BUTTON:
				SetDifficulty(AIOption.Hard);
				break;
		}
		//Always end state - handles exit button as well
		EndCurrentState();
	}
</code></pre>


GameController.cs
<code><pre>
//Set Easy Level
		switch (_aiSetting) {

			case AIOption.Easy:
				_ai = new AIEasyPlayer(_theGame);
                break;
			case AIOption.Medium:
				_ai = new AIMediumPlayer(_theGame);
                break;
			case AIOption.Hard:
				_ai = new AIHardPlayer(_theGame);
                break;
			default:
				_ai = new AIHardPlayer(_theGame);
                break;
		}

</code></pre>

AIEasyPlayer.cs
<pre><code>

using Microsoft.VisualBasic;
using System;
using System.Collections;
using System.Collections.Generic;
// using System.Data;
using System.Diagnostics;

/// <summary>
/// EasyAIPlayer is a type of AIPlayer. All shot that are taken are random
/// shot generated witht the GenerateCoords
/// </summary>

[Serializable]
public class AIEasyPlayer : AIPlayer
{
	/// <summary>
	/// Private enumarator for AI states.
	/// the AI can be searching for a ship.
	/// </summary>
	private enum AIStates
	{
		Searching,
		TargetingShip
	}

	private AIStates _CurrentState = AIStates.Searching;

	private Stack<Location> _Targets = new Stack<Location>();
	public AIEasyPlayer(BattleShipsGame controller) : base(controller)
	{
	}

	/// <summary>
	/// GenerateCoordinates should generate random shooting coordinates
	/// </summary>
	/// <param name="row">the generated row</param>
	/// <param name="column">the generated column</param>
	protected override void GenerateCoords(ref int row, ref int column)
	{
		do {
			//check which state the AI is in and uppon that choose which coordinate generation
			//method will be used.
			switch (_CurrentState) {
				case AIStates.Searching:
					SearchCoords(ref row, ref column);
					break;
				case AIStates.TargetingShip:
					SearchCoords(ref row, ref column);
					break;
				default:
					throw new ApplicationException("AI has gone in an imvalid state");
			}
		} while ((row < 0 || column < 0 || row >= EnemyGrid.Height || column >= EnemyGrid.Width || EnemyGrid[row, column] != TileView.Sea));
		//while inside the grid and not a sea tile do the search
	}

	/// <summary>
	/// TargetCoords is used when a ship has been hit and it will try and destroy
	/// this ship
	/// </summary>
	/// <param name="row">row generated around the hit tile</param>
	/// <param name="column">column generated around the hit tile</param>
	private void TargetCoords(ref int row, ref int column)
	{
		Location l = _Targets.Pop();

		if ((_Targets.Count == 0))
			_CurrentState = AIStates.Searching;
		row = l.Row;
		column = l.Column;
	}

	/// <summary>
	/// SearchCoords will randomly generate shots within the grid as long as its not hit that tile already
	/// </summary>
	/// <param name="row">the generated row</param>
	/// <param name="column">the generated column</param>
	private void SearchCoords(ref int row, ref int column)
	{
		row = _Random.Next(0, EnemyGrid.Height);
		column = _Random.Next(0, EnemyGrid.Width);
	}

	/// <summary>
	/// ProcessShot will be called uppon when a ship is found.
	/// It will create a stack with targets it will try to hit. These targets
	/// will be around the tile that has been hit.
	/// </summary>
	/// <param name="row">the row it needs to process</param>
	/// <param name="col">the column it needs to process</param>
	/// <param name="result">the result og the last shot (should be hit)</param>

	protected override void ProcessShot(int row, int col, AttackResult result)
	{
		if (result.Value == ResultOfAttack.Hit) {
			_CurrentState = AIStates.TargetingShip;
			AddTarget(row - 1, col);
			AddTarget(row, col - 1);
			AddTarget(row + 1, col);
			AddTarget(row, col + 1);
		} else if (result.Value == ResultOfAttack.ShotAlready) {
			throw new ApplicationException("Error in AI");
		}
	}

	/// <summary>
	/// AddTarget will add the targets it will shoot onto a stack
	/// </summary>
	/// <param name="row">the row of the targets location</param>
	/// <param name="column">the column of the targets location</param>
	private void AddTarget(int row, int column)
	{

		if (row >= 0 && column >= 0 && row < EnemyGrid.Height && column < EnemyGrid.Width && EnemyGrid[row, column] == TileView.Sea) {
			_Targets.Push(new Location(row, column));
		}
	}
}

//=======================================================
//Service provided by Telerik (www.telerik.com)
//Conversion powered by NRefactory.
//Twitter: @telerik
//Facebook: facebook.com/telerik
//=======================================================

</code></pre>

	</li>


	<li>
		<strong>New Feature 9:</strong> Reset Playing Game - Allow user play the same map one more time <br />
		<strong>Solution:</strong> Before staring the game, AI and Player objects will be cloned to keep as a backup. When user clicks to 'text' button, the current AI and Player objects will be assigned by the backup for reseting to origin <br />
		<strong>Issues 1:</strong> the game can be restarted but the AI doesn't release the playing turn to the player. 
	    <strong>Issues 2:</strong> the game cannot be finished when AI win. 
		<strong>Code:</strong><br/>
		ObjectCopier.cs file is add to support clone object
		<br />
		<pre><code>Add [Serializable()] to AIHardPlayer, AIPlayer, BattleShips, Player, SeaGrid, SeaGidAdapter, Ship, Tile files </code></pre>
		<br />
		ObjectCopier.cs file is add to support clone object
		<br />
		<strong>DiscoveryController.cs</strong>
		<pre><code>
		public static void HandleDiscoveryInput()
		{
			if (SwinGame.KeyTyped(KeyCode.vk_ESCAPE)) {
				AddNewState(GameState.ViewingGameMenu);
			}
	
	
			if (SwinGame.MouseClicked(MouseButton.LeftButton)) 
			{
				//@Issue 9 Lai Hoang Thanh Nguyen 05/10/2015
				//catch clicking action
				if (IsMouseInRectangle(PLAY_BUTTON_LEFT + TEXT_OFFSET, TOP_BUTTONS_TOP, 40, TEXT_OFFSET_HEIGHT))
				{
					//Todo: reset game
					EndDeployment(isReset: true);
				
					DrawDiscovery();
				}
				else
				{
					DoAttack();
				}
			}
		}
		</code></pre>
		<br />
		<strong>GameController.cs</strong>
		<pre><code>
		private static Player _backup_player;
		private static AIPlayer _backup_aiplayer;
		public static void EndDeployment(bool isReset = false, bool isFirst = false)
		{
			//@issue9
			if (isReset)
			{
	
				_human = ObjectCopier.Clone(_backup_player);
				_ai = ObjectCopier.Clone(_backup_aiplayer);
				_theGame.ResetDeployedPlayer();
	
				_theGame.AddDeployedPlayer(_human);
				_theGame.AddDeployedPlayer(_ai);
			}
			else
			{
				//deploy the players
				_theGame.AddDeployedPlayer(_human);
				_theGame.AddDeployedPlayer(_ai);
	
				if (isFirst)
				{
					_backup_player = ObjectCopier.Clone(_human);
					_backup_aiplayer = ObjectCopier.Clone(_ai);
				}
			
			
			}
			SwitchState(GameState.Discovering);
		}
		</code></pre>
		<br />
		<pre><code>
		private static Player _backup_player;
		private static AIPlayer _backup_aiplayer;
		public static void EndDeployment(bool isReset = false, bool isFirst = false)
		{
			//@issue9
			if (isReset)
			{
	
				_human = ObjectCopier.Clone(_backup_player);
				_ai = ObjectCopier.Clone(_backup_aiplayer);
				_theGame.ResetDeployedPlayer();
	
				_theGame.AddDeployedPlayer(_human);
				_theGame.AddDeployedPlayer(_ai);
			}
			else
			{
				//deploy the players
				_theGame.AddDeployedPlayer(_human);
				_theGame.AddDeployedPlayer(_ai);
	
				if (isFirst)
				{
					_backup_player = ObjectCopier.Clone(_human);
					_backup_aiplayer = ObjectCopier.Clone(_ai);
				}
			
			
			}
			SwitchState(GameState.Discovering);
		}
		</code></pre>
		
		<strong>GameController.cs</strong>
		<pre><code>
		
		public void setPlayerIndex(int currentIndex)
		{
			_playerIndex = currentIndex;
		}
		</pre></code>
	</li>
</ul>


<br />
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