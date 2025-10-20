# Introduction
The `DefenceFactory` Class contains methods for creating different types of defence entities. In particular, there two types of human defence entities, the 'defenders' and the ['generators'](https://github.com/UQcsse3200/2025-studio-3/wiki/Defense-Generators).  This documentation covers the creation and behaviour of all defence entities available in the game.

# Key Features
- **Creation**: `create` methods in the `DefenceFactory` create each type of available defence entity. The configuration for defence entities are loaded in from a JSON file `Defences.json`
- **Enemy Detection**: The `TargetDetectionTasks` Class is an abstract class implemented by `IdleTask` and `AttackTask`. These tasks detect enemy entities. The defence entity remains idle if the enemy is outside the attack range, else it attacks the enemy.
- **Entity Death**: As soon a defence entity is spawned, it is listening for a death event that is triggered by the health being set to zero.

# Defence Entity Designs
The basic sling shooter sprite:

![sling_shooter](https://github.com/user-attachments/assets/d34a2b71-26ab-4526-959d-50083466ea33)

The Riot Shield sprite:

<img width="714" height="478" alt="1" src="https://github.com/user-attachments/assets/6515045a-8468-4ea7-b468-1f29778c646d" />

The army guy sprite:
<img width="500" height="500" alt="army_guy_1" src="https://github.com/user-attachments/assets/352d1c90-b131-4f00-94bf-b5e41e36828a" />

The shadow sprite:
<img width="500" height="500" alt="shadow_idle1" src="https://github.com/user-attachments/assets/52f5e01c-4daf-40bb-89a9-aa119acbc4cf" />

# Entity Creation
`DefenceFactory` reads the `NPCConfigs` class and the config file for defences, called `Defences.json`. There are (so far) methods for creating a skeleton of a defence entity, and a specific method for creating each defence entity, including the `slingshooter` and the `furnace`. These methods will call upon the base defender method which adds the necessary hitbox and collider components, and then tweaks necessary components and class attributes, as well as assigning the correct sprite to it. In future updates, there will be a method for creating more defence entities that we design. 

The `DefenceFactory` Class has a method `createBaseDefender()` that creates a basic defence entity. Any further entities must have their necessary components and tasks added in their `create` method.
```java
public static Entity createBaseDefender() {

    Entity defender =
        new Entity()
            .addComponent(new PhysicsComponent().setBodyType(BodyDef.BodyType.StaticBody))
            .addComponent(new ColliderComponent())
            .addComponent(new HitboxComponent().setLayer(PhysicsLayer.NPC))
            .addComponent(new HitMarkerComponent());

    defender.getComponent(PhysicsComponent.class).setBodyType(BodyDef.BodyType.StaticBody);
    PhysicsUtils.setScaledCollider(npc, 0.9f, 0.4f);
    return defender;
  }
```

## Usage
Using the aforementioned class, any game area class extending from `GameArea` (abstract) can use its `DefenceFactory` to generate a new defender entity and register it for usage with the `EntityService`. This is the basis for spawning entities. We have simply made our own class following this design pattern for our entities. A simple usage example could be (in `ForestGameArea.java`)
```java
Entity slingShooter = DefenceFactory.createSlingShooter(robots);
```

## Entity Information
- **SlingShooter**: fires sling shot projectiles to enemies from the right
- **Army Guy**: fires bullet projectiles to enemies from the right. The bullets are fired at a fast speed
- **Shadow**: fires shock projectiles to enemies from the left (from behind the enemy).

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


## Usage
To allow a defence entity access to `IdleTask` and `AttackTask` to respond to enemy entities, the tasks must be added as a component to the entity.

# UML Diagram
<img width="551" height="1132" alt="DefenceFactoryUML" src="https://github.com/user-attachments/assets/c74225f1-4773-41f7-9a22-a4d005a031f8" />
