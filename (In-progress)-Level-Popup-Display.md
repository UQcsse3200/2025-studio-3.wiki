# Level Popup Display
To help incorporate the Cuphead Menu style into the game, a popup window has been created and activates when the player moves to (collides with) a specific entity. 

## Adding popup windows to an entity
Applying this popup display is done by adding a component to the entity for accessing a level. 

```Java
public static Entity createEntity() {
  Entity entity =
      new Entity()
           .addComponent(new levelPopupDisplay(menuSpriteData));
}
```

Levels will have to be registered using [Menu Map Sprite](https://github.com/UQcsse3200/2025-studio-3/wiki/Menu-Map-Sprites).

## LevelPopupDisplay

The `LevelPopupDisplay` class has been implemented to manage level information and actions. `LevelPopupDisplay` extends `UIComponent`. This class follows the ECS philosophy and is added to an entity using a component.

Pressing 'E' enters the level and pressing 'Q' closes the Popup Window.


