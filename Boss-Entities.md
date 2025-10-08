## Introduction

`Boss Entities` are specialized enemy units instantiated through the BossFactory class. They represent high-difficulty encounters designed to appear during predefined waves. Each boss features unique attributes, behavior patterns, and combat mechanics that differentiate them from standard enemies.


## Key Features

* ### Dynamic Boss Creation: 
Uses BossFactory to instantiate bosses of different types (SCRAP_TITAN, GUN_BOT, SAMURAI_BOT) via enumerations.

* ### Configurable Design: 
Each boss’s attributes and assets are defined externally in JSON.

* ### Distinct AI Behavior:
       1. `ScrapTitan`: Melee-focused, heavy attacks.
       2.`GunBot`: Ranged attack pattern with projectile firing events.
       3.`SamuraiBot`: Alternating sword and slash attacks with timed animation cycles.

* ### Modular Animation System:
Independent animation handling for movement, attack, and death sequences with timed resets using Timer.Task.

## Implementation 
* ### Touch-based attack: 
The Touch-based attack is a type of attack where the boss deals damage by coming into physical contact with another entity. The damage is triggered automatically on collision when the boss's hitbox overlaps the target . For example ,if the samuraiBot moves into a player unit ,it immediately deals damage and triggers its attack animations .
 
* ### Death Handling:
Boss triggers a death animation before despawning. A boolean flag ensures death logic run only once , preventing the bugs and ensuring smooth gameplay.

* ### Event-Driven Mechanics:
Attack, death, and despawn actions are triggered via events, allowing flexible interactions with the game world.

* ### Integration With Game Systems:
The boss interacts smoothly with the game grid, spawns correctly in levels, and coordinates with enemy waves.



