# Introduction

There are expected to be several UI displays in the game, e.g. main menu, player stats, level text, pop-up menus, etc.
The game engine makes use of libgdx's Scene2D class to render UI elements such as images and text to the screen.


## Key Components
* **Renderer** - Creates the stage, a canvas for UI elements (actors): `Renderer`.
* **Render Service** - Provides global access to the stage: `RenderService`.
* **UI Components** - Components containing actors to render onto the stage: extend `UIComponent`.

# Usage

Create a UI entity and add UI Components to it (entities can have multiple UI components as long as there's only one of each type):
``` Java
Entity UI = new Entity();
UI.addComponent(new GameAreaDisplay("Box Forest"));
```

The UI component should extend `UIComponent`:
``` Java
public class UIDisplay extends UIComponent {
  private Label label;

  @Override
  public void create() {
    super.create();
    addActors();
  }
```

Create actors and add them to the stage in `create()`. Anything that isn't automatically rendered by the stage should be added to `draw()`. 

- Example without using libgdx [`Table`](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/scenes/scene2d/ui/Table.html):
``` Java
  private void addActors() {
    label = new Label("Hello World", skin);
    label.setFontScale(2f);
    stage.addActor(title);
  }

  @Override
  public void draw(SpriteBatch batch)  {
    // change position in case of window resize
    int screenHeight = Gdx.graphics.getHeight();
    float offsetX = 10f;
    float offsetY = 30f;
    label.setPosition(offsetX, screenHeight - offsetY);
  }
```

- Example with libgdx [`Table`](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/scenes/scene2d/ui/Table.html):
``` Java
private void addActors() {
    // Create table
    table = new Table();
    table.top().left();
    table.setFillParent(true);
    table.padTop(30f).padLeft(10f);
    
    // Add an image
    label = new Label("Hello World", skin);
    label.setFontScale(2f);

    table.add(label).pad(5);
    stage.addActor(table);
  }

  @Override
  public void draw(SpriteBatch batch)  {
    // changing position on window resizing is handled by the stage
  }
```

Remove actors from the stage in `dispose()`: 
``` Java
  @Override
  public void dispose() {
    super.dispose();
    title.remove();
  }
}
```

# UI Factory

## Buttons
UIFactory also allows for the creation of a standardised back or exit button to be displayed in the top left corner of the screen. The button has consistent styling and UI scaling support. The button is automatically created with a trigger to call the relevant "back" or "exit" event on clicked.

To use this button, in the relevant class, create the listener to handle the "back" or "exit" event, then call either `createBackButton()` or `createExitButton` as required, and pass in the eventHandler and stageHeight. Then ensure to add the button to the stage. For example:

```
entity
    .getEvents()
    .addListener(
        "back",
        () -> {
          logger.debug("Back button clicked");
          game.setScreen(GdxGame.ScreenType.WORLD_MAP);
        });

TextButton closeButton = ui.createBackButton(entity.getEvents(), stage.getHeight());
stage.addActor(closeButton);
```

Similarly, ImageButtons can be created via the UIFactory based on variable height and width and a given texture, in order to utilise UIFactory scaling support.

All buttons in UIFactory create the button with the button clicked sound already implemented.

# Testing plans

## Unit testing
* UIComponent: Verify that create(), draw(), and dispose() behave as expected (actors added and removed properly).
* Event triggering: Check that buttons created via UIFactory.createBackButton() and createExitButton() correctly trigger their associated "back" and "exit_game" events.
* Dynamic updates: For UI components showing dynamic content, confirm that labels/text update correctly when underlying game data changes.

## Integration testing
* Stage management: Ensure all UI entities are properly added to and removed from the Stage managed by RenderService.
* UIFactory scaling: Test that button and label scaling remains consistent across different screen resolutions and aspect ratios.