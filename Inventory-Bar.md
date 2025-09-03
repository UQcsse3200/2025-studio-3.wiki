# Introduction
This will include improving map artwork, incorporating a visual element around the player plant inventory and other improvements/additions to the game area.
(https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/Screen.html) interface. Screen are responsible for initiating important game services, loading screen resources, drawing the background and UI, rendering the entities, handling input, etc. 





<p align="center">
<img src="https://github.com/UQcsse3200/2025-studio-3/blob/feat/main_menu/assets/wiki/Main_Screen.png" width="1000">
<img src="https://github.com/UQcsse3200/2025-studio-3/blob/feat/main_menu/assets/wiki/Settings_Screen.png" width="1000">
</p>

Screens can also be split into different Game Areas which can be used to create different levels and areas. Read more [here](./Game-Areas)!
<img src="https://github.com/user-attachments/assets/88996ba6-bfd8-4442-bcce-8376baa16477")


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