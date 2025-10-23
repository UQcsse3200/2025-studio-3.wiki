##  About
At the back of the level, there is a wall that gets constructed at the start of every level. Technically it counts as one of your defences. The wall has `100` health and deals `1000` damage upon being broken. This 'death damage' is applied to enemies whose hitboxes are on the same tile as the wall. In the next two tiles over, any enemies on those tiles get knocked back. That is, suppose the wall exists on tile `(0, 3)`, so on the third lane. Then robots on `(0, 3)` die instantly when it breaks. Robots on `(1, 3)` get pushed back to `(4, 3)` and robots on `(2, 3)` get pushed back to `(5, 3)`. This was done in an attempt to balance the early game, and also to make the wall a unique type of last resort in the case that you are losing - You can try to group up a bunch of robots with a shield unit, then let them hit the wall. Strategy at its finest!

<img width="1344" height="543" alt="wall-example" src="https://github.com/user-attachments/assets/be179fd3-53fd-4bb1-8ebc-db4ae2e5371c" />


## Creation
In `DefenceFactory.java`, a base defence entity is made using `createBaseDefender()`, then given stats and an animation component, but no AI tasks
``` java
  public static Entity createWall() {
    BaseDefenderConfig config = getConfigService().getDefenderConfig(WALL);
    // start with a base defender (physics + collider)
    Entity wall = createBaseDefender();

    // animation component
    AnimationRenderComponent animator = getAnimationComponent(config);
    // stats component
    DefenderStatsComponent stats = getUnitStats(config);
    // attach components to the entity
    wall.addComponent(stats).addComponent(animator).addComponent(new DefenceAnimationController());

    // Scale to tilesize
    animator.addAnimation("hit", 0.15f, Animation.PlayMode.NORMAL);
    animator.scaleEntity();
    return wall;
  }
```

Next, in `LevelGameArea.java`, when the wall receives its death trigger, we call
``` java
damageRobotsAtPosition(
  damageTile,
  tileSize,
  wall.getComponent(DefenderStatsComponent.class).getBaseAttack());
```
and
``` java
knockbackRobotsAtPosition(knockbackTile, 3);
knockbackRobotsAtPosition(knockbackTile2, 3);
```

## Special Interactions
### Jumping robot
The jumping robot is not allowed to jump over the wall, so there is some special logic for distinguishing the wall from other entities. Since there is no other entity that deals `1000` in a single hit, we can use this as a unique identifier, and set the priority of the jumper robot's `JumpTask` to `-1`, which means `inactive`
``` java
if (target.getComponent(DefenderStatsComponent.class) != null
    && target.getComponent(DefenderStatsComponent.class).getBaseAttack() == 1000) {
  return -1; // the entity is the wall, don't allow jump
}
```

### Hit animations
Normally, a defence that has been hit 'blinks' to indicate damage taken. This, however, looks very awkward on the wall, so again, we use the damage stat of the wall as a unique identifier this time in `HitMarkerComponent.java`. Now, when `update()` gets called, we check if the wall is the entity being hit, and instead trigger an animation made specifically for the wall called `hit`
``` java
DefenderStatsComponent stats = getEntity().getComponent(DefenderStatsComponent.class);
  if (stats != null && stats.getBaseAttack() == 1000) { // it's the wall!
  entity.getEvents().trigger("hit");
}
```
This event is listened for in `DefenceAnimationController.java`, a component that gets added to every defence entity during creation. Now, instead of blinking, it does this:

![2025-10-23 14-09-17](https://github.com/user-attachments/assets/1fa6c1b0-11ac-43c0-b01f-ecfe8e3efbb0)
