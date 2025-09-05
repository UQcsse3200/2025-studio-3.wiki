# Introduction
The game contains several screen which which each implement libgdx's [ScreenAdapter](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/Screen.html) interface. Screen are responsible for initiating important game services, loading screen resources, drawing the background and UI, rendering the entities, handling input, etc. 

Only one screen is shown at a time and `GDXGame.java` contains functionality for transitioning between screens. Screen transitions are triggered by the current screen. 

Within the base game, there are 3 screens: Main Menu Screen, Main Game Screen, and Settings Screen. The Main Menu Screen is the starting screen.
Screens can also be split into different Game Areas which can be used to create different levels and areas. Read more [here](./Game-Areas)!


Generate an AI-designed image that can be reused for both the main screen and the settings page.
<p align="center">
<img src="https://github.com/UQcsse3200/2025-studio-3/blob/feat/main_menu/assets/wiki/Main_Screen.png" width="1000">
<img src="https://github.com/UQcsse3200/2025-studio-3/blob/feat/main_menu/assets/wiki/Settings_Screen.png" width="1000">
</p>


# Usage

1. We added a utility method to make labels white:

```
private static void whiten(Label label) {
    Label.LabelStyle st = new Label.LabelStyle(label.getStyle());
    st.fontColor = Color.WHITE;
    label.setStyle(st);
}
```

2. We load the main menu background (images/bg.png) into the settings screen:

```
Texture bgTex = ServiceLocator.getResourceService()
        .getAsset("images/bg.png", Texture.class);
Image bg = new Image(new TextureRegionDrawable(new TextureRegion(bgTex)));
bg.setFillParent(true);
bg.setScaling(Scaling.fill);
stage.addActor(bg);
```

3. Added helper methods to load/unload textures:

```
private void loadAssets() {
    ResourceService resourceService = ServiceLocator.getResourceService();
    resourceService.loadTextures(mainMenuTextures);
    ServiceLocator.getResourceService().loadAll();
}

private void unloadAssets() {
    ResourceService resourceService = ServiceLocator.getResourceService();
    resourceService.unloadAssets(mainMenuTextures);
}
```









## Add a new screen 
Create a new screen class, e.g. NewScreen.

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