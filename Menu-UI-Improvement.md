# Introduction

We improved the main menu and settings screens for better visual consistency and usability. Changes include:

- Added **BaseScreen.java** to handle shared screen functionality (loading/unloading assets, switching screens).  
- usage Pixel art buttons PNG file
- Centred title and updated game logo.  
- import fonts for menu labels.  

![Main Menu](https://github.com/user-attachments/assets/2ffd1b0d-7328-4969-98a4-5578fa95c27a)
![Settings](https://github.com/user-attachments/assets/e8369f2c-451c-46dc-bdf1-71e821bbe843)
![Logo](https://github.com/user-attachments/assets/6e78b03c-a9c0-4de9-b94b-74705222e28b)


# Key Features

- Added **BaseScreen.java** for better functionality and less code duplication.  
- Created a Python script (`png_to_atlas_json.py`) to convert PNG buttons to a LibGDX atlas.  
- Applied a pixel font to menu labels to improve readability.  

# Usage


1. Load assets 


```
ResourceService resourceService = ServiceLocator.getResourceService();
resourceService.loadTextures(mainMenuTextures);
ServiceLocator.getResourceService().loadAll();

```

2. Create Buttons Using Atlas


```
TextureAtlas buttonAtlas = ServiceLocator.getResourceService()
        .getAsset("images/btn-blue.atlas", TextureAtlas.class);

TextButton startBtn = makeTexturedButton("Start", buttonAtlas, "default");
TextButton loadBtn = makeTexturedButton("Load", buttonAtlas, "default");
TextButton settingsBtn = makeTexturedButton("Settings", buttonAtlas, "default");

```



3. Generate the Button Atlas Using Python

Use the Python script to convert PNG buttons into a LibGDX atlas:

```
python scripts/png_to_atlas_json.py assets/images/btn-blue.png --grid 1536 1024 --names default
```

--grid = width and height of each button
--names = name for each button region in the atlas



4. Apply a Custom Font

```
import com.badlogic.gdx.graphics.g2d.BitmapFont;

Label.LabelStyle style = new Label.LabelStyle(new BitmapFont(), Color.BLACK);
amountLabel = new Label(String.valueOf(currencyService.get()), style);
amountLabel.setFontScale(3f); // makes font bigger
```


5. Base Screen Usage
// MainMenuScreen.java


```
public class MainMenuScreen extends BaseScreen {
    private final GdxGame game;

    public MainMenuScreen(GdxGame game) {
        super(); // BaseScreen handles services & renderer
        this.game = game;

        loadAssets(mainMenuTextures); // BaseScreen helper
        createUI(); // override to setup UI
    }

    @Override
    protected void createUI() {
        // Use BaseScreen's stage
        var stage = getStage();

        // Add background and UI elements here...
    }
}
```



## Fonts Reference
- **Jersey 10** – designed by Sarah Cadigan-Fried. Source: [Google Fonts](https://fonts.google.com/specimen/Jersey+10)







## Utility: 

1. Make Labels White
```
private static void whiten(Label label) {
    Label.LabelStyle st = new Label.LabelStyle(label.getStyle());
    st.fontColor = Color.WHITE;
    label.setStyle(st);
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
<img width="943" height="506" alt="Screenshot 2025-09-19 134757" src="https://github.com/user-attachments/assets/cfcd0bba-88e3-4a0f-a340-c605d9d3e957" />



# UML Diagram

<img width="949" height="514" alt="Screenshot 2025-09-19 135623" src="https://github.com/user-attachments/assets/c5995cd9-22f4-41e1-be39-aa21b61fe1fd" />
