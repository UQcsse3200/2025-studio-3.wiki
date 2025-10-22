# On this page
- [`ProjectileFactoryTest`](#`ProjectileFactoryTest`)
- [`AttackTaskTest`](#`AttackTaskTest`)
  
# `ProjectileFactoryTest`
## Test Objectives 
- Ensure `ProjectileFactory` creates a valid projectile entity
- Ensure the projectile entity has all required components
- Ensure the projectile entity has correct behavior for its properties

## Method
JUnit tests were implemented in `ProjectileFactoryTest`.

### Test Setup
- Mocked and registered all necessary services

### Projectile creation tests
- Verify `ProjectileFactory.createProjectile(path, damage)` creates a not null, valid entity
- Verify projectile entity has:
    - PhysicsComponent
    - ColliderComponent
    - HitBoxComponent
    - TouchAttackComponent
    - CombatStatsComponent
    - TextureRenderComponent
- Verify the HitBoxComponent is attached to the PROJECTILE layer
- Verify the CombatStatsComponent has correct health and damage values

# `AttackTaskTest`
## Test Objectives
- Ensure projectiles are spawned when entity enters attack mode
- Ensure multiple projectiles are spawned from one defense entity
- Ensure each defense entity shoots projectiles at an enemy in its attack range
- Ensure projectiles are spawned at the defense entity's location
- Ensure projectiles collide with robots
- Ensure projectiles apply damage on collision
- Ensure projectiles de-spawn upon collision  

## Method
JUnit tests were implemented in `AttackTaskTest` class to validate the attack functionality of the projectile.  

### `AttackTaskTest`
- `attackWhenInRange()` - Verify that the human defence will begin to attack as soon as a Robot enters its firing range
- `noAttackWhenOutOfRange()` - Verify that the human defence won't start attacking if there is a robot outside its firing range
- `startTriggersAttackStartAndFire()` - Verify that calling start() on the attack task triggers both the "attackStart" and "fire" events immediately
- `firesAfterCooldown()` - Checks that the human correctly waits for the cooldown period between fires
- `firesMultipleTimesOverTime()` - Checks through a period of time that the robot has been firing consistently as expected

## Visual Testing
Projectiles despawn when they collide with a robot. It applies damage to the robot as well (as seen by the robot entity flickering upon collision with a sling shot).
![ezgif-28401b872e3379](https://github.com/user-attachments/assets/39fba509-15de-4a2b-a21d-64226da30385)
