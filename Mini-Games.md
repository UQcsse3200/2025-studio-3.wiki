## Introduction

Two new mini games were developed and integrated into the existing game framework:

* `Lane Runner` – A fast-paced game where the player must navigate a character through lanes while avoiding obstacles and collecting points.

* `Wall Pong` – A classic arcade-inspired game in which the player bounces a ball against walls, aiming to maintain control and achieve a high score.

## 1. Lane Runner
The Lane Runner mini-game challenges players to dodge incoming obstacles across multiple lanes while accumulating points.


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

### Test Plan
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