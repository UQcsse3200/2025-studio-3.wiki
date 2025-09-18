# Introduction

Two new mini games were developed and integrated into the existing game framework:

* `Lane Runner` – A fast-paced game where the player must navigate a character through lanes while avoiding obstacles getting the highest score possible.

* `Wall Pong` – A classic arcade-inspired game in which the player bounces a ball against walls, aiming to maintain control and achieve a high score.

## 1. Lane Runner
The Lane Runner mini-game challenges players to dodge incoming obstacles across multiple lanes while accumulating points.

### Key Components

* `Lane System`: Predefined paths (3 lanes) for player movement.
* `Player Controller`: Handles lane-switching inputs (e.g., left/right arrow keys or A/D keys).
* `Obstacle Spawner`: Periodically generates obstacles at random lanes with increasing speeds.
* `Collision Detection`: Detects when the player collides with an obstacle (game over).
* `Scoring System`: Increments score based on time survived.
* `Difficulty Scaling`: Obstacle speed increases over time.

### Implementation

* `LaneRunnerScreen.java`: This is the main screen where you play the Lane Runner game. It runs the game loop, displays the player and obstacles, keeps track of your score and time, and ends the game when you get hit.

* `LaneRunnerPlayerFactory.java`: This class acts as a blueprint for creating the player character. It sets up the player with its correct image, size, controls, and starting position in the middle lane.

* `MiniGameInputComponent.java`: This component listens for your keyboard presses. During the game, it tells the player to move left or right. On the game-over screen, it handles the input for the "Play Again" or "Main Menu" options.

* `LaneManager.java`: This class defines the layout of the running lanes. It calculates how many lanes there are, how wide each one is, and exactly where the center of each lane is, which is crucial for placing the player and obstacles correctly.

* `ObstacleManager.java`: This class manages everything related to the obstacles. It's responsible for spawning new obstacles at the top, moving them down the screen, increasing their speed with time and constantly checking if one has collided with the player.

* `LaneRunnerGameOverScreen.java`: This is the screen you see after the game ends. It acts as a container for displaying your final results and providing navigation options.

* `LaneRunnerGameOverDisplay.java`: This class builds the visual elements of the game-over screen. It puts your final score, how many obstacles you dodged, a performance rating, and the "Play Again" / "Main Menu" buttons on the screen.

* `LaneRunnerGameOverActions.java`: This class contains the logic for the buttons on the game-over screen. It tells the game to either restart Lane Runner or switch back to the main menu when an option is chosen.

<img width="3544" height="5660" alt="LaneRunnerScreen " src="https://github.com/user-attachments/assets/b0283cee-9173-491b-976d-2e520720f886" />

## 2. Wall Pong

### Key Components

* `BallComponent`: Defines ball behaviour, velocity, and tracks score by tracking wall hits and paddle hits.
* `CollisionComponent` : Handles collision detection between the ball, paddle, and walls, reverses velocity on collision to simulate bouncing.
* `PaddleComponent` :  Defines paddle properties such as size, position, and movement constraints.
* ` PaddleInputComponent` :Captures player input (keys) and updates paddle movement accordingly.

### Implementation
* `PaddleGameScreen.java`: This is the main screen for the Wall Pong game. It loads all necessary assets like images, creates the paddle and ball entities, and runs the core game loop. It's responsible for updating game objects and checking for the game-over condition.

* `PaddleInputComponent.java`: This component's only job is to listen for keyboard input. When it detects that the left or right arrow keys are pressed, it calls the appropriate move function on the paddle.

* `PaddleComponent.java`: This class contains the logic for the player's paddle. It handles the actual movement of the paddle and includes checks to make sure the paddle doesn't move outside the screen boundaries.

* `BallComponent.java`: This is the "brain" of the ball. It controls the ball's position and velocity, making it bounce off the top and side walls. It's also responsible for keeping track of the score.

* `CollisionComponent.java`: This component is attached to the ball to specifically handle collisions with the paddle. When it detects a hit, it reverses the ball's vertical direction, making it bounce back up.

* `WallPongGameOverScreen.java`: This screen is displayed when the game ends. It acts as a container for the game-over UI and manages the transition away from the game-over state (either restarting or going to the menu).

* `WallPongGameOverDisplay.java`: This class builds the visual elements of the game-over screen. It displays the final score, survival time, and performance rating, and it creates the "Play Again" and "Main Menu" buttons.

* `WallPongGameOverActions.java`: This class defines what happens when the buttons on the game-over screen are clicked. It contains the logic to either restart the PaddleGameScreen or switch to the main menu screen.

<img width="3804" height="4574" alt="PaddleGameScreen " src="https://github.com/user-attachments/assets/d303e823-cb11-4f0e-af7e-d4e8628694da" />

## 3. Testing
This test plan covers automated and manual testing for the Wall Pong and Lane Runner minigames. It ensures correct game mechanics, collisions, scoring, and input handling.The tests are a mix of unit tests (for automated coverage) and manual testing (for gameplay experience).

* ### Test Components
* BallComponent:
1. Ball movement
	* Verify that the ball updates its position according to its velocity.
2. Wall collisions
        * Left wall: Ball bounces back, X velocity reverses, score increases.
	* Right wall: Ball bounces back, X velocity reverses, score increases.
	* Top wall: Ball bounces back, Y velocity reverses, score increases.
3. Zero velocity: Ball remains stationary, no score or hits are incremented.
4. Y velocity reversal: When reverseY() is called, the ball’s Y velocity inverts, score increments, and ball hit count increases.
* Collision Component:
        * Handles safe updates when entity/ball is missing.
	* Detects paddle collisions (score +1, velocity reversal).
	* Ensures no score change when ball and paddle are separated.
* PaddleComponent:
        * Paddle moves left or right when methods are called.
* PaddleInputComponent:
        * Paddle moves left/right based on input keys.
	* No movement when no keys are pressed.

### Lane Runner
### Test Components
1. LaneManager:
       * Lane centers calculated consistently across indexes.
       * Lane width derived correctly from screen width.
2. LaneRunnerPlayerFactory:
       * Player entity created with correct components (TextureRenderComponent, MiniGameInputComponent).
	* Player placed at correct lane center with expected scale.
3. MiniGameInputComponent
        * Left/Right key presses trigger correct movement events in gameplay.
	* Input ignored in Game Over state except for menu keys (ESCAPE → main menu, SPACE → play again).
	* Unmapped keys return false.