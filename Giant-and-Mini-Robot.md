This page documents the Giant + Mini Robot feature, its configuration, factory integration, and testing strategy.

# Overview

Giant + Mini enemies are driven by a new ```CarrierHealthWatcherComponent``` that allows their health to be monitored, where a mini robot is spawned if the Giant's health goes below 40%.

# How It Works

## CarrierHealthWatcherComponent

Purpose: Shoot projectiles at defense entities--mixing the playstyle of the game, forcing the player to adapt to the game.

Class: ```core/src/main/com/csse3200/game/components/npc/CarrierHealthWatcherComponent.java```

Usage: 
```java
private void addMinion(Entity unit) {
    unit.addComponent(new CarrierHealthWatcherComponent(0.4f));

```

Watcher Loop:

1. Instantiates threshold when component is added
2. Checks if current health of entity is below threshold
3. If it is, spawnMinion event is fired
4. If it is not, exit and return

# RobotFactory Integration

- Loads GiantRobotConfig and MiniRobotConfig from configs/Enemies.json.
- Attaches standard robot components (physics, collider, combat, animation, etc.).
- Adds the watcher component when giant is spawned




# Configuration

## JSON
configs/Enemies.json contains a "giantRobot" and "miniRobot" entry, e.g.:
```
"giantRobot": {
      "name": "Giant Robot",
      "atlasPath": "images/entities/enemies/tanky_robot.atlas",
      "assetPath": "images/entities/enemies/tanky_robot_default_sprite.png",
      "health": 200,
      "attack": 18,
      "movementSpeed": 7,
      "attackType": "melee",
      "scale": 1.5,
      "description": "A hulking carrier that spawns a minion when low.",
      "teleportCooldownSeconds": 0,
      "teleportChance": 0,
      "coinsRewarded": 8,
      "maxTeleports": 0,
      "invulnerabilityMs": 0,

      "explosionDelay": 0,
      "explosionDamage": 0
    },
    "miniRobot": {
      "name": "Mini Robot",
      "atlasPath": "images/entities/enemies/fast_robot.atlas",
      "assetPath": "images/entities/enemies/fast_robot_default_sprite.png",
      "health": 24,
      "attack": 6,
      "movementSpeed": 50,
      "attackType": "melee",
      "scale": 0.6,
      "description": "A small drone spawned by the Giant.",
      "teleportCooldownSeconds": 0,
      "teleportChance": 0,
      "coinsRewarded": 1,
      "maxTeleports": 0,
      "invulnerabilityMs": 0,

      "explosionDelay": 0,
      "explosionDamage": 0
    },
```

## Testing
Unit tests in source/core/src/test/com/csse3200/game/components/CarrierHealthWatcherComponentTest.java

## Resource Requirements 
The atlas from atlasFilePath must be loaded before robot creation:

## Spawning in Game:
1. Register tile entities with TileStorageComponent.
2. Ensure the atlas is loaded.
3. Spawn and register robot:


Create robot in levelGameArea:
```
unit = RobotFactory.createRobotType(RobotFactory.RobotType.GIANT);
```



