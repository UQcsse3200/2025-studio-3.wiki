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