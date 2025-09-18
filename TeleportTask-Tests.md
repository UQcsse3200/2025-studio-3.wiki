# TeleportTask Tests

Unit tests for `TeleportTask` verify cooldown handling, probability edges, lane constraints, and invariants.

---
## Demo

<iframe width="560" height="315"
  src="https://youtu.be/oXMaFYOl2qQ## "
  title="YouTube video player"
  frameborder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
  allowfullscreen>
</iframe>


## Setup
- Uses **JUnit 5**.
- Fixed timestep (`0.5s/frame`) via a custom `GameTime` in `ServiceLocator`.
- Cleans up services before/after each test.

---

## Test Cases

- **teleportsAfterCooldown**  
  With `cooldown=1s`, `chance=1` → entity switches to a different lane after 2 updates.

- **stopsAfterMaxTeleports**  
  With `maxTeleports=1` → entity teleports once, then remains in the same lane.

- **doesNotTeleportWhenChanceZero**  
  With `chance=0` → entity never teleports, Y stays constant.

- **noTeleportWithSingleLane**  
  With only one lane in `laneYs` → teleport never occurs.

- **maintainsXCoordinateOnTeleport**  
  X stays unchanged during teleport; Y changes to one of the lanes.

- **chanceOneAttemptsOverMultipleWindowsYEndsInLaneSet**  
  With `chance=1` across multiple cooldowns → final Y always ends in the valid lane set.

---

## Run
```bash
./gradlew :core:test --tests com.csse3200.game.components.tasks.TeleportTaskSimpleTest