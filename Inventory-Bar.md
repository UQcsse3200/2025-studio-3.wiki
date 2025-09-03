# Introduction
This will include improving map artwork, incorporating a visual element around the player plant inventory and other improvements/additions to the game area.
<img width="498" height="334" alt="Inventory_Bar" src="https://github.com/user-attachments/assets/1fe1fa7b-3c02-49eb-b7c9-fe21949ab337" />


<p align="center">
<img width="498" height="334" alt="Inventory_Bar" src="https://github.com/user-attachments/assets/1fe1fa7b-3c02-49eb-b7c9-fe21949ab337" />
</p>

Screens can also be split into different Game Areas which can be used to create different levels and areas. Read more [here](./Game-Areas)!




# Usage

## Add a new screen 
Create a new screen class, e.g. NewScreen.
!
``` Java
  public class NewScreen extends ScreenAdapter {
    ...
  }
```

Then, register the new screen in `GDXGame.java` by adding `NEW_SCREEN` to `ScreenType` and modifying `newScreen`:
``` Java
  private Screen newScreen(ScreenType screenType) {
    switch (screenType) {
      ...
      case NEW_SCREEN:
        return new NewScreen(this);
      ...
    }
  }

  public enum ScreenType {
    MAIN_MENU, MAIN_GAME, SETTINGS, NEW_SCREEN
  }
```

## Switch screen
``` Java
  private void switchScreen(GdxGame game, ScreenType screenType) {
    game.setScreen(screenType);
  }
```