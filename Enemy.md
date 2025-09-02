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
- `WanderTask:` This is the default idle behaviour. When no defense entity is blocking its path, it will walk in a straight line from right to left.
- `AttackTask:` This is the robot's highest priority task, the robot will perform an attack action when a defense entity is in front of it.

## Death & Currency
When a robot's health reaches zero, the setHealth() method within the CombatStatsComponent triggers a despawnRobot event. This event is handled by the game area the robot is in, which then removes the robot's entity from the game world. This ensures that robots are properly cleaned up upon death. 

In addition to the despawn event, the setHealth() method also triggers a dropCurrency event when the robot dies. This event is handled by the DropCurrencyComponent, causing the robot to drop a coin at its location. This coin can then be collected by the player.

## Fail State
When the robot reaches the left side, a message will appear on the terminal to alert the player that the game has ended. This will be handled in the LevelGameArea.java where a checkGameOver condition will be implemented to keep track of the enemy's position and if they have reached the end. This check condtion happens after each frame.

## UML Diagram
<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/387f6e61-baae-49c9-b9c2-4a2201286260" />
