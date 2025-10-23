This page documents the Gunner Robot enemy feature, its configuration, factory integration, and testing strategy.

# Overview

Gunner enemies are driven by a new ```GunnerAttackTask``` that allows them to shoot projectiles at defense entities. 

# How It Works

## GunnerAttackTask

Purpose: Shoot projectiles at defense entities--mixing the playstyle of the game, forcing the player to adapt to the game.

Class: ```core/src/main/com/csse3200/game/components/tasks/GunnerAttackTask.java```

Constructor: 
```
public GunnerAttackTask(float attackRange, short targetLayer);
```
* @param attackRange - the attack range for the gunner to shoot
* @param targetLayer - target type

Update loop:

1. Check for the nearest visible target using getNearestVisibleTarget().
2. If a valid target is found within attackRange, the gunner triggers an attack sequence.
3. The projectile is created via the ```ProjectileFactory```, assigned a target layer, speed, and damage.
4. The gunner enters a cooldown period before it can attack again.
5. If no target is visible, the task pauses until one is detected.
6. This system ensures that ranged enemies behave intelligently and only attack when targets are in range.

# RobotFactory Integration

- Loads GunnerRobotConfig from configs/Enemies.json.
- Attaches standard robot components (physics, collider, combat, animation, etc.).
- Adds a ```GunnerAttackTask``` and ```MoveLeftTask``` with parameters defined in the configuration file.
- The gunner’s projectile type and target layer are passed to the ProjectileFactory when firing.




# Configuration

## JSON
configs/Enemies.json contains a "gunnerRobot" entry, e.g.:
```
   "gunnerRobot": {
      "name": "Gunner Robot",
      "atlasPath": "images/entities/enemies/gunner_robot.atlas",
      "assetPath": "images/entities/enemies/gunner_robot_default_sprite.png",
      "health": 25,
      "attack": 10,
      "attackRange": 500,
      "attackSpeed": 1.5,
      "movementSpeed": 20,
      "scale": 0.75,
      "description": "A robot that can shoot. Scary",
      "teleportCooldownSeconds": 0,
      "teleportChance": 0,
      "coinsRewarded": 1,
      "maxTeleports": 0,
      "invulnerabilityMs": 0,
      "projectileType": "enemyProjectile",
      "targetLayer": "DEFENCE",
      "attackType": "ranged",

      "explosionDelay": 0,
      "explosionDamage": 0
    },
```

## Testing
See [GunnerAttackTask Tests](https://github.com/UQcsse3200/2025-studio-3/wiki/Gunner-Robot-Enemy-Test-Plan)

## Resource Requirements 
The atlas from atlasFilePath must be loaded before robot creation:

## Spawning in Game:
1. Register tile entities with TileStorageComponent.
2. Ensure the atlas is loaded.
3. Spawn and register robot:


Create robot in levelGameArea:
```
unit = RobotFactory.createRobotType(RobotFactory.RobotType.GUNNER);
```
## Gunner Robot Feature Current State
The Gunner Robot Feature has been temporarily disabled from the gameplay due to projectile issues. In simple 1-1 combat situations, all the bullets can damage a defense as shown in: [Gunner Robot Enemy Test Plan](https://github.com/UQcsse3200/2025-studio-3/wiki/Gunner-Robot-Enemy-Test-Plan#key-behaviours-verified)
However, in more advanced cases where there are multiple defenses/projectiles on screens, some of the bullets do not damage the defense. An example shown on this ticket: [Gunner Robot Projectiles not consistently damaging defences](https://github.com/UQcsse3200/2025-studio-3/issues/367)
As such, its spawn chance has been set to 0 so that it won't spawn on any levels
Example:

```{
  "config": {
    "levelOne": {
      "levelNumber": 1,
      "isSlotMachine": false,
      "mapFile": "images/backgrounds/level_map_grass.png",
      "rows": 5,
      "cols": 10,
      "waves": [
        {
          "waveWeight": 8,
          "minZombiesSpawn": 1,
          "spawnConfigs": {
            "standard": { "cost": 2, "chance": 0.55 },
            "fast": { "cost": 3, "chance": 0.3 },
            "jumper": { "cost": 3, "chance": 0.00 },
            "tanky": { "cost": 5, "chance": 0.15 },
            "bungee": { "cost": 4, "chance": 0 },
            "teleport": { "cost": 6, "chance": 0.05 },
            "bomber": { "cost": 6, "chance": 0.05 },
            "gunner": { "cost": 6, "chance": 0.00 },
            "giant": { "cost": 10, "chance": 0.1 }
          }
        },

```


