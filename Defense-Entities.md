# Introduction
The `DefenceFactory` Class contains methods for creating different types of defence entities. In particular, there two types of human defence entities, the 'defenders' and the ['generators'](https://github.com/UQcsse3200/2025-studio-3/wiki/Defense-Generators).  This documentation covers the creation and behaviour of all defence entities available in the game.

# Key Features
- **Creation**: `create` methods in the `DefenceFactory` create each type of available defence entity. The configuration for defence entities are loaded in from a JSON file `Defences.json`
- **Enemy Detection**: The `TargetDetectionTasks` Class is an abstract class implemented by `IdleTask` and `AttackTask`. These tasks detect enemy entities. The defence entity remains idle if the enemy is outside the attack range, else it attacks the enemy.
- **Entity Death**: As soon a defence entity is spawned, it is listening for a death event that is triggered by the health being set to zero.

# Current Defence Design
<img width="639" height="731" alt="image" src="https://github.com/user-attachments/assets/4555b9d1-f6b5-44b3-9656-d107c78286bf" />


# Entity Creation
- `defences.json`- Each defence entity has a config that details its combat stats, image paths and other details.
```java
"slingshooter": {
        "health": 40,
        "range": 500,
        "name": "Slingshooter",
        "description": "Slingshots do a surprising amount of damage, even to metal robots.",
        "assetPath": "images/entities/defences/sling_shooter_1.png",
        "atlasPath": "images/entities/defences/sling_shooter.atlas",
        "projectilePath": "images/effects/sling_projectile.png",
        "soundPath": "sounds/slingshooter-place.mp3",
        "cost": 50,
        "damage": 4,
        "direction": "right",
        "numSprites": 46,
        "attackSpeed": 1,
        "critChance": 1
      }
```
- `DefenceFactory` - `createDefenceUnit(BaseDefenderConfig config)` takes a config and creates the defense entity based on details in the config file. This entity is extended from a base defender created in `createBaseDefender()` which has general physics and hitbox components common to all defense entities.
``` java
public static Entity createBaseDefender() {

    ColliderComponent solid =
        new ColliderComponent()
            .setCollisionFilter(
                PhysicsLayer.NPC,
                (short)
                    (PhysicsLayer.DEFAULT
                        | PhysicsLayer.OBSTACLE
                        | PhysicsLayer.ENEMY
                        | PhysicsLayer.BOSS));

    Entity npc =
        new Entity()
            .addComponent(solid)
            .addComponent(new PhysicsComponent().setBodyType(BodyDef.BodyType.StaticBody))
            .addComponent(new HitboxComponent().setLayer(PhysicsLayer.NPC))
            .addComponent(new HitMarkerComponent());

    npc.getComponent(PhysicsComponent.class).setBodyType(BodyDef.BodyType.StaticBody);
    PhysicsUtils.setScaledCollider(npc, 0.9f, 0.4f);
    return npc;
  }
```
# Entity spawning
- In order for an entity to be displayed in-game, it must be added to either the ALL_DEFENCES or ALL_GENERATORS constants which are explained in the [Arsenal Wiki](https://github.com/UQcsse3200/2025-studio-3/wiki/Arsenal)
``` java
static {
    ALL_DEFENCES.put("slingshooter", INITIAL_DEFENCE);
    ALL_DEFENCES.put("shield", INITIAL_DEFENCE);
    ALL_DEFENCES.put("armyguy", "levelTwo");
    ALL_DEFENCES.put("boxer", "levelThree");
    ALL_DEFENCES.put("harpoon", "levelThree");
    ALL_DEFENCES.put("mortar", "levelFour");
    ALL_DEFENCES.put("shadow", "levelFive");
  }
```
- `LevelGameArea` - In `populateUnitList`, each defense/generator entity is unlocked based on their associated level and existence in their respective constant maps within the Arsenal. 

## Entity Information
- **SlingShooter**: fires sling shot projectiles to enemies from the right
- **Army Guy**: fires bullet projectiles to enemies from the right. The bullets are fired at a fast speed
- **Shadow**: fires shock projectiles to enemies from the left (from behind the enemy).
- **Boxer**: inflicts melee damage on enemies from the right
- **Harpoon**: fires harpoon projectile that does not despawn on impact. The harpoon is able to attack all enemies in a lane.
- **Mortar**: fires a heavy-hitting canon ball onto a random position in its own lane.
- **Shield**: acts as a long-lasting defence that does not deal any damage.

## Changing Stats
There is a component called `DefenceStatsComponent`, which extends from `CombatStatsComponent`.  This adds specific attributes for the  'defender' type defence entities.  Currently the extra stats we have come up with for our defences include type, range, state, attackSpeed, and critical chance.  This is how they may be set using the stats in the config file:
```java
// attach stat component to the entity
defender
    .addComponent(
        new DefenderStatsComponent(
            config.getHealth(),
            config.getAttack(),
            config.getRange(),
            config.getAttackSpeed(),
            config.getCritChance(),
            config.getCost()))
```
When a stat is increased in game, an animation is played above the entity as a visual cue for the player.  For example, the "hp up" effect is the following:

<img width="175" height="204" alt="Screenshot 2025-10-21 at 10 51 52 am" src="https://github.com/user-attachments/assets/58813480-77f2-4b65-a049-89d78a8dc8d6" />

This is called using the spawnEffect function, an example of which can be seen below:

```java
// spawn heal effect on entity
spawnEffect(
    ServiceLocator.getResourceService()
        .getAsset("images/effects/hp-up.atlas", TextureAtlas.class),
    "hp-up",
    (new Vector2[] {pos, pos}),
    (int) tileSize,
    (new float[] {0.1f, 1.85f}),
    Animation.PlayMode.NORMAL,
    false,
    true);
```


Similarly, there also exists a class for `GeneratorStatsComponent`
Notably, there also exists `set` functions which allow for these attributes to be updated simultaneously with gameplay.

# Enemy Detection
Defender type entities have the capacity to detect when a enemy is within their range.  When this occurs, they switch from their idle to their attack state, and begin attacking the robots.

# Audio
Each defender plays a unique sound when placed onto the grid. The sound that is played is determined by the following flow (using *slingshooter* as an example):
````java
// within LevelGameArea.java
String soundPath = newEntity.getProperty("soundPath").toString();
````
Which returns the property defined in `DefenceFactory.java`:
````java
defender.setProperty("soundPath", config.getSoundPath());
````
Which returns a String as defined in `BaseDefenderConfig.java`:
````java
public String getSoundPath() {
    return soundPath;
  }
````
Which returns the path to the sound file as defined in `defenders.json`:
````java
"config": {
  "defenders": {
    "slingshooter": {
      // other stats
      "soundPath": "sounds/slingshooter-place.mp3"
    },
    // other defenders
  },
  // generators
}
````

# UML Diagram
<img width="551" height="1132" alt="DefenceFactoryUML" src="https://github.com/user-attachments/assets/c74225f1-4773-41f7-9a22-a4d005a031f8" />
