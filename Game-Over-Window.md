# Game Over Window
To help incorporate a game over display into the game, a window has been created. This window displays by listening for a trigger when the game over condition is met. The window displays the level's title and lettings he player know they died and can go back to the main menu.

## GameOverWindow
The `GameOverWindow` class has been implemented to creating and displaying the window and to take the player back to the main menu. This class is can be added to an entity as an component. `GameOverWindow` extends `UIComponent`.

## Adding the window
Go to your relevant UI display method and create an entity to attach the component to the entity.

```Java
private void displayUI() {
  //Other ui stuff.
  
  //create a gameOverEntity
  this.gameOverEntity = new Entity();
  gameOverEntity.addComponent(new GameOverWindow());
  spawnEntity(this.gameOverEntity);
  }
```

Place a trigger when the game over condition is met:

```Java
if(gameOver) {
  gameOverEntity.getEvents().trigger("gameOver");
}

  }
```

## Usages
The `GameOverWindow` class listens for a trigger that activates when the game over condition to be true. This will activate the onGameOver() method to display the window. The visibility is tracked using the private variable isDisplayed.

This class is a component and can be attached to an entity.

Pressing 'Q' will bring the player back to the main menu.

## UML diagram

<img width="880" height="758" alt="GameOverWindow Class Diagram" src="https://github.com/user-attachments/assets/a9be0a3d-24bb-4222-b4c6-db566a6cbe30" />

## Further reading:

Window class documentation: [Window](https://javadoc.io/doc/com.badlogicgames.gdx/gdx/1.9.1/com/badlogic/gdx/scenes/scene2d/ui/Window.html).

Creating UI: [UI](https://github.com/UQcsse3200/2025-studio-3/wiki/UI).  

Threading: [Threading](https://libgdx.com/wiki/app/threading).

Application framework: [Application](https://libgdx.com/wiki/app/the-application-framework).

Application interface: [Application interface](https://javadoc.io/static/com.badlogicgames.gdx/gdx/1.12.1/com/badlogic/gdx/Application.html).