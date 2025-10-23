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

Updating is done using a FSM to do different behaviour depending on the current state.
The task priority is high if currently teleporting, or if ready to teleport.
Update loop:
1. Skip if maxTeleports reached 
2. If current state is NOT_TELEPORTING, stop moving, begin the teleportStart animation, play sound, and set state to DISAPPEARING
3. If current state is DISAPPEARING, check whether the teleportStart animation is finished. If it is, teleport, begin the teleportEnd animation, play sound, and set state to REAPPEARING
4. If current state is REAPPEARING, check whether the teleportEnd animation is finished. If it is, set the state to NOT_TELEPORTING

# RobotFactory Integration
```
Entity robot = RobotFactory.createRobotType(RobotType.TELEPORT);
```

- Loads TeleportRobotConfig from configs/Enemies.json.
- Attaches standard robot components (physics, collider, combat, animation, etc.).
- If ≥2 lanes discovered from tile entities, attaches a TeleportTask with config values.
- If no lanes, no teleport task is attached.


# Configuration

## JSON
configs/Enemies.json contains a "teleportation" entry, e.g.:
```
"teleportRobot": {
      "name": "Teleport Robot",
      "atlasPath": "images/entities/enemies/teleport_robot.atlas",
      "assetPath": "images/entities/enemies/teleport_robot_default_sprite.png",
      "health": 32,
      "attack": 8,
      "movementSpeed": 28,
      "attackType": "melee",
      "scale": 1,
      "description": "A Robot equipped with a warp core for teleportation. Watch your back.",
      "teleportCooldownSeconds": 5,
      "teleportChance": 0.5,
      "coinsRewarded": 2,
      "maxTeleports": 3,
      "invulnerabilityMs": 150,

      "explosionDelay": 0,
      "explosionDamage": 0
    }
```
This config defines the teleport chance, cooldown, and maximum number of teleports. All other robotTypes have 0s for these values to ensure they do not teleport even if given the TeleportTask by mistake.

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



