## Introduction

Two new mini games were developed and integrated into the existing game framework:

* `Lane Runner` – A fast-paced game where the player must navigate a character through lanes while avoiding obstacles and collecting points.

* `Wall Pong` – A classic arcade-inspired game in which the player bounces a ball against walls, aiming to maintain control and achieve a high score.

## 1. Lane Runner
The Lane Runner mini-game challenges players to dodge incoming obstacles across multiple lanes while accumulating points.

### Class Documentation

`LaneRunnerScreen.java`

Package: com.csse3200.game.screens

Purpose: Manages the active gameplay of the Lane Runner mini-game. It handles the game loop, player movement, obstacle updates, scoring, and the game-over transition.
Key Features: Game loop, player input processing, UI display (score, time, player, obstacles), game over detection, resource management.

`LaneRunnerGameOverScreen.java`

Package: com.csse3200.game.screens

Purpose: Displays the game-over results for the Lane Runner mini-game (final score, survival time, obstacles dodged) and provides options to play again or return to the main menu.
Key Features: Result display, navigation options (play again, main menu), UI construction, resource management.

`LaneManager.java`

Package: com.csse3200.game.minigame

Purpose: Defines the geometry and properties of the game lanes for Lane Runner. It calculates lane widths and center positions.
Key Features: Provides numLanes, laneWidth, and methods to get the center X-coordinate for a given lane index.

`MiniGameInputComponent.java`

Package: com.csse3200.game.minigame

Purpose: Handles keyboard input for both the Lane Runner game (player movement) and both mini-game Game Over screens (play again/main menu).
Key Features: Triggers "moveLeft", "moveRight" events during gameplay; "playAgain", "mainMenu" events on game over.

`ObstacleManager.java`

Package: com.csse3200.game.minigame

Purpose: Manages the creation, movement, and collision detection for obstacles in the Lane Runner game.
Key Features: Spawns obstacles periodically, moves them down the screen at increasing speeds, checks for player collision, and tracks obstacles dodged.

`LaneRunnerPlayerFactory.java`

Package: com.csse3200.game.minigame

Purpose: A factory class responsible for creating the player Entity for the Lane Runner game.
Key Features: Configures the player with a texture, MiniGameInputComponent, scale, and initial position in the middle lane.

`LaneRunnerGameOverActions.java`

Package: com.csse3200.game.minigame

Purpose: Defines the actions taken when buttons/input are triggered on the Lane Runner Game Over screen.
Key Features: Transitions the game to LANE_RUNNER for "playAgain" or MAIN_MENU for "mainMenu".

`LaneRunnerGameOverDisplay.java`

Package: com.csse3200.game.minigame

Purpose: The UI component that displays the game over information and interactive buttons for the Lane Runner mini-game.
Key Features: Shows final score, survival time, obstacles dodged, a performance rating, and "Play Again" / "Main Menu" buttons.


### Key Components

* `Lane System`: Predefined paths (usually 3–5 lanes) for player movement.
* `Player Controller`: Handles lane-switching inputs (e.g., left/right arrow keys or A/D keys).
* `Obstacle Spawner`: Periodically generates obstacles at random lanes and speeds.
* `Collision Detection`: Detects when the player collides with an obstacle (game over).
* `Scoring System`: Increments score based on time survived or items collected.
* `Difficulty Scaling`: Obstacle speed and spawn frequency increase over time.



## 2. Wall Pong

### Key Components

* `BallComponent`: Defines ball behaviour, velocity, and tracks score and paddle hits.
* `CollisionComponent` : Handles collision detection between the ball, paddle, and walls, reverses velocity on collision to simulate bouncing.
* `PaddleComponent` :  Defines paddle properties such as size, position, and movement constraints.
* ` PaddleInputComponent` :Captures player input (keys) and updates paddle movement accordingly.

### Implementation

* Ball movement uses velocity reversal on walls and paddle collisions to simulate bouncing mechanics.
* Paddle input is processed frame-by-frame via PaddleInputComponent for responsive horizontal movement.
* Score increments when the ball hits walls or the paddle; the number of successful paddle hits is tracked in BallComponent.
* Game-over occurs when the ball falls below the paddle. Upon game-over, WallPongGameOverScreen is shown with score, survival time, and paddle hit count.
* UI elements for score and survival time are displayed during gameplay using LibGDX Labels.

## 3. Test Plan
This test plan defines the testing strategy for the Wall Pong minigame. It ensures correct ball movement, wall/paddle collisions, scoring, and player input handling. The tests are a mix of unit tests (for automated coverage) and manual testing (for gameplay experience).

* ### Test Components
* BallComponent Tests:
1. Ball movement
	* 	Verify that the ball updates its position according to its velocity.
2. Wall collisions
	* Left wall: Ball bounces back, X velocity reverses, score increases.
	* Right wall: Ball bounces back, X velocity reverses, score increases.
	* Top wall: Ball bounces back, Y velocity reverses, score increases.
3. Zero velocity: Ball remains stationary, no score or hits are incremented.
4. Y velocity reversal
	* When reverseY() is called, the ball’s Y velocity inverts, score increments, and ball hit count increases.