# Test Objectives
- Ensure projectiles are spawned when entity enters attack mode
- Ensure multiple projectiles are spawned from one defense entity
- Ensure each defense entity shoots projectiles at an enemy in its attack range
- Ensure projectiles are spawned at the defense entity's location
- Ensure projectiles collide with robots
- Ensure projectiles apply damage on collision
- Ensure projectiles de-spawn upon collision  

# Method
JUnit tests were implemented in `AttackTaskTest` class to validate the attack functionality of the projectile.  

# Visual Testing
Projectiles despawn when they collide with a robot. It applies damage to the robot as well (as seen by the robot entity flickering upon collision with a sling shot).
<img width="800" height="525" alt="image" src="https://github.com/user-attachments/assets/3f9b98c6-2df9-406f-b9fd-7824c970a965" />
