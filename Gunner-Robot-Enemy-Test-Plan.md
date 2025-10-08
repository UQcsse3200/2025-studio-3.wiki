# GunnerAttackTask Tests

Unit tests for `GunnerAttackTask` verify correct targeting, firing behaviour, and cooldown logic to ensure that the Gunner Robot only fires at valid defense entities and behaves consistently across updates.

---
## Setup
- Uses **JUnit 5**.
- Fixed timestep (`0.5s/frame`) via a custom `GameTime` in `ServiceLocator`.
- Cleans up services before/after each test.

---

## Test Cases
- **lowPriorityWhenTargetNot**
Ensures the gunner has a negative priority when there are no visible targets.
This confirms the attack task remains inactive until a defense entity is detected.

- **fireOnceCooldownReached**
Verifies that the gunner fires exactly once after the cooldown period is reached when a target is visible.
Simulates repeated `update()` calls and checks the number of times the "fire" event is triggered.

- **doesNotFireWithoutTarget**
Ensures that the gunner does not fire when there are no valid targets detected by `getNearestVisibleTarget()`.

