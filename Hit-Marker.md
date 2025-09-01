# Overview
Hit marker is a feature that provides sensory feedback to the player when a successful attack takes place. It acts as a damage indicator which flashes the entity in opacity.

# Usage
Add the component to the entity you want the hit markers on.
`.addComponent(new HitMarkerComponent())`

```java
Entity player =
        new Entity()
            .addComponent(new TextureRenderComponent("images/box_boy_leaf.png"))
            .addComponent(new PhysicsComponent())
            .addComponent(new ColliderComponent())
            .addComponent(new HitboxComponent().setLayer(PhysicsLayer.PLAYER))
            .addComponent(new PlayerStatsDisplay())
                .addComponent(new HitMarkerComponent());
```

The hitmarker trigger is triggered in the `TouchAttackComponent` Class

```java
// Try to attack target.
Entity target = ((BodyUserData) other.getBody().getUserData()).entity;
    CombatStatsComponent targetStats = target.getComponent(CombatStatsComponent.class);
    if (targetStats != null) {
      targetStats.hit(combatStats);
      target.getEvents().trigger("hitMarker", target);
    }
```

But it can be triggered elsewhere using: `target.getEvents().trigger("hitMarker", target);`
 


