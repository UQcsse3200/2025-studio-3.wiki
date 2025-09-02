# Introduction
The `DefenceFactory` Class contains methods for creating different types of defense entities. This documentation covers the creation and behaviour of all defense entities available in the game.

# Key Features
- **Creation**: `create` methods in the `DefenceFactory` create each type of available defense entity. The configuration for defense entities are loaded in from a JSON file **FILE**
- **Enemy Detection**: The `TargetDetectionTasks` Class is an abstract class implemented by `IdleTask` and `AttackTask`. These tasks detect enemy entities. The defense entity remains idle if the enemy is outside the attack range, else it attacks the enemy.
- **Entity Death**:

# Defense Entity Designs


# UML Diagram