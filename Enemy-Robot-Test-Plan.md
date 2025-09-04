# Test Environment
**Framework: **JUnit 4****

**Dependencies:**


# Test Cases
### 1. Robot Moves to the Left Test
**Purpose:** To verify that the robot entity traverses to the end of the map (from right - left).

**Setup:**
* Call ```spawnRobotAtTile(new GridPoint2(9,4), true, true); ```
* Enable ```Wandertask``` for the robot entity to move to the left

**Expected Outcome:** 
* Robot enemy only moves in the left direction at a constant speed
* Robot continues going left until:
* it reaches the end 
* is stopped by a defence/object

**Video example below:**



https://github.com/user-attachments/assets/47a89b00-426c-493c-a833-4ceb8de2f585




### 2. Robot reaches the end of the playing field/map
**Purpose:** To verify that the game triggers a game-over state when the robot reaches the end.

**Setup:**
* Call ```spawnRobotAtTile(new GridPoint2(9,4), true, true); ```
* Enable ```Wandertask``` for the robot entity to move to the left
* Confirm ```checkGameOver()``` is called when robot reaches the end

**Expected Outcome:** 
* If the robot does not reach the end, the the GameOver condition should not be triggered
* If the robot reaches the end, the player should be alerted an Game Over message via the terminal

### 3. Robot reaches the end of the playing field/map
[Hit-Mark Test Plan](https://github.com/UQcsse3200/2025-studio-3/wiki/Hit-Marker-Test-Plan)