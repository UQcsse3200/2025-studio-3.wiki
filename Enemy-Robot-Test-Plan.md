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


