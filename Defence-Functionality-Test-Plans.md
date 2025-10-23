# On this page
- [`TargetDetectionTasksTest`](#`TargetDetectionTasksTest`)
- [`AttackTaskTest`](#`AttackTaskTest`)
- [`IdleTaskTest`](#`IdleTaskTest`)
- [`ProjectileFactoryTest`](#`ProjectileFactoryTest`)
- [`DefenceFactoryTest`](#`DefenceFactoryTest`)
- [`GeneratorFactoryTest`](#`GeneratorFactoryTest`)
- [`DefenderStatsComponentTest`](#`DefenderStatsComponentTest`)
- [`GeneratorStatsComponentTest`](#`GeneratorStatsComponentTest`)

# `TargetDetectionTasksTest`
## Test Objectives
- Ensure enemies are detected when they are in the same lane as the entity and in the entity's attack range
- Ensure task priority is calculated correctly, based on enemy locations
- Ensure the correct enemy is found as a target

## Method
JUnit test suite was implemented in `TargetDetectionTasksTests` to ensure correct distance calculations, correct priorities and correct interaction with the physics (raycasting) system to detect enemies

## Test Setup
- Mocked and registered various game services
- Created a concrete implementation of `TargetDetectionTasks`
- Mocked `LevelGameArea`
- Mocked a defense entity
- Spied on a `TestTargetDetectionTasks`and mocked a `TaskRunner`

## Tests
- `constructorTest()` - Ensures all fields are correctly initialised
- `getDistanceToTargetNullTest()` - Check that `null` is returned if there is no target in the lane and attack range
- `getDistanceToTargetTest()` - Check correct distance calculation between an entity and a valid target (correct lane and in attack range)
- `getPriorityActiveTest()` - Check the priority returns as expected for targets in and outside the attack range, when the task is active
- `getPriorityInactiveTest()` - Check the priority returns as expected for targets in and outside the attack range, when the task is inactive
- `getAllTargetsTest()` - Check that only valid enemy and boss targets with valid components are detected
- `getNearestVisibleTargetTest()` - Check that a raycast correctly identifies a valid target
- `getNearestVisibleTargetNoHitTest()` - Check that no targets (`null` return) are detected when a raycast fails to find a target

# `AttackTaskTest`
## Test Objectives
- Ensure projectiles are spawned when entity enters attack mode
- Ensure multiple projectiles are spawned from one defense entity
- Ensure each defense entity shoots projectiles at an enemy in its attack range
- Ensure projectiles are spawned at the defense entity's location
- Ensure projectiles collide with robots
- Ensure projectiles apply damage on collision
- Ensure projectiles de-spawn upon collision
- Ensure attack cooldown and fire rate functions correctly

## Method
JUnit tests were implemented in `AttackTaskTest` class to validate the attack functionality of the projectile.  

### `AttackTaskTest`
- `attackWhenInRange()` - Verify that the human defence will begin to attack as soon as a Robot enters its firing range
- `noAttackWhenOutOfRange()` - Verify that the human defence won't start attacking if there is a robot outside its firing range
- `startTriggersAttackStartAndFire()` - Verify that calling start() on the attack task triggers both the "attackStart" and "fire" events immediately
- `firesAfterCooldown()` - Checks that the human correctly waits for the cooldown period between fires
- `firesMultipleTimesOverTime()` - Checks through a period of time that the robot has been firing consistently as expected
- `enableDownFireRate()` - Checks that doubling fire rate halves the cooldown period and triggers the `doubleAttackStart` event
- `resetFireRate()` - Checks that resetting the fire rate restores the cooldown period and triggers the `attackStart` event

## Visual Testing
Projectiles despawn when they collide with a robot. It applies damage to the robot as well (as seen by the robot entity flickering upon collision with a sling shot).
![ezgif-28401b872e3379](https://github.com/user-attachments/assets/39fba509-15de-4a2b-a21d-64226da30385)

# `IdleTaskTest`
## Test Objectives
- Ensure entities enter and remain in idle state when no enemies are in range
- Ensure entities leave the idle state when an enemy enters the attack range
- Ensure the `idleStart` event triggers correctly

## Method
Test methods were implemented in `IdleTaskTest` to validate entity behaviour when enemies were inside and outside the entity's attack range.

### Test Setup
- Mocked and registered game services
- Mocked IdleTask and defender entity

### Tests
- `idleWhenOutOfRange()` - Checks that entity remains in the idle state when no targets are in the attack range
- `notIdleWhenInRange()` - Checks that the entity leaves the idle state when a target enters the attack range
- `updateShouldTriggerIdleStartEvent()` - Checks that the event `idleStart` is triggered when the task updates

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

# `DefenceFactoryTest`
## Test Objectives
- Ensure a valid, not null defense entity is created
- Ensure defense entity has all necessary components
- Ensure defense entity's tasks behave as expected

## Method
JUnit tests were implemented in `DefenceFactoryTest`.

### Test Setup
- Mocked and registered game services
- Mocked defense entities with mock configs

### Test defense unit creation is not null
`DefenceFactory.createDefenceUnit(mockConfigService.getDefenderConfig(defense))` on each defense entity should return not null

### Test defense unit has necessary components
`DefenceFactory.createDefenceUnit(mockConfigService.getDefenderConfig(defense))` called on each defense unit returns an entity with all the necessary components:
- PhysicsComponent
- ColliderComponent
- HitboxComponent
- DefenderStatsComponent
- AITaskComponent
- AnimationRenderComponent
- HitMarkerComponent

### Test defense unit AITasks for each direction
Ensures the correct tasks and properties are assigned based on the defender's config. AttackTask should be the first assigned task followed by IdleTask. Both tasks should have the correct direction and range.

### Test defense unit animation
Each defense unit should have an idle and attack animation.

### Test creating base defender
Ensure a base defender is created with the correct components.

# `GeneratorFactoryTest`
## Test Objectives
- Ensure a valid, not null generator entity is created
- Ensure generator entity has all relevant components
- Ensure generator entity's tasks behave as expected

## Method
JUnit tests were implemented in `GeneratorFactoryTest`.

### Test Setup
- Mocked and registered game services (such as Physics, Resource, Profile and Config Services)
- Mocked defense entities with mock configs

### Test generator unit creation is not null
`GeneratorFactory.createGeneratorUnit(mockConfigService.getGeneratorConfig(defence))` on each generator entity should not return null

### Test generator unit has required components
`GeneratorFactory.createGeneratorUnit(mockConfigService.getGeneratorConfig(defense))` called on each generator unit returns an entity with all the necessary components:
- PhysicsComponent
- ColliderComponent
- HitboxComponent
- GeneratorStatsComponent
- AnimationRenderComponent
- HitMarkerComponent

### Healer entity correctly increments health
Ensures that the heal event trigger correctly increments the generators' health by 20HP.

### Test generator unit animation
Each generator unit should have an idle animation. The healer generator unit should have a healing animation.

### Test creating base generator
Ensure a base generator is created with the correct components.

# `DefenderStatsComponentTest`
## Test Objectives
- Ensure all internal values are correctly updated with getter/setter methods
- Ensures `CombatStatComponent` functions follow through as desired

## Method
JUnit tests were implemented in `DefenderStatsComponentTest`.

### Test Setup
- Mocked and registered game services Profile and Skillset (for upgrade bonuses)

### Test unit dies on 0HP
Ensures that if a defence unit's health is set to 0, the defender is marked as dead

### Test setting of both positive and negative values
Ensures that all setter methods maintain that attribute values are always non-negative.

# `GeneratorStatsComponentTest`
## Test Objectives
- Ensure all internal values are correctly updated with getter/setter methods
- Ensures `CombatStatComponent` functions follow through as desired

## Method
JUnit tests were implemented in `GeneratorStatsComponent`.

### Test unit dies on 0HP
Ensures that if a generator unit's health is set to 0, the defender is marked as dead

### Test setting of both positive and negative values
Ensures that all setter methods maintain that attribute values are always non-negative.

### Test generator specific attributes
Ensures that all generator specific attributes, such as interval and cost, are get/set correctly
