# Introduction
The `Bungee Robot` is a type of robot that will spawn on any defence if it is the most right-hand-side in a lane. It will spawn almost on top and start attacking almost immediately, making it slightly more powerful

## Key Features
*  **Spawning:**
Bungee Robot spawns directly on the rightmost defence in a lane, making it dangerous without defensive barriers


## Usage
The `spawnRobot(x,y)` method in `levelGameArea.java` spawns a bungee robot if you specify that type
```java
spawnRobot(6,7, RobotType.BUNGEE);
```
This will ignore the coordinates and route to the spawnRobotOnDefence function which will spawn the bungee robot on the rightmost defence.


## BungeeSpawnTask
When the `RobotFactory` creates a bungee robot, it is given the `BungeeSpawnTask`. This task will play the spawning animation when the bungee robot is spawned, and prevent the bungee robot from moving or attacking until it has fully spawned. This helps make the bungee robot less punishing by giving you a second to prepare. The `BungeeSpawnTask` works by having an extremely high priority (above the attack and movement tasks) when created and while playing the teleport animation, but a low priority after the animation has finished. The code for this system is as follows:

```java
  public int getPriority() {
    if (finished) {
      return -1;
    } else {
      return SPAWN_PRIORITY;
    }
  }
```

## Changing Robot Stats
To create a **variant robot** with different stats like health and attack, create a new entry for said robot in ```assets/configs/enemies```.
This entry should look something like this:

This is the bungee robot:

```json
"bungeeRobot": {
    "name": "New Robot Variant",
    "atlasFilePath": "images/new_robot.atlas",
    "defaultSprite": "images/new_robot_default_sprite.png",
    "health": 20,
    "attack": 8,
    "movementSpeed": 20,
    "scale": 1,
    "description": "A new robot variant"
  }
```


