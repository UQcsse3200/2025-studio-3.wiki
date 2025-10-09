# Introduction

`Boss Entities` are specialised enemy units instantiated through the BossFactory class. They represent high-difficulty encounters designed to appear during predefined waves. Each boss features unique attributes, behaviour patterns, and combat mechanics that differentiate them from standard enemies.


## Key Features

*  `Dynamic Boss Creation`: Uses BossFactory to instantiate bosses of different types (SCRAP_TITAN, GUN_BOT, SAMURAI_BOT) via enumerations.

* `Configurable Design`:  Each boss’s attributes and assets are defined externally in JSON.

* Distinct AI Behaviour:

    1. `Scrap Titan`: Melee-focused, heavy attacks.
    2. `Gun Bot`: Ranged attack pattern with projectile firing events.
    3. `Samurai Bot`: Alternating sword and slash attacks with timed animation cycles.

* `Modular Animation System`: Independent animation handling for movement, attack, and death sequences with timed resets using Timer.Task.

## Implementation 
* `Touch-based attack`:  The Touch-based attack is a type of attack where the boss deals damage by coming into physical contact with another entity. The damage is triggered automatically on collision when the boss's hitbox overlaps the target. For example, if the samuraiBot moves into a player unit,it immediately deals damage and triggers its attack animations.
 
* `Death Handling`: Boss triggers a death animation before despawning. A boolean flag ensures death logic run only once, preventing bugs and ensuring smooth gameplay.

* `Event-Driven Mechanics`: Attack, death, and despawn actions are triggered via events, allowing flexible interactions with the game world.

* `Integration With Game Systems`: The boss interacts smoothly with the game grid, spawns correctly in levels, and coordinates with enemy waves.

To spawn the boss entity, use the public `public void spawnBossProjectile(Entity boss)` method, wherein `Entity boss` is the type of boss. The bosses are to be spawned after every wave. Additionally, the death of the boss marks the end of the wave. The bosses are to be spawned in `LevelGameArea.java`.

Example of implementation in `LevelGameArea.java`:

<pre>
spawnBossProjectile(scrapTitan);
spawnBossProjectile(samuraiBot);
spawnBossProjectile(gunBot);
</pre>

## Changing Boss Stats
The stats can be changed in the `boss.json` file, under `assets/configs/`. To change a particular stat of a boss entity, simply change the value corresponding to the attribute you wish to update.
<pre>
{
  "scrapTitan": {
    "name": "Scrap Titan",
    "atlasFilePath": "images/entities/enemies/Scrap-titan.atlas",
    "health": 20,
    "attack": 50,
    "scale": 3.0,
    "speed": 18,
  },
"samuraiBot": {
    "name": "Samurai Bot",
    "atlasFilePath": "images/entities/enemies/samurai_Bot.atlas",
    "health": 20,
    "attack": 35,
    "scale": 2.5,
    "speed": 22
},
  "gunBot": {
    "name": "Gun Bot",
    "atlasFilePath": "images/entities/enemies/gun_Bot.atlas",
    "health": 500,
    "attack": 10,
    "scale": 2.0,
    "speed": 10,
    "range": 250.0
  }
 }
</pre>

## Basic boss behaviours
Every boss entity is equipped with two animations:
* `walk/moveLeft`: Triggered as a loop by `Timer.Task()`.
<pre>
Timer.schedule(
       new Timer.Task() {
           @Override
           public void run() {
                 animator.startAnimation("moveLeft");
                 }
           },
           1.05f);
</pre>

* `death`: Triggered by the `CombatStatsComponent`, when the health of the boss entity ≤ 0.
<pre>
public Boolean isDead() {
    return health == 0;
  }
</pre>
<pre>
public void handleDeath() {
    if (isDead()) {
      if (entity.getComponent(DefenderStatsComponent.class) != null
          || entity.getComponent(GeneratorStatsComponent.class) != null) {
        entity.getEvents().trigger("defenceDeath");
        logger.info("Human has died!");
      } else {
        entity.getEvents().trigger("entityDeath");
      }
    }
  }
</pre>
`entity.getEvents().trigger("entityDeath");` is responsible for triggering a death event.


## Attack Types
Each boss entity has a different type of attack.
* `Punch (Scrap Titan)`: As the name suggests, the scrap titan punches the defence entity upon contact.
* `Sword (Samurai Bot)`: The boss swings the sword at the defence entity upon contact.
* `Slash (Samurai Bot)`: The boss jumps and slashes the defence entity upon contact. This attack will be triggered after every three `Sword` attacks.
* `Gun (Gun Bot)`: Projectiles (fireballs) are released by the Gun Bot from a long range.

The attacks are triggered conditionally.
<pre>
TouchAttackComponent touch = boss.getComponent(TouchAttackComponent.class);
    RobotAnimationController controller = boss.getComponent(RobotAnimationController.class);
    boss.getEvents()
        .addListener(
            "fire",
            () -> {
              if (isGunBot) {
                animator.startAnimation("gun");
                Timer.schedule(
                    new Timer.Task() {
                      @Override
                      public void run() {
                        boss.getEvents().trigger("fireProjectile", boss);
                      }
                    },
                    0.3f);

                Timer.schedule(
                    new Timer.Task() {
                      @Override
                      public void run() {
                        animator.startAnimation("walk");
                      }
                    },
                    1.2f);
              }
            });
</pre>

To differentiate between `Sword` and `Slash` attacks of the Samurai Bot, `final int[] samuraiAttackCount` method is implemented to track the number of `Sword` attacks and trigger the `Slash` attack.

<pre>
final int[] samuraiAttackCount = {0};
    boss.getEvents()
        .addListener(
            "attack",
            target -> {
              if (isSamurai) {
                samuraiAttackCount[0]++;

                if (samuraiAttackCount[0] % 3 == 0) {
                  animator.startAnimation("slash");
                  Timer.schedule(
                      new Timer.Task() {
                        @Override
                        public void run() {
                          animator.startAnimation("walk");
                        }
                      },
                      1.8f);
                } else {
                  animator.startAnimation("sword");
                  Timer.schedule(
                      new Timer.Task() {
                        @Override
                        public void run() {
                          animator.startAnimation("walk");
                        }
                      },
                      1.8f);
                }
              } else {
                animator.startAnimation("punch");
                Timer.schedule(
                    new Timer.Task() {
                      @Override
                      public void run() {
                        animator.startAnimation("moveLeft");
                      }
                    },
                    1.05f);
              }
            });
</pre>

## UML Diagram
<img src="https://github.com/user-attachments/assets/43a41a73-2d26-4feb-a3d6-36ea2e0860ef" width="400">

# Testing

## Unit Tests
* Three components, `BossFactory`, `BossAttackTask`, `LevelGameArea` are being tested.
### 1. `BossFactoryTest`: 
* `shouldCreateScrapTitanWithCorrectComponentsAndStats`, `shouldCreateSamuraiBotWithCorrectComponentsAndStats`: Ensures that the bosses loaded with correct stats, touch attack (melee) component, and physics setup.
* `shouldCreateGunBotWithCorrectComponentsAndStats`: Checks if the Gun Bot is created with correct stats and no touch attack component thus ensuring attack logic for ranged attacks.
* `assertPhysicsLayers`: Checks if the boss collider and hitbox belong to the `PhysicsLayer.Boss` layer. Ensures consistent collision behaviour.

Located in `src/test/com/csse3200/game/entities/factories/BossFactoryTest.java`  


### 2. `BossAttackTask`: 
* `getNearestVisibleTarget()`: To correctly identify the nearest target in the same lane and within range.
* `update()`: To check that `"fire"` events are triggered only after cooldown time ends.
* `start()`: Ensures `attackStart` and `"fire"` events are triggered when task begins.
* `getActivePriority()` & `getInactivePriority()`: Ensures correct priority values are returned.
* `isTargetInSameLane()`: To check if it correctly decides if two entities lie in the same column.
* `getAllTargets()`: Verify it only collects entities with physics layer PhysicsLayer.NPC . 

Located in `src/test/com/csse3200/game/components/tasks/BossAttackTaskTest.java` 


### 3. LevelGameArea:

**spawnBossShouldCreateAndPlaceBossCorrectly():**

> ```java
> mockedBossFactory.verify(() -> BossFactory.createBossType(BossFactory.BossTypes.SCRAP_TITAN));
> ```
> 
> Verifies that `spawnBoss()` calls `BossFactory.createBossType()` with correct boss type (e.g., `SCRAP_TITAN`).
> 
> ```java
> assertEquals(1, area.spawned.size());
> assertEquals(fakeBoss, area.spawned.get(0));
> ```
> 
> Checks the boss is actually added to the game area after creation, and verifies that only one boss is spawned at a time.
> 
> ```java
> assertEquals(expectedX, bossPos.x, 0.01f);
> assertEquals(expectedY, bossPos.y, 0.01f);
> ```
> 
> Validates that the boss's position is correctly calculated based on tile size, spawn row, and offset values. Confirms that the spawning coordinates are correct.
> 
> ```java
> assertEquals(expectedScaleY, spawnedBoss.getScale().y, 0.01f);
> ```
> 
> Checks that the boss's vertical scaling is correct relative to tile size.
> 
> ```java
> area.setScaling();
> area.setWaveManager(waveManager);
> ServiceLocator.registerGameArea(area);
> ```
> 
> Ensures `spawnBoss()` operates correctly in a fully configured environment.

Located in `src/test/com/csse3200/game/areas/LevelGameAreaTest.java`