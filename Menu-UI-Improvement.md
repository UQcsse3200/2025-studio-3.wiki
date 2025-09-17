# Introduction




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