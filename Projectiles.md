![alt](url)# Introduction
The `ProjectileFactory` class creates projectiles for each defense entity. Once a projectile collides with an enemy entity, it applies damage and despawns. 

A projectile specific to a defense entity is spawned in `LevelGameArea`, at the same position as that defense entity. It then moves right, towards the enemy entities and dies upon collision. 

# Key Features
- `ProjectileFactory`: Handles creation of projectile entities. Each projectile has a `speed` (not yet implemented) and `damage`. Each projectile's damage is applied to enemies through the `TouchAttackComponent`. The projectile has a health of `1` added via `CombatStatsComponent` to ensure that the projectile can die after one collision.
- `AttackTask`: Triggers a fire event, which spawns a projectile in `LevelGameArea`. A projectile is fired every `fireCooldown` seconds.
- `LevelGameArea`: Spawns and de-spawns projectiles based on events. 

# Projectile Designs

[![alt](url)](https://www.google.com/url?sa=i&url=https%3A%2F%2Fpixabay.com%2Fillustrations%2Frock-stone-pixel-art-nature-hard-7562944%2F&psig=AOvVaw2dZSXIOIKKfb_VgXrcpWOz&ust=1758106817890000&source=images&cd=vfe&opi=89978449&ved=0CBMQjRxqFwoTCLibzbSQ3Y8DFQAAAAAdAAAAABAE)

# Projectile Creation and Usage
## Creation
`ProjectileFactory` has a method to create a projectile type for each defense type. Currently, only a sling shot, `createSlingShot()` has been implemented for the Sling Shooter defense entity.  
Projectiles are spawned in `LevelGameArea` at the position of the defense entity. They are de-spawned when a collision occurs, triggered by an event listener. Velocity has not yet been implemented.
```java
  public Entity spawnProjectile(Vector2 spawnPos, float velocityX, float velocityY) {
    Entity projectile = ProjectileFactory.createSlingShot(5, 3f); // damage value is set here
    projectile.setPosition(spawnPos.x, spawnPos.y + tileSize/2f);

    // Scale the projectile so it’s more visible
    projectile.scaleHeight(30f); // set the height in world units
    projectile.scaleWidth(30f); // set the width in world units

    projectile.addComponent(new MoveRightComponent()); // pass velocity
    projectile.getEvents().addListener("despawnSlingshot", (Entity e) -> {
      requestDespawn(e);
    });
    spawnEntity(projectile); // adds to area and entity service
    return projectile;
  }
```
## Usage
A projectile entity is only spawned when the defense entity is in attack mode and a `fire` event is triggered. The projectile then moves right. Upon collision with a robot `TouchAttackComponent` is used to detect the collision, apply damage to the enemy and trigger an event to de-spawn the projectile.

# UML Diagram
<img width="843" height="910" alt="image" src="https://github.com/user-attachments/assets/625aa805-6296-4ef4-9d2d-c62ddb3b950b" />
