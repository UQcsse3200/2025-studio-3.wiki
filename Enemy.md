# Introduction
The `RobotFactory` Class contains methods for creating different types of Robot entities in the game. This documentation will cover the creation and behaviour of robots.

## Key Features
*  **Spawning:**
Enemy spawns on the right side of a valid lane.
* **Lane Traversal:**
Enemy walks to the left of their lane at a certain pace
* **Collision and Attack:**
When an enemy collides with a defence, it stops walking and deals damage periodically (how much damage?)
* **Health and Death:**
Determine how much health the enemy has, and trigger a death when it reaches zero
* **Currency Drop on Death:**
Trigger a drop of parts/scrap upon the death of a robot for the player to collect
* **Fail State:**
Trigger a fail state (game over) if an enemy reaches the far left side of the screen


## Usage
The `createRobotType(String robotType)` method in RobotFactory creates a robot entity of the given type.
```java
public static Entity createRobotType(String robotType) {
        if (robotType.equalsIgnoreCase("fast")) {
            return createFastRobot();
        } else if (robotType.equalsIgnoreCase("tanky")) {
            return createTankyRobot();
        } else {
            return createStandardRobot();
        }
    }
```
To spawn a robot, use the ```public Entity spawnRobotAtTile(GridPoint2 cell, boolean centerX, boolean centerY, String robotType)``` function located in ```GameArea.java```. This function uses the grid that was created by the grid team, which will presumably be used for each level in the game.
Alternatively, you can use the ```public Entity spawnRobotAtFloat(float x, float y, String robotType)``` to spawn a robot at specific coordinates
If either of these functions are called without a ```robotType```, the type will default to a standard robot.
Here are these functions:
```java
// If no robot type given, spawns a standard robot
    public Entity spawnRobotAtTile(GridPoint2 cell, boolean centerX, boolean centerY) {
      return spawnRobotAtTile(cell, centerX, centerY, "standard");
    }

    // uses LevelGameArea (Level One) grid params
    public Entity spawnRobotAtTile(GridPoint2 cell, boolean centerX, boolean centerY, String robotType) {
        // grid params copied from LevelGameArea (Level One)
        final float xOffset = 2.9f;
        final float yOffset = 1.45f;
        final int rows = 5;        // levelOneRows
        final int cols = 10;       // levelOneCols
        final float gridHeight = 7f;
        final float cellScale = gridHeight / rows; // same as LevelGameArea

        // Bounds check on overlay coordinates
        if (cell.x < 0 || cell.y < 0 || cell.x >= cols || cell.y >= rows) {
            throw new IllegalArgumentException("Overlay cell out of bounds: " + cell + " within (" + rows + "x" + cols + ")");
        }


        Entity robot = RobotFactory.createRobotType(robotType);

        // Register first so getCenterPosition() is valid
        spawnEntity(robot);

        float tileX = xOffset + cellScale * cell.x;
        float tileY = yOffset + cellScale * cell.y;

        float worldX = tileX;
        float worldY = tileY;

        if (centerX) {
            worldX += (cellScale / 2f) - robot.getCenterPosition().x;
        }
        if (centerY) {
            worldY += (cellScale / 2f) - robot.getCenterPosition().y;
        }

        robot.setPosition(worldX, worldY);
        return robot;
    }

    // Spawns a standard robot if no type is specified
    public Entity spawnRobotAtFloat(float x, float y) {
      return spawnRobotAtFloat(x, y, "standard");
    }

    public Entity spawnRobotAtFloat(float x, float y, String robotType) {

        Entity robot = RobotFactory.createRobotType(robotType);
        spawnEntity(robot);
        robot.setPosition(x, y);
        return robot;
    }
```
An example use in ```LevelGameArea.java``` is:

```java
spawnRobotAtTile(new GridPoint2(9,4), true, true);
spawnRobotAtTile(new GridPoint2(9,2), true, true, "fast");
spawnRobotAtTile(new GridPoint2(9,0), true, true, "tanky");
```

when "creating"/loading the area. This spawns a standard robot, fast robot, and tanky robot on lanes 4, 2, and 0.


## Changing Robot Stats
To create a **variant robot** with different stats like health and attack, create a new config file for said robot in ```entities/configs```. Then, create a new function to create that robot in `RobotFactory.java` and add that function to `createRobotType(String robotType)`. 

## Robot's Behaviour
The robot's actions are governed by a priority-based task system. It will always attempt to perform the highest-priority task it can. Depending on said action, the robot's animation will change.
- `MoveLeftTask:` This is the default idle behaviour. When no defense entity is blocking its path, it will walk in a straight line from right to left.
- `AttackTask:` This is the robot's highest priority task, the robot will perform an attack action when a defense entity is in front of it. DISCLAIMER: This is not implemented yet! This should be what happens in the future but not right now.
- `TeleportTask:` This task periodically attempts to teleport the robot to a different **lane (Y-position)** while keeping its X constant.  
  - Controlled by `cooldownSec` (seconds between teleport attempts), `chance` (0–1 probability), and `maxTeleports` (cap or unlimited).  
  - Uses automatic **lane discovery**: scans tiles with `TileStorageComponent` to find valid Y positions. At least 2 lanes are required.  
  - Teleportation is **deterministic at boundaries** (chance = 0 means never, chance = 1 means always when cooldown elapses).  
  - Each successful teleport resets the cooldown and increments the teleport counter.  

For a full breakdown of teleport configuration, lane discovery, factory integration, and testing, see the [Teleport Enemy](./Teleport-Enemy) page.

## Death, Currency & Hit Flash

When a robot's health reaches zero, the setHealth() method within the CombatStatsComponent triggers a [despawnRobot event](https://github.com/UQcsse3200/2025-studio-3/wiki/Robot-Despawn-Component). This event is handled by the game area the robot is in, which then removes the robot's entity from the game world. This ensures that robots are properly cleaned up upon death. 

In addition to the despawn event, the setHealth() method also call addCoins to wallet when the robot dies. This event is handled by the Progression team, causing the robot to add a coin to the wallet. There is yet an animation for this.
Here is the function:

```java
public void setHealth(int health) {
    if (health >= 0) {
      this.health = health;
    } else {
      this.health = 0;
    }
//    logger.info(String.valueOf(this.health));

    if (entity != null) {
        if (this.health == 0) {
            // 1) Decide coin amount (don’t rely on entity.getCoins() unless you KNOW it’s set)
            int extraCoins = 3; // TODO: replace with your real drop logic

            // 2) Progression stats (HudDisplay / coins.png reads this)
            if (Persistence.profile() != null) {
                int before = Persistence.profile().wallet().getCoins();
                Persistence.profile().statistics().increaseKills();
                Persistence.profile().wallet().addCoins(extraCoins);
                Persistence.profile().statistics().increaseTotalCoinsEarnedBySpecific(extraCoins);
                logger.info("[Death] wallet: {} + {} -> {}", before, extraCoins,
                        Persistence.profile().wallet().getCoins());
            } else {
                logger.warn("[Death] Persistence.profile() is null; cannot update progression wallet/stats");
            }

            // 3) Gameplay currency service (SunlightHudDisplay reads this)
            if (ServiceLocator.getCurrencyService() != null) {
                ServiceLocator.getCurrencyService().add(extraCoins);
                logger.info("[Death] CurrencyService +{}", extraCoins);
            }

            // 4) Now despawn
            entity.getEvents().trigger("despawnRobot", entity);
        }
      entity.getEvents().trigger("updateHealth", this.health);
    }
  }
```

To provide feedback when a robot takes damage, the `hitmarker` event is triggered in the TouchAttackComponent when a collision occurs. This event is handled by the  [Hit-Marker Component](https://github.com/UQcsse3200/2025-studio-3/wiki/Hit-Marker)
which briefly alters the robot's opacity.

## Fail State
When the robot reaches the left side of the map, a message will appear on the terminal to alert the player that the game has ended. This is handled in the ```LevelGameArea.java``` where a checkGameOver condition is implemented to keep track of the enemy's position and if they have reached the end. This check condition happens after each frame via the render() method in ```MainGameArea.java.``` 

Here is the function:

```java
public void checkGameOver() {

        float cellWidth = gridWidth / levelOneCols;  // match the spawnGrid scale
        float cellHeight = gridHeight / levelOneRows;
        // calculate grid position from the world position
        for (Entity robot : robots) {
            Vector2 worldPos = robot.getPosition();
            int gridX = (int) ((worldPos.x - xOffset) / cellWidth);
            int gridY = (int) ((worldPos.y - yOffset) / cellHeight);
            logger.info("Robot grid location: {}", gridX);

            //check if robot has reached the left boundary column (i.e the end)
            if (gridX <= 0) {
                logger.info("Game Over! Robot reached the end at position: {},{}", gridX, gridY);
                System.out.println("Game Over! Robot reached the end at position");
                return;
            }
        }

    }
```





## UML Diagram
<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/387f6e61-baae-49c9-b9c2-4a2201286260" />
