# Introduction

# Key Features


# Usage

<div style="text-align:center;">
  <img src="https://github.com/user-attachments/assets/2ffd1b0d-7328-4969-98a4-5578fa95c27a" width="600" />
  <br><br>
  <img src="https://github.com/user-attachments/assets/e8369f2c-451c-46dc-bdf1-71e821bbe843" width="600" />
  <br><br>
  <img src="https://github.com/user-attachments/assets/6e78b03c-a9c0-4de9-b94b-74705222e28b" width="300" />
</div>




## Fonts Reference
- **Jersey 10** – designed by Sarah Cadigan-Fried. Source: [Google Fonts](https://fonts.google.com/specimen/Jersey+10)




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


# Sequence Diagram
# UML Diagram

