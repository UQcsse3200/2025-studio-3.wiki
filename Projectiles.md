# Introduction
The `ProjectileFactory` class creates projectiles for each defense entity. The damage a particular projectile does is added to the projectile entity via `ProjectileComponent`. Once a projectile collides with an enemy entity, it applies damage and despawns. 

A projectile specific to a defense entity is spawned in `LevelGameArea`, at the same position as that defense entity. It then moves right, towards the enemy entities and dies upon collision. 

# UML
<img width="843" height="910" alt="image" src="https://github.com/user-attachments/assets/625aa805-6296-4ef4-9d2d-c62ddb3b950b" />
