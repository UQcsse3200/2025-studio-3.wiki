# Introduction
The `NPCFactory` Class contains methods for creating different types of Non-Player Character (NPC) entities in the game. This documentation will cover the creation and behaviour of robots.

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
The `createRobot(Entity target)` method creates a NPC with the expected robot behaviours.
```java
public static Entity createRobot(Entity target) {
      Entity robot = createBaseNPC(target);
      BaseEntityConfig config = configs.robot;

      AnimationRenderComponent animator =
              new AnimationRenderComponent(
                      ServiceLocator.getResourceService().getAsset("images/robot_placeholder.atlas", TextureAtlas.class));
      animator.addAnimation("angry", 0.1f, Animation.PlayMode.LOOP);
      animator.addAnimation("chill", 0.2f, Animation.PlayMode.LOOP);

      robot.addComponent(new CombatStatsComponent(config.health, config.baseAttack))
              .addComponent(animator)
              .addComponent(new HitMarkerComponent())
              .addComponent(new RobotAnimationController());

      robot.getComponent(AnimationRenderComponent.class).scaleEntity();
      return robot;
  }
```
To spawn a robot, use the ```public Entity spawnRobotAtTile(GridPoint2 cell, boolean centerX, boolean centerY)``` function located in ```GameArea.java```. This function uses the grid that was created by the grid team, which will presumably be used for each level in the game.
Here is the function:
```java
public Entity spawnRobotAtTile(GridPoint2 cell, boolean centerX, boolean centerY) {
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

        BaseEntityConfig cfg = new BaseEntityConfig();
        cfg.health = 10;
        cfg.baseAttack = 2;

        Entity robot = RobotFactory.createRobot(cfg);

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

    public Entity spawnRobotAtFloat(float x, float y) {
        BaseEntityConfig cfg = new BaseEntityConfig();
        cfg.health = 10;
        cfg.baseAttack = 2;

        Entity robot = RobotFactory.createRobot(cfg);
        spawnEntity(robot);
        robot.setPosition(x, y);
        return robot;
    }
}
```
An example use in ```LevelGameArea.java``` is:

```java
spawnRobotAtTile(new GridPoint2(9,4), true, true);
```

when "creating"/loading the area


## Changing Robot Stats
To create a **variant robot** with different stats like health and attack. Edit the `NPCConfigs.java` file and create a new config for said robot. Then create a new robot factory and change `BaseEntityConfig config = configs.robot` as accordingly.
```java
public class NPCConfigs {
  public BaseEntityConfig ghost = new BaseEntityConfig();
  public GhostKingConfig ghostKing = new GhostKingConfig();
  public BaseEntityConfig robot = new BaseEntityConfig();
}

public class BaseEntityConfig {
    public int health = 40;
    public int baseAttack = 0;
}
```

## Robot's Behaviour
The robot's actions are governed by a priority-based task system. It will always attempt to perform the highest-priority task it can. Depending on said action, the robot's animation will change.
- `MoveLeftTask:` This is the default idle behaviour. When no defense entity is blocking its path, it will walk in a straight line from right to left.
- `AttackTask:` This is the robot's highest priority task, the robot will perform an attack action when a defense entity is in front of it. DISCLAIMER: This is not implemented yet! This should be what happens in the future but not right now.

## Death, Currency & Hit Flash
When a robot's health reaches zero, the setHealth() method within the CombatStatsComponent triggers a despawnRobot event. This event is handled by the game area the robot is in, which then removes the robot's entity from the game world. This ensures that robots are properly cleaned up upon death. 

In addition to the despawn event, the setHealth() method also triggers a dropCurrency event when the robot dies. This event is handled by the DropCurrencyComponent, causing the robot to drop a coin at its location. This coin can then be collected by the player.

To provide feedback when a robot takes damage, the `hitmarker` event is triggered in the TouchAttackComponent when a collision occurs. This event is handled by the HitMarkerComponent, which briefly alters the robot's opacity.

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
