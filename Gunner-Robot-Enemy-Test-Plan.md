# GunnerAttackTask Tests

Unit tests for `GunnerAttackTask` verify correct targeting, firing behaviour, and cooldown logic to ensure that the Gunner Robot only fires at valid defense entities and behaves consistently across updates.

---
## Setup
- Uses **JUnit 5**.
- Fixed timestep (1s/frame) via a mocked GameTime in` ServiceLocator`.
- Registers mock services for rendering, physics, and entity management to avoid null references.
- Each test creates an isolated Entity instance with attached `AITaskComponent` and `PhysicsComponent`.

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

---

## Key Behaviours verified
- Correct cooldown handling between attacks.
- Proper firing logic tied to the "fire" event.
- Conditional attack behavior (only fires if target exists and is in range).
- Priority handling for AI task scheduling.

Example video below of the Gunner Robot's behaviour:
Where the enemy can detect and shoot at the defense and kill it

https://github.com/user-attachments/assets/89c3a0c8-ee58-453a-99fe-4927ae07dd9c


 

