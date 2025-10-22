# Test Environment
**Framework: **JUnit 5****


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

**Example below:**

<img width="500" height="347" alt="image" src="https://github.com/user-attachments/assets/13303209-0989-4cec-bab8-26afef3f5df5" />






https://github.com/user-attachments/assets/1ff5afb6-9e05-4f23-bd0a-bc99d093176b






### 2. Robot reaches the end of the playing field/map
**Purpose:** To verify that the game triggers a game-over state when the robot reaches the end.

**Setup:**
* Call ```spawnRobotAtTile(new GridPoint2(9,4), true, true); ```
* Enable ```Wandertask``` for the robot entity to move to the left
* Confirm ```checkGameOver()``` is called when robot reaches the end

**Expected Outcome:** 
* If the robot does not reach the end, the the GameOver condition should not be triggered
* If the robot reaches the end, the player should be alerted an Game Over message via the terminal
* Example showcase is shown in the video below:

https://github.com/user-attachments/assets/ef450691-e077-4a5d-b90f-9d182eb364b0



### 3. Damage indicator on the Robot Entities
[Hit-Mark Test Plan](https://github.com/UQcsse3200/2025-studio-3/wiki/Hit-Marker-Test-Plan)

### 4. Robot despawn on death
[Robot despawn Test Plan](https://github.com/UQcsse3200/2025-studio-3/wiki/Test-plan-for-robot-despawn-on-death)

# Spawn Robot Tests


### spawnRobot_placesAtBottomLeftOfTile_andScalesHeight
**Purpose**: Verify that `spawnRobot(col,row, type)` positions a robot at the bottom-left corner of the target tile (using world offsets and tile size) and scales its height to the cell size.  
**Setup:**
Mock `RobotFactory.createRobotType(STANDARD)` and call `spawnRobot(3,1,type)`
**Expected Outcome**:  
- X = `X_OFFSET + CELL * 3`  
- Y = `Y_OFFSET + CELL * cell.y * 1`  


### spawnRobot_clampsOutOfBounds_lowAndHigh
**Purpose**: Ensure out-of-range col,row inputs are clamped to the valid grid bounds before spawning

**Setup:** 
First spawn with negative indices (-5, -7); second spawn with oversized (999, 999).
Mock RobotFactory to return different entities for each call.

**Expected Outcome**:  
- out of bounds coords will change to something inside grid




