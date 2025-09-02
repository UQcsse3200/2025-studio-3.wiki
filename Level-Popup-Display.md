# Level Popup Display
To help incorporate the Cuphead Menu style into the game, a popup window has been created and activates when the player moves to (collides with) a specific entity. The popup display has the level's title and description for the player.

## LevelPopupDisplay

The `LevelPopupDisplay` class has been implemented to manage level information and actions. `LevelPopupDisplay` extends `UIComponent`. This class follows the ECS philosophy and is added to an entity using a component.

## Adding popup windows to an entity
Applying this popup display is done by adding a component to the entity for accessing a level. 

```Java
public static Entity createEntity() {
  Entity entity =
      new Entity()
           .addComponent(new LevelPopupDisplay(menuSpriteData));
}
```

Levels/screens will need to be registered using [Menu Map Sprite](https://github.com/UQcsse3200/2025-studio-3/wiki/Menu-Map-Sprites).

However if no arguments are passed:
```Java
 .addComponent(new LevelPopupDisplay());
```
A default message will display when the player collides with the entity.

## Usages
The player runs into the entity which activates the event in the create() method and calls the onCollisionStart() method to activate the popup window. The visibility is tracked using the private variable isDisplayed.

Pressing 'E' enters the level (and closes the popup window if no arguments have been passed) and pressing 'Q' closes the popup window.

## Title and description
The title and description come from the MenuSpriteData argument passed to the class. Methods setLevelTitle and setLevelDescription will call getName() and getDescription() respectively from the MenuSpriteData argument. The name and description will need to be filled out when the level/screen is registered.

## Further reading

Class Window for creating the popup: [Class Window](https://javadoc.io/doc/com.badlogicgames.gdx/gdx/1.9.1/com/badlogic/gdx/scenes/scene2d/ui/Window.html).

Creating UI: [UI](https://github.com/UQcsse3200/2025-studio-3/wiki/UI).

## UML Diagram...

<img width="880" height="758" alt="Class Diagram0" src="https://github.com/user-attachments/assets/e22d76e3-6ab8-4f50-91b6-2643d7c208f8" />
