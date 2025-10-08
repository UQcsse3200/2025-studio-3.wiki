## Introduction

`Boss Entities` are specialized enemy units instantiated through the BossFactory class. They represent high-difficulty encounters designed to appear during predefined waves. Each boss features unique attributes, behavior patterns, and combat mechanics that differentiate them from standard enemies.


## Key Features

* ### Dynamic Boss Creation: Uses BossFactory to instantiate bosses of different types (SCRAP_TITAN, GUN_BOT, SAMURAI_BOT) via enumerations.

* ### Configurable Design: Each boss’s attributes and assets are defined externally in JSON.

* ### Distinct AI Behavior:
	•       `ScrapTitan`: Melee-focused, heavy attacks.
	•	`GunBot`: Ranged attack pattern with projectile firing events.
	•	`SamuraiBot`: Alternating sword and slash attacks with timed animation cycles.



