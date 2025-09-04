# Robot Despawn Component

## Overview
The **DespawnOnPlayerContactComponent** is responsible for removing robot entities from the game world when they collide with a specified physics layer (e.g., the **PLAYER**).  
This ensures that robots are correctly despawned when touched by the player, while ignoring unrelated collisions.

---

## Responsibilities
- Listens for collision events (`collisionStart`) on the entity.  
- Verifies that the collision involves the entity’s own hitbox.  
- Checks whether the other fixture belongs to the configured **target layer** (default: `PhysicsLayer.PLAYER`).  
- Triggers a `despawnRobot` event when conditions are met.  
- Logs the despawn action for debugging.  

---

## Class Location
**Path:** `core/src/main/com/csse3200/game/components/npc/DespawnOnPlayerContactComponent.java`

---

## Usage Example
This function is integrated with the CombatStatsComponent. But can also be called seperately like the following example:
```java
Entity robot = new Entity()
    .addComponent(new HitboxComponent())
    .addComponent(new DespawnOnPlayerContactComponent(PhysicsLayer.PLAYER));
robot.create();
```
When the robot collides with a **PLAYER** fixture, the event `despawnRobot` is fired, which can be used by the game area to remove the entity or trigger follow-up effects (e.g., coin drops, progression stats).

---

## Integration
- **Progression** → Can be linked to achievement or kill counters.  
- **Currency** → Coin drop logic can subscribe to `despawnRobot`.  
- **Events**:  
  - Listens to: `collisionStart`  
  - Fires: `despawnRobot(entity)`  

---

## Limitations
- No death animation yet (robots despawn silently).  
- Requires proper setup of physics layers (`PhysicsLayer.contains`).  

---

## Tests
**Test class:** `core/src/test/com/csse3200/game/components/DespawnOnPlayerContactComponentTest.java`

### Key Cases
- ✅ Despawns when colliding with PLAYER.  
- ✅ Ignores collisions with non-target layers.  
- ✅ Safe when hitbox is missing or null.  
- ✅ Supports alternate target layers (e.g., NPC).  