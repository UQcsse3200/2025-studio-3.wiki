# Introduction
The `DefenceFactory` Class contains methods for creating different types of defense entities. This documentation covers the creation and behaviour of all defense entities available in the game.

# Key Features
- **Creation**: `create` methods in the `DefenceFactory` create each type of available defense entity. The configuration for defense entities are loaded in from a JSON file **FILE**
- **Enemy Detection**: The `TargetDetectionTasks` Class is an abstract class implemented by `IdleTask` and `AttackTask`. These tasks detect enemy entities. The defense entity remains idle if the enemy is outside the attack range, else it attacks the enemy.
- **Entity Death**: As soon a defence entity is spawned, it is listening for a death event that is triggered by the health being set to zero.

# Defense Entity Designs

# Entity Creation
`DefenceFactory` reads the `NPCConfigs` class and the config file for defences, called `Defences.json`. Using this class, any game area class extending from `GameArea` (abstract) can use `DefenceFactory` to generate a new defender entity and register it for usage with the `EntityService`.
## Usage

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