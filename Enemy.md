# Introduction
The `NPCFactory` Class contains methods for creating different types of Non-Player Character (NPC) entities in the game. This documentation will cover the creation and behaviour of robots.

# Key Features
1. **Spawning:**
Enemy spawns on the right side of a valid lane.
2. **Lane Traversal:**
Enemy walks to the left of their lane at a certain pace
3. **Collision and Attack:**
When an enemy collides with a defence, it stops walking and deals damage periodically (how much damage?)
4. **Health and Death:**
Determine how much health the enemy has, and trigger a death when it reaches zero
5. **Currency Drop on Death:**
Trigger a drop of parts/scrap upon the death of a robot for the player to collect
6. **Fail State:**
Trigger a fail state (game over) if an enemy reaches the far left side of the screen


## Create Robot
```java
public static Entity createRobot(Entity target)
```
## LeftMovementTask

## UML Diagram
