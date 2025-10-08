This page documents the Teleport enemy feature, its configuration, factory integration, and testing strategy.

# Overview

Teleport enemies are driven by a new TeleportTask that allows them to periodically switch lanes (Y positions) while keeping their X constant.
This makes them unpredictable compared to other robot types.

# How It Works

## TeleportTask

Purpose: periodically teleport an enemy to a different lane

Class: core/src/main/com/csse3200/game/components/tasks/TeleportTask.java

Constructor: 
```
public TeleportTask(float cooldownSec, float chance, int maxTeleports, float[] laneYs)
```
* cooldownSec (float) – seconds between teleport attempts.
* chance (float 0–1) – probability of teleport when cooldown elapses.
* maxTeleports (int) – max teleports allowed.
* laneYs (float[]) – candidate Y positions; must contain ≥2 distinct values.

Update loop:
1. Skip if maxTeleports reached 
2. Start timer = cooldownSec
3. Each update subtracts GameTime.getDeltaTime()
4. When timer <= 0, teleport to a different Y
5. On success: increament teleportsDone, reset timer

# RobotFactory Integration
```
Entity robot = RobotFactory.createRobotType("teleportation");
```

- Loads TeleportRobotConfig from configs/Enemies.json.
- Attaches standard robot components (physics, collider, combat, animation, etc.).
- If ≥2 lanes discovered from tile entities, attaches a TeleportTask with config values.
- If no lanes, no teleport task is attached.


# Configuration

## JSON
configs/Enemies.json contains a "teleportation" entry, e.g.:
```
"teleportation": {
  "health": 50,
  "movementSpeed": 1.0,
  "teleportCooldownSeconds": 4.0,
  "teleportChance": 0.6,
  "maxTeleports": 3,
  "atlasFilePath": "images/robot_placeholder.atlas"
}
```

## Testing
See [TeleportTask Tests](https://github.com/UQcsse3200/2025-studio-3/wiki/TeleportTask-Tests)

## Resource Requirements 
The atlas from atlasFilePath must be loaded before robot creation:

## Spawning in Game:
1. Register tile entities with TileStorageComponent.
2. Ensure the atlas is loaded.
3. Spawn and register robot:
```
Entity robot = RobotFactory.createRobotType("teleportation");
robot.setPosition(spawnX, laneY);
ServiceLocator.getEntityService().register(robot);
```
or create robot in levelGameArea:
```
spawnRobot(9, 3, RobotType.TELEPORT);

```



