# Level Popup Display
To help incorporate the Cuphead Menu style into the game, a popup window has been created and activates when the player moves to (collides with) a specific entity.

## Adding popup windows to an entity
Applying this popup display is just adding a component to the entity chosen to be used for accessing a level.

```Java
public static Entity createEntity() {
  Entity entity =
      new Entity()
           .addComponent(new levelPopupDisplay(menuSpriteData));
}
```

## LevelPopupDisplay
The `LevelPopupDisplay` class has been implemented to manage level information and actions. `LevelPopupDisplay` extends This class follows the ECS philosophy and is added to an entity using a component.

##  