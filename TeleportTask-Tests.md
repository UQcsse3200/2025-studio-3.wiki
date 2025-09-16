# TeleportTask Tests

Unit tests for `TeleportTask` ensure teleport logic behaves correctly under fixed conditions.

---

## Setup
- Uses **JUnit 5**.
- Registers a fixed `GameTime` (`0.5s/frame`) via `ServiceLocator` for deterministic cooldowns.
- Cleans up services after each test.

---

## Test Cases

- **teleportsAfterCooldown:**  
  With `cooldown=1s`, `chance=1`, unlimited teleports → entity changes to a different lane after 2 updates.

- **stopsAfterMaxTeleports:**  
  With `maxTeleports=1` → entity teleports once, then stays fixed across further updates.

- **doesNotTeleportWhenChanceZero:**  
  With `chance=0` → entity never teleports, Y remains constant.

---

## Run
```bash
./gradlew :core:test --tests com.csse3200.game.components.tasks.TeleportTaskSimpleTest