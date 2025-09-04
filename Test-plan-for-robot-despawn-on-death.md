# Overview
This document describes the unit tests implemented for the `DespawnOnPlayerContactComponent`.  
These tests ensure that robots despawn correctly when colliding with the target layer (e.g., PLAYER),  
that no false despawns occur, and that coin drops and progression updates are integrated as expected.

---

# Method
To test `DespawnOnPlayerContactComponent` functionality, unit testing was implemented under  
`DespawnOnPlayerContactComponentTest`. Before tests are run, the `Entity` and `HitboxComponent` are mocked  
where needed, and events are registered on the entity.

- **test: triggersDespawnWhenPlayerContactsHitbox()**  
  *purpose:* Ensures `despawnRobot` is fired when the robot collides with a PLAYER-layer fixture.  

- **test: doesNotDespawnWhenOtherNotOnTargetLayer()**  
  *purpose:* Confirms no despawn occurs when the other fixture is on a non-target layer (e.g., NPC).  

- **test: doesNotTriggerWhenMeIsNotOurHitboxFixture()**  
  *purpose:* Ensures despawn does not occur if the “me” fixture in the collision is not the robot’s hitbox.  

- **test: doesNotTriggerWhenNoHitboxPresent()**  
  *purpose:* Verifies the component safely ignores collisions if no hitbox or null fixture exists.  

- **test: triggersWhenConfiguredForNpcLayer()**  
  *purpose:* Confirms the component works when targeting alternative layers such as NPC.  

- **test: doesNotTriggerWhenHitboxFixtureIsNull()**  
  *purpose:* Ensures no crash or false despawn when `hitbox.getFixture()` returns null.  

---

# Integration & Visual Testing
1. Spawn a robot with `DespawnOnPlayerContactComponent`.  
2. Trigger collision with PLAYER fixture → observe `despawnRobot` fired, entity removed, and coin entity spawned.  
3. Trigger collision with non-PLAYER fixture → no despawn.  
4. Repeat with multiple robots at once → confirm all despawn and drop coins correctly.  
5. Confirm no death animation plays (documented current behavior).  