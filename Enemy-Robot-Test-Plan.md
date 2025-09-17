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

**Video example below:**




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
### spawnAtTile_noCenter_placesAtBottomLeft
**Purpose**: Verify that spawning on a grid cell without centering places the robot at the cell’s bottom-left corner in world coordinates.  
**Expected Outcome**: The created `Entity` is the dummy from `RobotFactory`, and its position equals:  
- `x = X_OFFSET + CELL * cell.x`  
- `y = Y_OFFSET + CELL * cell.y`  
with float tolerance `EPS`.


### spawnAtTile_centered_alignsEntityCenterToCellCenter
**Purpose**: Ensure that when both `centerX` and `centerY` are `true`, the robot’s *center* aligns to the center of the target cell.  
**Expected Outcome**: The robot’s **center** position equals:  
- `centerX = X_OFFSET + CELL * cell.x + CELL/2`  
- `centerY = Y_OFFSET + CELL * cell.y + CELL/2`  
within `EPS`.


### spawnAtFloat_setsExactWorldPosition
**Purpose**: Confirm that spawning at explicit world coordinates bypasses grid math and sets the position exactly.  
**Expected Outcome**: The returned `Entity` is the dummy, and `getPosition()` equals the provided `(x, y)` exactly (within `EPS`).


### centerX_only_alignsX_center_keepsY_bottomLeft
**Purpose**: Validate partial centering: center on X only, keep Y at the cell’s bottom-left.  
**Expected Outcome**:  
- X center = `X_OFFSET + CELL * cell.x + CELL/2`  
- Y position = `Y_OFFSET + CELL * cell.y`  


### centerY_only_alignsY_center_keepsX_bottomLeft
**Purpose**: Validate partial centering: center on Y only, keep X at the cell’s bottom-left.  
**Expected Outcome**:  
- X position = `X_OFFSET + CELL * cell.x`  
- Y center = `Y_OFFSET + CELL * cell.y + CELL/2`  


### registersExactlyOnce_withSameInstance
**Purpose**: Verify that spawned robots are registered exactly once in the `EntityService`.  
**Expected Outcome**: `EntityService.register()` is called once with the same dummy `Entity`.


### corners_mapCorrectly
**Purpose**: Confirm that extreme grid corners map correctly to world coordinates.  
**Expected Outcome**:  
- Cell `(0,0)` spawns at `(X_OFFSET, Y_OFFSET)`  
- Cell `(COLS-1, ROWS-1)` spawns at `(X_OFFSET + CELL*(COLS-1), Y_OFFSET + CELL*(ROWS-1))`  


### multipleRobots_independentPositions
**Purpose**: Ensure that multiple robots spawn as distinct entities with independent positions.  
**Expected Outcome**:  
- Each `Entity` is unique (`!=`).  
- Each robot’s center matches its own cell center coordinates.  


### terrainNull_doesNotAffectOverlaySpawn
**Purpose**: Ensure that spawning still works when the `terrain` field is explicitly `null`.  
**Expected Outcome**: Calling `spawnOnCell` does not throw, and a robot is successfully created.  

