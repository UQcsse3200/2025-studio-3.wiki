# Description
The Bomber Robot is a special enemy type that behaves like a regular ground robot but explodes on death, dealing area-of-effect (AOE) damage to nearby defences.
It is designed to break tightly packed formations and punish static defences by delivering a devastating final attack.

# Configuration
```
"bomberRobot": {
  "name": "Bomber Robot",
  "atlasPath": "images/entities/enemies/bomber_robot.atlas",
  "assetPath": "images/entities/enemies/bomber_robot_default_sprite.png",
  "health": 20,
  "attack": 0,
  "movementSpeed": 30,
  "attackType": "melee",
  "scale": 1,
  "description": "A suicidal robot that detonates upon destruction.",
  "explosionDamage": 50,
  "explosionRadius": 1.5
}
```

# Animation integration
```
entity.getEvents().addListener("bomberPreExplode", this::animatePreExplosion);
```

# Factory integration
```
entity.addComponent(new BomberDeathExplodeComponent(config.getExplosionDamage(), config.getExplosionRadius()));
```

# Behaviour:
Bomber Robots are spawned through standard enemy waves or scripted level events, like other robots.
They continuously move leftwards towards the player’s defences, using the standard MoveLeftTask.
If they collide with a defence, they deal high melee damage.
Upon reaching 30% health, the bomber enters a pre-explosion state, triggering an animation event before detonating.

## Explosion
Once under 30% health, it triggers a "bomberPreExplode" event for animation.
Upon reaching 0% health and animation is finished, it calls explode(), which check all nearby entities within the explosion radius and deal explosionDamage.

## Implementations details:

### BomberDeathExplodeComponent

This component is attached to the bomber entity when created in RobotFactory.
It listens for the "entityDeath" event and then executes the AOE damage logic.

### Key responsibility:

Listen to death event, trigger bomberPreExplode for visual effects
Delay brieflt before exploding
apply damage to nearby entities

```
entity.getEvents().addListener("updateHealth", this::onHealthUpdate);
    entity.getEvents().addListener("entityDeath", this::onDeath);
    entity.getEvents().addListener("bomberExplodeAnimComplete", this::explodeAndDispose);
```

## Spawning in game

`spawnRobot(7, 3, RobotType.BOMBER);`

## Testing:
Unit tests are located in
`core/src/test/com/csse3200/game/components/BomberDeathExplodeComponentTest.java`

More on [Bomber Testing](Bomber-tests)