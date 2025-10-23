# BomberDeathExplodeComponent Tests

Unit tests for `BomberDeathExplodeComponent` validate that the Bomber Robot correctly deals **area-of-effect (AOE)** damage to nearby entities upon death, without affecting distant entities or itself.

---

## Setup
- Uses **JUnit 5**.
- Fixed grid configuration to simulate tile-based positions.
- Each test creates bomber and target entities with `CombatStatsComponent` attached.
- Registers the `EntityService` through `ServiceLocator` for entity iteration.

---

## Demo
[Demo bomber](https://youtu.be/KAjdeRitPWo)

---

## Test Cases

- **damagesNearbyEntity**  
  Ensures entities within the explosion radius have their health reduced and death handled when the bomber dies.

- **doesNotDamageDistantEntity**  
  Verifies that entities placed outside the explosion radius remain unaffected.

- **bomberDoesNotDamageItself**  
  Ensures the bomber’s own `CombatStatsComponent` is not affected by its own explosion.

- **hitsMultipleNearbyTargets**  
  Verifies that multiple nearby entities receive damage simultaneously upon bomber death.

---

## Key Behaviours Verified
- Proper AOE damage application using tile-based distance.
- Selective targeting (ignores self, damages only valid nearby entities).
- Integration with combat stats and death handling.
- Consistent behaviour regardless of entity ordering.

---

## Related Components
- [`CombatStatsComponent`](../path/to/component)
- [`EntityService`](../path/to/entityservice)
- [`BomberDeathExplodeComponent`](../path/to/component)