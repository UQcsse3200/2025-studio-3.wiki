# Introduction
The `DefenceFactory` Class contains methods for creating different types of defense entities. This documentation covers the creation and behaviour of all defense entities available in the game.

# Key Features
- **Creation**: `create` methods in the `DefenceFactory` create each type of available defense entity. The configuration for defense entities are loaded in from a JSON file **FILE**
- **Enemy Detection**: The `TargetDetectionTasks` Class is an abstract class implemented by `IdleTask` and `AttackTask`. These tasks detect enemy entities. The defense entity remains idle if the enemy is outside the attack range, else it attacks the enemy.
- **Entity Death**: As soon a defence entity is spawned, it is listening for a death event that is triggered by the health being set to zero.

# Defense Entity Designs

# Entity Creation
`DefenceFactory` reads the `NPCConfigs` class and the config file for defences, called `Defences.json`. There are (so far) methods for creating a skeleton of a defence entity, and a specific method for creating our first defence entity, the `slingshooter`. These methods will call upon the base defender method, add and tweak necessary components and class attributes, as well as assigning the correct sprite to it. In future updates, there will be a method for creating each defence (NOT defence type, but specifically each unique defence) that we design. 

## Usage
Using the aforementioned class, any game area class extending from `GameArea` (abstract) can use its `DefenceFactory` to generate a new defender entity and register it for usage with the `EntityService`. This is the basis for spawning entities. We have simply made our own class following this design pattern for our entities. A simple usage example could be (in `ForestGameArea.java`)
```java
Entity slingShooter = DefenceFactory.createSlingShooter(robots);
```

## Changing Stats
There is now a new component called `DefenceStatsComponent`, which extends from `CombatStatsComponent`, which basically just adds functionality for the extra stats we have come up with for our defences (type, range, state, attackSpeed, critical chance). 

# Enemy Detection
## Usage
To allow a defense entity access to `IdleTask` and `AttackTask` to respond to enemy entities, the tasks must be added as a component to the entity.
The `DefenceFactory` Class has a method `createBaseDefender(Entity enemy)` that creates a basic defense entity. This base entity must have the tasks added.
```java
private static Entity createBaseNPC(List<Entity> targets, BaseDefenceConfig config)
    AITaskComponent detectionTasks = new AITaskComponent()
        .addNewTask(new IdleTask(targets, config.range));
        .addNewTask(new AttackTask(targets, config.range));

    Entity defender = new Entity()
        .addComponent(new PhysicsComponent())
        .addComponent(new HitboxComponent().setLayer(PhysicsLayer.NPC))
        .addComponent(detectionTasks);

    PhysicsUtils.setScaledCollider(defender, 0.9f, 0.4f);
    return defender;
```


# UML Diagram
![UML Diagram](https://github.com/user-attachments/assets/d8e653e7-ceee-43ef-b826-269e82826e66)
