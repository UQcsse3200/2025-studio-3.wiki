The Wave system controls the start, duration, end, and content of enemy waves in the game. `WaveManager` interfaces with `WaveFactory` and `EntitySpawn` to create different configurations of enemies throughout the rounds.

## Wave Logic

Currently, wave logic consists of the following:
- At the start of a level, a random order of lanes 1-5 are chosen. Lanes "activate" in this order, starting at 2 active lanes and increasing by 1 in every round. This is to create some randomness but not give the player unfortunate RNG where they need to defend a total of 5 lanes by round 2. 
- When it comes to spawning enemies in lanes, all active lanes are shuffled and placed into a random list (of length 2-5) to ensure that all lanes have similar amounts of activity. This approach has the downside of a monotonous, alternating round 1 but otherwise creates good pseudo-randomness with higher lane counts. 
- When the enemy array is exhausted, this ends the wave. For now, a wave end immediately starts the following wave but another function which detects that all enemies have been wiped out could be responsible for starting the next wave instead.

## Core Classes

### `WaveManager`
The `WaveManager` class manages the main wave loop. It is responsible for starting a wave, timing enemy spawns, and ending the wave when the enemy count runs out.

**Key Methods**

| Method | Description |
| :--- | :--- |
| `getCurrentWave()` | Returns the current wave object or number. |
| `getLane()` | Determines and returns the next lane to spawn an enemy in. |
| `update()` | Called by the main game loop; checks the interval for spawning enemies. |
| `initialiseNewWave()` | Increments the wave counter and gets a new list of enemies to spawn. |

---

### `EntitySpawn`
The `EntitySpawn` class is responsible for the creation of enemy entities based on wave data.

**Key Methods**

| Method | Description |
| :--- | :--- |
| `EntitySpawn(wave)` | Spawns enemies using a default weight configuration. |
| `EntitySpawn(wave, robotWeight)` | Spawns enemies with a fixed weight, determining spawn quantity. |
| `spawnEnemiesFromConfig()` | Builds and returns an array of enemy entities based on weight and wave variables. |

---

### `WaveFactory`
The `WaveFactory` class acts as a data provider, supplying the specific configuration for each wave from a predefined source.

**Key Methods**

| Method | Description |
| :--- | :--- |
| `getWave()` | Retrieves the corresponding wave configuration based on the current wave number. |
| `getWaveWeight()` | Returns the maximum weight (spawn budget) for the current wave. |
| `getMinZombiesSpawn()` | Returns the minimum number of enemies that must spawn in the wave. |
| `getExpGained()` | Returns the total experience points (EXP) gained for completing the wave. |

---

## Usage & Workflow

The methods within the wave system are mostly self-contained and follow a clear lifecycle. The typical flow for starting a new wave is:

1.  The game's state manager determines a new wave should begin (currently, this happens automatically).
2.  `WaveManager.initialiseNewWave()` is called to set up the next wave (currently, called by WaveManager itself).
    -   This method internally communicates with `WaveFactory` to get the new wave's configuration (enemy types, weight, etc.).
3.  On each game tick, the main game loop calls `WaveManager.update()`.
    -   The `update()` method checks if it's time to spawn a new enemy.
    -   If so, it uses `EntitySpawn` to create and place the enemy entities into the game world.
4.  The wave continues until all enemies from its configuration have been spawned and subsequently defeated.

## UML Diagram

![Wave System UML Diagram](https://github.com/user-attachments/assets/edb44fec-a171-40ff-8083-662402159813)