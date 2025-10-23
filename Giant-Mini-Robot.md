# Introduction
The `Giant Robot` is a slow, tanky robot that will spawn a `Mini Robot` upon reaching a certain threshold of its health. This threshold is currently set to half health so that the spawn of the robot matches the change in animation.

## Key Features
*  **Minion Spawning:**
Upon reaching a certain percentage of its max health, spawns a 'mini robot', a smaller robot that spawns in front of the giant. If the giant robot is attacking a defence, the mini robot will spawn behind that defence.


## Usage
The `spawnRobot(x,y)` method in `levelGameArea.java` spawns a giant or mini robot if you specify the type. E.g.
```java
spawnRobot(6,7, RobotType.GIANT);
spawnRobot(7,8, RobotType.MINI);
```
This will ignore the coordinates and route to the spawnRobotOnDefence function which will spawn the bungee robot on the rightmost defence.


## CarrierHealthWatcherComponent
This is a small component that takes an HP threshold, and triggers the `spawnMinion` command when the health goes below that threshold. 

```java
  public CarrierHealthWatcherComponent(float thresholdFrac) {
    this.thresholdFrac = Math.clamp(thresholdFrac, 0f, 1f);
  }

  public void update() {
    if (triggered) return;
    CombatStatsComponent stats = entity.getComponent(CombatStatsComponent.class);
    if (stats == null) return;

    int cur = stats.getHealth();
    if (cur <= maxHp * thresholdFrac) {
      triggered = true;
      entity.getEvents().trigger("spawnMinion");
    }
  }
```

This component is NOT added in RobotFactory, since it relies on the mini robot spawn event listener. Since the mini robot needs to be spawned, this event listener is created in LevelGameArea. This is the code for that 

In `registerRobot`:
```java
    Entity unit = RobotFactory.createRobotType(type);

    // Handles adding additional tasks for robots who spawn entities
    // I don't think these can be added to robot factory because they spawn entities
    if (type == RobotType.GIANT) {
      addMinion(unit);
    } else if (type == RobotType.GUNNER) {
      addGunnerRobotTask(unit);
    }
```

```java
  private void addMinion(Entity unit) {
    // Minion should be spawned upon reaching half health, to match the 'damaged' animation.
    unit.addComponent(new CarrierHealthWatcherComponent(0.5f));

    unit.getEvents()
        .addListener(
            "spawnMinion",
            () -> {
              Entity mini = RobotFactory.createRobotType(RobotType.MINI);

              float aheadX = unit.getPosition().x - 0.5f * tileSize;
              float spawnY = unit.getPosition().y;

              mini.setPosition(aheadX, spawnY);
              mini.scaleHeight(tileSize);

              spawnEntity(mini);
              robots.add(mini);

              mini.getEvents()
                  .addListener(
                      ENTITY_DEATH_EVENT,
                      () -> {
                        requestDespawn(mini);
                        robots.remove(mini);
                      });
            });
  }
```

## Changing Robot Stats
To change the stats of a given robot, find its config in ```assets/configs/enemies```.
The giant and mini robots should look something like this:
Then, just change the values.
```json
    "giantRobot": {
      "name": "Giant Robot",
      "atlasPath": "images/entities/enemies/giant_robot.atlas",
      "assetPath": "images/entities/enemies/giant_robot_default_sprite.png",
      "health": 200,
      "attack": 18,
      "movementSpeed": 7,
      "attackType": "melee",
      "scale": 2,
      "description": "A hulking carrier that spawns a minion when low.",
      "teleportCooldownSeconds": 0,
      "teleportChance": 0,
      "coinsRewarded": 3,
      "maxTeleports": 0,
      "invulnerabilityMs": 0,

      "explosionDelay": 0,
      "explosionDamage": 0
    },
    "miniRobot": {
      "name": "Mini Robot",
      "atlasPath": "images/entities/enemies/mini_robot.atlas",
      "assetPath": "images/entities/enemies/mini_robot_default_sprite.png",
      "health": 24,
      "attack": 6,
      "movementSpeed": 50,
      "attackType": "melee",
      "scale": 0.6,
      "description": "A small drone spawned by the Giant.",
      "teleportCooldownSeconds": 0,
      "teleportChance": 0,
      "coinsRewarded": 0,
      "maxTeleports": 0,
      "invulnerabilityMs": 0,

      "explosionDelay": 0,
      "explosionDamage": 0
    }
```

## Animation
The giant robot is intended to be a scaled up version of the tanky robot. It is intended to physically be double the size of standard robots, and as such is 128x128 instead of 64x64. However, this feature was not implemented due to all robots being scaled to the size of each tile.
<img width="128" height="128" alt="giant_robot_default_sprite" src="https://github.com/user-attachments/assets/29c462f8-d787-4066-97dc-2c2b1eeb856a" />

The giant robot does not have any unique animations, however its 'damaged' state reveals an open carrier bay. The threshold for mini robot spawning is set to 50% health so that the mini robot spawning coincides with the revealing of the carrier bay.
<img width="128" height="128" alt="moveLeftDamaged_0" src="https://github.com/user-attachments/assets/4cec7892-1da4-4e3f-a29a-fb7d6ac05c72" />

To feasibly look like it could fit inside the giant robot, the mini robot's legs and head were removed, instead using a propellor. Unfortunately since the giant robot is not scaled up to 2x the mini robot does not look like it could fit inside the giant.
<img width="64" height="64" alt="moveLeft_0" src="https://github.com/user-attachments/assets/2fe1a71b-150a-4763-b4e0-66f497bb63a2" />
<img width="64" height="64" alt="moveLeftDamaged_0" src="https://github.com/user-attachments/assets/29dcf396-d3ff-4a3d-aa9a-9a08def46355" />
