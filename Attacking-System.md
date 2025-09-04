The `Attacking System` in game governs how the damage is mapped to the entities and how they interact with the hostile entities. With the introduction of projectiles in the form of lasers, the player can now be attacked from a distance.

# Key Components

* `createLaser()`: Created this in the Obstacle Factory to establish a base code for lasers.
* `spawnLaser()`: Spawns laser onto the game map from the attacking entities which is implemented in ForestGame Area.
* `ProjectileBoundsComponent`: Implemented this java class in the components section to dispose off lasers once they are out of range from the game window.
* `damageMappingSystem`: Created this java class to track damage incurred by entity upon contact with the projectiles.


# Implementation
* #### createLaser()
Responsible for defining initial properties of a laser(speed, size,collider scale) which is then used for the subsequent tasks.
* #### spawnLaser()
The spawnLaser function takes an entity as a parameter and is supposed to be called under the spawning function of the said entity.
* #### ProjectileBoundsComponent
Ensures disposing off projectiles(lasers) once they leave the game window preventing unnecessary memory usage. 
* #### damageMappingSystem
`damageMappingSystem` is handling interactions between entities that yield damage. Whenever the entity collides the collision start event gets triggered and after applying damage the destroy event is triggered on the projectile.


# Test

Testing done by running the tests using `./gradlew test` and test files made for damageMappingSystem and ProjectileBoundComponent. 


# UML Diagrams

* ### createLaser()
<img width="1012" height="610" alt="image" src="https://github.com/user-attachments/assets/4bb335bc-4c70-4e1c-83af-53fcceaa3b3f" />

* ## spawnLaser() and bit-rate(autofire)
<img width="834" height="1008" alt="image" src="https://github.com/user-attachments/assets/c8569db8-3e98-409f-8f30-0e7c2d16efeb" />

* ## ProjectileBoundsComponent
<img width="618" height="924" alt="image" src="https://github.com/user-attachments/assets/c7a3bea4-ddf9-421f-8a34-4e2d705ea0f9" />

* ### DamageMapping
<img width="1012" height="448" alt="image" src="https://github.com/user-attachments/assets/2f6968e7-d783-452a-ba50-18fed7d483c7" />


***
