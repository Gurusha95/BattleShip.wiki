# Battleships

***

## Code Assets
### Controllers
* DeploymentController - controls player actions during deployment phase.
* DiscoveryController - battlephase is handled
* EndingGameController - responsible for managing interactions at the end of a game.
* GameController - responsible for controlling the game, managing user input and displaying current state of the game.
* HighScoreController - controls displaying and collecting high score data.
* MenuController - handles drawing and user interactions for menus.
* BattleShipsGame - Main Controller. adds players, makes sure all ships deployed, allows players to shoot and swaps turns and check if players are destroyed.

### Other
* GameLogic - SwinGame Interface to run game Window. 
* GameResource - Manages all the Resources to be loaded in for SwinGame.
* GameState - Enumeration of state in which player is viewing. (ViewingMainMenu, ViewingGameMenu, ViewingHighScores, AlteringSettings, Deploying, Discovering, EndingGame and Quitting)
* UtilityFunctions - utility methods for drawing and interacting with the Mouse.

### Model
#### Artificial Intelligence
* AIHardPlayer - knows orientation of ship once 2 tiles found smartly destroy ship with logic.
* AIMediumPlayer - Will try and destroy a ship once found.
* AIOptions - Manages the different AI Levels
* AIPlayer - type of player. randomly deploy ships, generate coordinates to shoot at tiles.

#### Other
* AttackResult - gives the result after a shot has been made.
* Direction - Enumeration of ship orientation.
* ISeaGrid - defines read only interface of a grid. allows players to see and attack opponent's grid.
* Player - manages a playergrid and a enemygrid also checks if all ships are deployed or destroyed.
* ResultOfAttack - Enumeration of potential Results from attack (Hit, Miss, Destroyed, shotAlready and Gameover)
* SeaGrid - The Grid upon which the ships are deployed. handles ships by adding and moving and manages the hit locations.
* SeaGridAdapter - allows for the change in a sea grid view such as when a ship is present it changes the view into a sea tile instead of a ship tile.
* Ship - Contains all details about itself and able to add tiles, check hits taken and if deployed or destroyed.
* ShipName - Enumeration which contains the Names of all ships in game.(None, Tug, Submarine, Destroyer, Battleship and AircraftCarrier)
* Tile - Individual tile on board. knows its location, if a ship is located on it and if it has been shot before.
* TileView - Enumeration of values that are visible for a given tile.(Sea, Miss, Ship and Hit)


# Resources
## Animations
* splash - when a player misses a ship
* explosion - when a player hits a ship
* splash screen introduction to game

## Fonts
* arial
* cour
* ffaccess
* mavern_pro_regular (unused)
***


## Image Assets
### Ships
* ship_deploy_horiz_1.png
* ship_deploy_horiz_2.png
* ship_deploy_horiz_3.png
* ship_deploy_horiz_4.png
* ship_deploy_horiz_5.png
* ship_deploy_vert_1.png
* ship_deploy_vert_2.png
* ship_deploy_vert_3.png
* ship_deploy_vert_4.png
* ship_deploy_vert_5.png

### User Interface and HUD
#### Buttons and Sliders
* deploy_button_hl.png
* deploy_dir_button_horiz.png
* deploy_dir_button_vert.png
* deploy_play_button.png
* deploy_randomize_button.png
* fdFile.png (unused)
***
* fdFolder.png (unused)
***
* FileDialog_Scroll.png (unused)
***
* FileDialog_ScrollSmall.png (unused)
***
* loader_empty.png
* loader_full.png

#### Backgrounds and Screens
* deploy.jpg
* discover.jpg
* FileDialog_Active.png (unused)
***
* FileDialog_Background.png (unused)
***
* FileDialog_Inactive.png (unused)
***
* main_page.jpg
* SplashBack.png
* Swinburne.jpg

### Animation Frames
* explosion.png
* splash.png
* SwinGameAni.jpg and SwinGameAni.png (unused)
***

## Sound Assets

### In-Game Sounds
* hit.wav
* watershot.wav
* sink.wav
* horrordrone.mp3

### Victory and Loss Sounds
* lose.wav
* winner.wav

### Menu and SplashScreen
* error.wav (unused)
***
* SwinGameStart.ogg and SwinGameStart.wav


## Other
* highscores.txt


# Unused Files
* error.wav
* SwinGameAni.jpg and SwinGameAni.png
* FileDialog_Active.png
* FileDialog_Background.png
* FileDialog_Inactive.png
* fdFile.png
* fdFolder.png
* FileDialog_Scroll.png
* FileDialog_ScrollSmall.png
* mavern_pro_regular