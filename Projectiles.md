# Introduction
The `ProjectileFactory` class creates projectiles for each defense entity. Once a projectile collides with an enemy entity, it applies damage and despawns. 

A projectile specific to a defense entity is spawned in `LevelGameArea`, at the same position as that defense entity. It then moves right, towards the enemy entities and dies upon collision. 

# Key Features
- `ProjectileFactory`: Handles creation of projectile entities. Each projectile has a `speed` (not yet implemented) and `damage`. Each projectile's damage is applied to enemies through the `TouchAttackComponent`. The projectile has a health of `1` added via `CombatStatsComponent` to ensure that the projectile can die after one collision.
- `AttackTask`: Triggers a fire event, which spawns a projectile in `LevelGameArea`. A projectile is fired every `fireCooldown` seconds.
- `LevelGameArea`: Spawns and de-spawns projectiles based on events. 

# Projectile Designs
## Sling Shot
The Sling Shot Projectile is used by the Slingshooter defense entity. Each Sling Shot deals a damage of 1 to enemies.
<img width="128" height="128" alt="sling_projectile" src="https://github.com/user-attachments/assets/ef2b5461-9ae1-43df-876b-2962bc26ae2b" />

## Bullet
The Bullet Projectile is used by the Army Guy defense entity. Each bullet deals a damage of 1.
<img width="1024" height="1024" alt="Gemini_Generated_Image_79refb79refb79re" src="https://github.com/user-attachments/assets/f31cb01a-1e4c-43a8-b7bd-a934d501735f" />

## Shock
The Shock Projectile is used by the Shadow defense entity, and each shock deals a damage of 2.
<img width="500" height="500" alt="shock - Copy" src="https://github.com/user-attachments/assets/e785b047-dda2-4cf7-8202-52a844cbc65b" />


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
<img width="813" height="875" alt="image" src="https://github.com/user-attachments/assets/e05135df-6c76-4c39-b4b0-6b1bbb0a9b47" />
