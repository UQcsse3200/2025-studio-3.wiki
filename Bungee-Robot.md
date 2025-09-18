# Introduction
The `Bungee Robot` is a type of robot that will spawn on any defence if it is the most right-hand-side in a lane. It will spawn almost on top and start attacking immediately, making it slightly more powerful

## Key Features
*  **Spawning:**
Bungee Robot spawns on a defence, making it powerful


## Usage
The `spawnRobot(x,y)` method in `levelGameArea.java` spawns a bungee robot if you specify that type
```java
spawnRobot(6,7, RobotType.BUNGEE);
```
This will ignore the coordinates and route to the spawnRobotOnDefence function which will spawn the bungee robot on a random defence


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


