## Introduction

Two new mini games were developed and integrated into the existing game framework:

* `Lane Runner` – A fast-paced game where the player must navigate a character through lanes while avoiding obstacles and collecting points.

* `Wall Pong` – A classic arcade-inspired game in which the player bounces a ball against walls, aiming to maintain control and achieve a high score.

## 1. Lane Runner

### Key Components

* `Lane System`: Predefined paths (usually 3–5 lanes) for player movement.
* `Player Controller`: Handles lane-switching inputs (e.g., left/right arrow keys or swipe gestures).
* `Obstacle Spawner`: Periodically generates obstacles at random lanes and speeds.
* `Collision Detection`: Detects when the player collides with an obstacle (game over) or collects a pickup.
* `Scoring System`: Increments score based on time survived or items collected.
* `Difficulty Scaling`: Obstacle speed and spawn frequency increase over time.



## 2. Wall Pong

### Key Components

* `BallComponent`: Defines ball behaviour, velocity, and physics interactions.
* `CollisionComponent` : Handles collision detection between the ball, paddle, and walls, applying vector reflections for realistic bounces.
* `PaddleComponent` :  Defines paddle properties such as size, position, and movement constraints.
* ` PaddleInputComponent` :Captures player input (keys) and updates paddle movement accordingly.
