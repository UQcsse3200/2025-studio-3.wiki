# Item Effects Service

## Introduction

The Item Effects Service provides a central system for managing the visual effects for Items spawned in-level. It handles the creation of animations (both static and moving to the bottom right corner eg for power-up effects) through texture atlases with sprite sheets. The service currently supports animations for the Items of Buff, Coffee, Emp, Grenade, and Nuke.

## Key Components

* `ItemEffectsService` class: Core service for spawning and managing item effects
* `ItemComponent` class: To allow spawned effect entities to be identified by an Item Component being attached to it (including also the Item name)
* Utilises [`AnimationRenderComponent`](Animations) class: Renders animated effects using the texture atlases

## Implementation

The Item Effects Service utilises a `playEffect` method to handle the relevant effect to be created based on the particular Item used, in which the `spawnEffect` method is called. The `spawnEffect` method then creates the Item effect with the specified parameters. Effects are implemented as Entities with an `AnimationRenderComponent` to render and manage the effect lifecycle.

The Item Effects Service supports both static effects (grenade, emp, nuke) and moving effects (coffee, buff), the latter being items that move to the bottom right corner (`finalPosition`) to display for the length of the power-up. Item Effects are disposed automatically after the `totalEffectTime`. Effects are scaled to the `tileSize` of the `LevelGameArea` and similarly positioned to display across the relevant tiles where placed and move to the bottom right corner of the game screen according to the scaling.

## UML Diagram

```mermaid
classDiagram
    class ItemEffectsService {
        +spawnEffect(atlas, animatorName, position, scale, frameDuration, playMode, movingAnimation, finalPosition, totalEffectTime) void
        +playEffect(itemName, position, tileSize, bottomCorner) void
    }
    
    class AnimationRenderComponent {
        +addAnimation(name, frameDuration, playMode) void
        +startAnimation(name) void
    }
    
    class Entity {
        +setPosition(x, y) void
        +setScale(x, y) void
        +addComponent(component) Entity
        +dispose() void
    }
    
    class EffectComponent {
        -float age
        -boolean arrived
        +update() void
    }
    
    class ResourceService {
        +getAsset(path, type) T
    }
    
    class EntityService {
        +register(entity) void
    }
    
    ItemEffectsService --> AnimationRenderComponent : creates
    ItemEffectsService --> Entity : manages
    ItemEffectsService --> EffectComponent : adds lifecycle
    ItemEffectsService --> ResourceService : loads atlases
    ItemEffectsService --> EntityService : registers effects
    Entity --> AnimationRenderComponent : contains
    Entity --> EffectComponent : contains
```

## Usage

### Key Public Methods

* `spawnEffect(TextureAtlas atlas, String animatorName, Vector2 position, int scale, float frameDuration, Animation.PlayMode playMode, boolean movingAnimation, Vector2 finalPosition, float totalEffectTime)`: Creates the animation effect with the specified parameters.
* `playEffect(String itemName, Vector2 position, int tileSize, Vector2 bottomCorner)`: Handles the relevant Item Effect to be generated and calls the `spawnEffect` based on the specific Item being placed.

### Supported Item Effects

Currently, the supported Item Effects are:
* `"buff"`: 30-second double damage - effect displayed on 3x3 tiles around tile placed on then moves to the bottom right corner for the 30 seconds duration.
* `"coffee"`: 30-second double attack speed - effect displayed on 3x3 tiles around tile placed on then moves to the bottom right corner for the 30 seconds duration.
* `"emp"`: disables enemies in a 3x3 tile radius - instant effect displayed on 3x3 tiles around tile placed on.
* `"grenade"`: kills enemies in a 3x3 tile radius - instant effect displayed on 3x3 tiles around tile placed on.
* `"nuke"`: kills enemies on screen - instant effect displayed on 5x5 tiles around tile placed on.

### Example Usage

```java
// Get ItemEffectsService from ServiceLocator
ItemEffectsService effectsService = ServiceLocator.getItemEffectsService();

// Spawn a buff effect at a specific position (note x, y position values should come from the tile/in-level game area with scaling)
Vector2 spawnPosition = new Vector2(100, 100);
Vector2 bottomCorner = new Vector2(800, 50);
effectsService.playEffect("buff", spawnPosition, 32, bottomCorner);

AND ALSO

// Create custom effect
TextureAtlas customAtlas = ServiceLocator.getResourceService().getAsset("images/custom.atlas", TextureAtlas.class);
ItemEffectsService.spawnEffect(
    customAtlas,
    "customeffect",
    new Vector2(200, 200), // position should be the bottom left value of spawning (so if the effect is to cover 3x3 tiles position will be need to lowered by one tile in both x an y position values)
    tileSize, // scale should typically be in reference to tileSize
    0.1f, // frame duration
    Animation.PlayMode.NORMAL, // currently all animations are supported as a Normal playMode (no Loop)
    true, // if moving animation
    new Vector2(400, 100), // final position (if not moving animation, this variable will not do anything)
    30f // 30 second duration
);

AND

    // Check if a spawned entity from the in-level Deck is an Item
    ItemComponent item = newEntity.getComponent(ItemComponent.class);

```

## Effect Lifecycle

### Moving Effects
1. Spawn Phase (0-1 second): Effect appears at spawn position and starts effect animation.
2. Movement Phase (1-2 seconds): Effect picture (animation has ended) moves linearly to bottom-right corner.
3. Arrived Phase (2-30 seconds): Effect picture remains in corner showing remaining duration.
4. Disposal: Automatically disposed after 30 seconds total.

### Static Effects
1. Spawn Phase: Effect appears at spawn position and plays animation.
3. Disposal: Automatically disposed after effect duration.

## Testing

The ItemEffectsService was tested with visual testing to verify that the effects spawn correctly (scaled, correct Item's effect, animation visually cohesive), move to the right place (if moving animation) and dispose correctly. Prior to the functionality to place Items on the grid being implemented, the Item Effects were tested by temporarily spawning them upon placement of a Human entity. Further, after Item placing was implemented, and subsequently the connection to the player's Inventory established in creating the Deck (from which Defences and Items are selected to be placed), the Item Effects were visually tested upon placing of an Item, both with Items in the Inventory and after none remained. Additional loggers were also used throughout the code during testing to keep track of the various calls and entry into if conditions etc.

A separate test file was also created to test the effects work correctly by mocking the game so the class could be tested without real rendering. For example, a mocked engine was made via ServiceLocator (with mocked ResourceService, EntityService, GameTime and RenderService) and a mock application to intercept disposal calls. Entity registration was intercepted to call entity.create() so the update Component ran during tests. Time was controlled via stubbing GameTime.getDeltaTime() and a step helper to advance the effects through their phases. The last registered Entity was used to check the initial position, scale, and presence of the animation, as well as the linear movement and final position.

ItemComponent was tested with general unit tests to check each ItemComponent returns the correct type for the current Items with effects implemented. This was also visually tested in-game and via logger notes as Items are correctly recognised from the Deck.