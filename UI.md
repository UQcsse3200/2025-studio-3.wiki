# UI System

## Introduction

The UI system provides comprehensive user interface management for the game, handling all visual elements including menus, HUD displays, pop-ups, and interactive components. The system leverages LibGDX's Scene2D framework to create a scalable, responsive UI that automatically adapts to different screen sizes and UI scale settings. It features a component-based architecture that allows for modular UI development with consistent styling and behavior across all game screens.

## Background

The UI system is built on top of LibGDX's Scene2D framework and follows a layered architecture. The underlying system consists of:

- **Renderer**: Core rendering system that manages the game camera, viewport, and coordinates rendering of all visual elements
- **RenderService**: Service layer providing global access to the rendering system, managing renderable components and their layering  
- **UIComponent**: Abstract base class for all UI elements, handling stage integration, event management, and UI scaling
- **Stage**: LibGDX Scene2D stage that serves as the canvas for all UI actors and handles input processing

To simplify UI development and ensure consistent styling, we've extended this foundation with the **UIFactory** class, which provides a high-level API for creating styled UI elements with automatic scaling and theme support.

```mermaid
classDiagram
    class UIFactory {
        -Skin skin
        -float uiScale
        -Map~String,BitmapFont~ fontCache
        -Sound buttonSound
        +setUIScale(UIScale) void
        +getUIScale() float
        +createFont(int) BitmapFont
        +title(String) Label
        +heading(String) Label
        +subheading(String) Label
        +text(String) Label
        +subtext(String) Label
        +primaryButton(String) TextButton
        +secondaryButton(String) TextButton
        +createSlider(float,float,float,boolean) Slider
        +createSelectBox(T[]) SelectBox
        +getScaledDimensions(float) Pair
        +getScaledWidth(float) float
        +getScaledHeight(float) float
    }
    
    class UIComponent {
        -Stage stage
        +create() void
        +getLayer() int
        +getZIndex() float
        +draw(SpriteBatch) void
        +resize() void
        +dispose() void
    }
    
    class RenderService {
        -Stage stage
        -DebugRenderer debugRenderer
        -SortedIntMap~Array~Renderable~~ renderables
        +register(Renderable) void
        +unregister(Renderable) void
        +render(SpriteBatch) void
        +setStage(Stage) void
        +getStage() Stage
        +setDebug(DebugRenderer) void
        +dispose() void
    }
    
    class Renderer {
        -CameraComponent camera
        -float gameWidth
        -SpriteBatch batch
        -Stage stage
        -RenderService renderService
        -DebugRenderer debugRenderer
        +getCamera() CameraComponent
        +render() void
        +resize(int, int) void
        +dispose() void
    }
    
    UIFactory --> UIComponent : creates styled elements for
    UIComponent --> RenderService : registers with
    RenderService --> Renderer : managed by
```

### Basic UI Component Creation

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

## UIFactory

The UIFactory is now the primary interface for creating UI elements in the game. It provides a high-level API that abstracts away the complexity of LibGDX's Scene2D framework and ensures consistent styling across all UI components. The factory handles automatic scaling based on user preferences, font caching for performance, and provides pre-styled components that follow the game's design system.

### Purpose

The UIFactory serves several key purposes:

- **Consistency**: Ensures all UI elements follow the same visual design language with consistent fonts, colors, and spacing
- **Scalability**: Automatically handles UI scaling based on user settings (SMALL, MEDIUM, LARGE) without requiring manual calculations
- **Performance**: Implements font caching to avoid recreating the same fonts multiple times, improving rendering performance
- **Simplicity**: Provides simple, intuitive methods for creating common UI elements like buttons, labels, and sliders
- **Maintainability**: Centralizes UI styling logic, making it easy to update the visual design across the entire game

The factory is designed to be the primary way developers interact with the UI system, hiding the underlying complexity of LibGDX Scene2D while providing powerful customization options when needed.

### Buttons
Other than general buttons, UIFactory also allows for the creation of a standardised back or exit button to be displayed in the top left corner of the screen. The button has consistent styling and UI scaling support. The button is automatically created with a trigger to call the relevant "back" or "exit" event on clicked. (See Usage below)

Similarly, ImageButtons can be created via the UIFactory based on variable height and width and a given texture, in order to utilise UIFactory scaling support.

All buttons in UIFactory create the button with the button clicked sound already implemented.

## Usage


**UIFactory.setUIScale(UIScale scale)**
- Sets the UI scale for all factory-created elements
- Automatically scales fonts, buttons, and other UI elements
- Example: `uiFactory.setUIScale(Settings.UIScale.LARGE)`

**UIFactory.getUIScale()**
- Returns the current UI scale multiplier
- Use for manual scaling calculations
- Example: `float scale = uiFactory.getUIScale()`

**UIFactory.title(String text)**
- Creates a title label with large text and white color
- Automatically scaled based on current UI scale
- Example: `Label title = uiFactory.title("Game Title")`

**UIFactory.heading(String text)**
- Creates a heading label with medium text and white color
- Use for section headers and important text
- Example: `Label heading = uiFactory.heading("Settings")`

**UIFactory.subheading(String text)**
- Creates a subheading label with smaller text and white color
- Use for subsection headers
- Example: `Label subheading = uiFactory.subheading("Audio Settings")`

**UIFactory.text(String text)**
- Creates a regular text label with small text and white color
- Use for body text and descriptions
- Example: `Label text = uiFactory.text("This is regular text")`

**UIFactory.subtext(String text)**
- Creates a subtext label with small text and gray color
- Use for secondary information and hints
- Example: `Label subtext = uiFactory.subtext("Press ESC to pause")`

**UIFactory.primaryButton(String text)**
- Creates a primary button with consistent styling and hover effects
- Includes button click sound effects
- Example: `TextButton button = uiFactory.primaryButton("Start Game")`

**UIFactory.secondaryButton(String text)**
- Creates a secondary button with alternative styling
- Use for less prominent actions
- Example: `TextButton button = uiFactory.secondaryButton("Cancel")`

**UIFactory.createSlider(float min, float max, float step, boolean vertical)**
- Creates a slider with consistent styling and UI scale support
- Use for volume controls and numeric input
- Example: `Slider slider = uiFactory.createSlider(0f, 100f, 1f, false)`

**UIFactory.createSelectBox(T[] items)**
- Creates a select box with consistent styling
- Use for dropdown menus and option selection
- Example: `SelectBox<String> selectBox = uiFactory.createSelectBox(new String[]{"Option 1", "Option 2"})`

**UIFactory.getScaledDimensions(float width)**
- Returns scaled dimensions for UI elements
- Use when setting table cell sizes
- Example: `Pair<Float, Float> dimensions = uiFactory.getScaledDimensions(300f)`

**UIFactory.getScaledWidth(float baseWidth)**
- Returns the scaled width for a given base width
- Use for manual width calculations
- Example: `float scaledWidth = uiFactory.getScaledWidth(200f)`

**UIFactory.getScaledHeight(float baseHeight)**
- Returns the scaled height for a given base height
- Use for manual height calculations
- Example: `float scaledHeight = uiFactory.getScaledHeight(50f)`

**UIFactory.createImageButton(String imagePath, float baseWidth, float baseHeight)**
- Creates an image button with variable image and size
- Use for picture buttons that should scale with the UI and have a button click sound
- Example: `ImageButton button = uiFactory.createImageButton("images/robot.png", 20f, 30f)`

**Back/Exit Button**
- To use this button, in the relevant class, create the listener to handle the "back" or "exit" event, then call either `createBackButton()` or `createExitButton` as required, and pass in the eventHandler and stageHeight. Then ensure to add the button to the stage. For example:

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

## Testing

### Unit testing
* UIComponent: Verify that create(), draw(), and dispose() behave as expected (actors added and removed properly).
* Event triggering: Check that buttons created via UIFactory.createBackButton() and createExitButton() correctly trigger their associated "back" and "exit_game" events.
* Dynamic updates: For UI components showing dynamic content, confirm that labels/text update correctly when underlying game data changes.

### Integration testing
* Stage management: Ensure all UI entities are properly added to and removed from the Stage managed by RenderService.
* UIFactory scaling: Test that button and label scaling remains consistent across different screen resolutions and aspect ratios.