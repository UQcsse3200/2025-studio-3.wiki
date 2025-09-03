The `Attacking System` in game governs how the damage is mapped to the entities and how they interact with the hostile entities. With the introduction of projectiles in the form of lasers, the player can now be attacked from a distance.

# Key Components

* `createLaser() class`: Created this class in the Obstacle Factory to establish a base code for lasers.
* `spawnLaser() class`: Spawns laser onto the game map from the attacking entities which is implemented in ForestGame Area.
* `ProjectileBoundsComponent`: Implemented this java class in the components section to dispose off lasers once they are out of range from the game window.
* `DamageMapping`: Created this java class to track damage incurred by entity upon contact with the projectiles.


# Implementation

