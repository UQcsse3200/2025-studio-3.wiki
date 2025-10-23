# Introduction
The `RobotFactory` Class contains methods for creating different types of Robot entities in the game. This documentation will cover the creation and behaviour of robots.

## Key Features
*  **Spawning:**
Enemy spawns on the right side of a valid lane.
* **Lane Traversal:**
Enemy walks to the left of their lane at a certain pace
* **Collision and Attack:**
When an enemy collides with a defence, it stops walking and deals damage periodically according to its attack stat
* **Health and Death:**
Determine how much health the enemy has, and trigger a death when it reaches zero
* **Currency Drop on Death:**
Trigger a drop of parts/scrap upon the death of a robot for the player to collect
* **Fail State:**
Trigger a fail state (game over) if an enemy reaches the far left side of the screen
* **Variations:**
See [Bungee Robot](Bungee-Robot), [Teleporting Robot](Teleport-Robot), [Bomber Robot](Bomber-Robot), [Gunner Robot](Gunner-Robot-Enemy), [Giant and Mini Robot](Giant-and-Mini-Robot)


## Usage

To spawn a robot, use the ```public void spawnRobot(int col, int row, RobotType robotType)``` function located in ```LevelGameArea.java```. This function uses the grid that was created by the grid team, which will presumably be used for each level in the game.
Alternatively, you can use the ```public void spawnRobotOnDefence(RobotType robotType)``` to spawn a robot on top of a defence.

An example use of these functions in ```LevelGameArea.java``` is:

```java
    spawnRobot(7, 2, RobotType.TANKY);
    spawnRobot(10, 1, RobotType.STANDARD);
    spawnRobot(10, 4, RobotType.FAST);
```

when "creating"/loading the area. This spawns a standard robot, fast robot, and tanky robot at (10, 1), (10, 4), and (7, 2) respectively.


## Changing Robot Stats
To create a **variant robot** with different stats like health and attack, create a new entry for said robot in ```assets/configs/enemies```.
This entry should look something like this:

```json
"newRobotVariant": {
    "name": "New Robot Variant",
    "atlasFilePath": "images/new_robot.atlas",
    "defaultSprite": "images/new_robot_default_sprite.png",
    "health": 25,
      "attack": 8,
      "attackRange": 500,
      "attackSpeed": 1.5,
      "movementSpeed": 20,
      "scale": 0.75,
      "description": "A robot that can shoot. Scary",
      "teleportCooldownSeconds": 0,
      "teleportChance": 0,
      "coinsRewarded": 2,
      "maxTeleports": 0,
      "invulnerabilityMs": 0,
      "projectileType": "enemyProjectile",
      "targetLayer": "DEFENCE",
      "attackType": "ranged",
      "teleportCooldownSeconds": 4,
      "teleportChance": 0.6,
      "maxTeleports": 3,

      "explosionDelay": 0,
      "explosionDamage": 0
  }
```
Make sure that the atlasFilePath and default Sprite are actual files in the assets folder. Default Sprite should eventually be used by the dossier, though this has not been implemented as of writing this. Make sure that your atlas file has animations for moveLeft, moveLeftDamaged, attack, attackDamaged, and default, as well as any additional animations for the variant. If your variant adds animations, you will have to add them seperately and add them to the robotAnimationController.

Once you've done this, add the new variant to the RobotType enum. For example:
```java
public enum RobotType {
    STANDARD("standardRobot"),
    FAST("fastRobot"),
    TANKY("tankyRobot"),
    BUNGEE("bungeeRobot"),
    TELEPORT("teleportRobot"),
    JUMPER("jumperRobot"),
    GUNNER("gunnerRobot"),
    GIANT("giantRobot"),
    MINI("miniRobot"),
    BOMBER("bomberRobot");

    private final String configKey;

    RobotType(String configKey) {
      this.configKey = configKey;
    }

    public String get() {
      return configKey;
    }
  }
```
Once the Enum is updated, that robot can be created in `RobotFactory.java` by using the function `createRobotType(RobotType robotType)`.
```java
  public static Entity createRobotType(RobotType robotType) {
    ConfigService configService = getConfigService();
    BaseEnemyConfig config = configService.getEnemyConfig(robotType.get());
    if (config == null) {
      config = configService.getEnemyConfig(RobotType.STANDARD.get());
    }
    return createBaseRobot(config);
  }
```
If the robot needs custom behaviour, modify the createBaseRobot class to add it. This will likely involve creating a new task and adding it to the robot. For example, the Bomber's behaviour is created like this.

```java
if (config.isBomberRobot()) {
      BomberDeathExplodeComponent explodeComp =
          new BomberDeathExplodeComponent(config.getExplosionDamage(), 1.0f);
      robot.addComponent(explodeComp);
      System.out.println("[RobotFactory] Added BomberDeathExplodeComponent to " + robot.getId());
    }
```

## Robot's Behaviour
The robot's actions are governed by a priority-based task system. It will always attempt to perform the highest-priority task it can. Depending on said action, the robot's animation will change.
- `MoveLeftTask:` This is the default idle behaviour. When no defense entity is blocking its path, it will walk in a straight line from right to left.
- `RobotAttackTask:` This is the robot's melee behavior, the robot will perform an attack action when a defense entity is in front of it.
- `JumpTask:` This is a special ability for a robot, it will allow the robot to jump (bypass) the first defense entity it encounters.   
- `ExplodeComponent:` This robot explodes on death and deal AOE damage to nearby defenders.
- `TeleportTask:` This task periodically attempts to teleport the robot to a different **lane (Y-position)** while keeping its X constant.  
  - Controlled by `cooldownSec` (seconds between teleport attempts), `chance` (0–1 probability), and `maxTeleports` (cap or unlimited).  
  - Uses automatic **lane discovery**: scans tiles with `TileStorageComponent` to find valid Y positions. At least 2 lanes are required.  
  - Teleportation is **deterministic at boundaries** (chance = 0 means never, chance = 1 means always when cooldown elapses).  
  - Each successful teleport resets the cooldown and increments the teleport counter.  
- `BungeeSpawnTask:` This task triggers the teleport animation for a bungee robot, and prevents other tasks such as MoveLeftTask and RobotAttackTast until teleport is complete

For a full breakdown of the teleport or bungee spawn tasks, see the relevant wiki pages: [Bungee Robot](Bungee-Robot) [Teleport Robot](Teleport-Robot)

## Death, Currency & Hit Flash

When a robot's health reaches zero, the setHealth() method within the CombatStatsComponent triggers a [despawnRobot event](https://github.com/UQcsse3200/2025-studio-3/wiki/Robot-Despawn-Component). This event is handled by the game area the robot is in, which then removes the robot's entity from the game world. This ensures that robots are properly cleaned up upon death. 

In addition, the despawnRobot event triggers a function that increases the user's out-of-game currency and the amount it increases is varies for each Robot type.

```java
    int coins;
    CoinRewardedComponent coinsRewarded = unit.getComponent(CoinRewardedComponent.class);
    if (coinsRewarded == null) {
      coins = 0;
    } else {
      coins = coinsRewarded.getCoinAmount();
    }

    unit.getEvents()
        .addListener(
            ENTITY_DEATH_EVENT,
            () -> {
              increaseOutGameCurrency(coins);
              requestDespawn(unit);
              ServiceLocator.getWaveService().onEnemyDispose();
              robots.remove(unit);
            });
```

To provide feedback when a robot takes damage, the `hitmarker` event is triggered in the TouchAttackComponent when a collision occurs. This event is handled by the  [Hit-Marker Component](https://github.com/UQcsse3200/2025-studio-3/wiki/Hit-Marker)
which briefly alters the robot's opacity.

## Fail State
When the robot reaches the left side of the map, a message will appear on the terminal to alert the player that the game has ended. This is handled in the ```LevelGameArea.java``` where a checkGameOver condition is implemented to keep track of the enemy's position and if they have reached the end, a trigger event is triggered to display the gameover window-- more details can be found in [Game-Over- Window](https://github.com/UQcsse3200/2025-studio-3/wiki/Game-Over-Window) . This check condition happens after each frame via the render() method in ```MainGameArea.java.``` 

Here is the function:

```java
/** Checks the game over condition when a robot reaches the end of the grid */
  public void checkGameOver() {
    // check if the game is already over
    if (isGameOver) {
      return; // game is already over don't check again
    }
    // calculate the robot's position
    for (Entity robot : robots) {
      Vector2 worldPos = robot.getPosition();
      int gridX = (int) ((worldPos.x - xOffset) / tileSize);

      // check if robot has reached the end
      if (gridX <= -1) {
        isGameOver = true;
        logger.info("GAME OVER - Robot reached the left edge at grid x: {}", gridX);
        // Window activation trigger
        gameOverEntity.getEvents().trigger("gameOver");
      }
    }
  }
}
```

## Sequence Diagram
<img width="1159" height="576" alt="sequence" src="https://github.com/user-attachments/assets/b2d9f470-c040-4a36-9527-f590b54e91ea" />

## UML Diagram of a Robot entity with special abilities (optional)
<img width="800" height="1000" alt="image" src="https://github.com/user-attachments/assets/c6445c06-93ae-4a8c-8453-5e70a1394cec" />
