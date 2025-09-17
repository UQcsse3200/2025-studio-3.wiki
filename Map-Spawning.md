# Introduction

The aim of this implementation is to simplify the map loading process by cutting away the tiling logic.

<img width="600" alt="Level 1 Map" src="https://github.com/user-attachments/assets/daafceec-3c90-4403-a8fd-5220f3eaab72" />


# Creating and Using

This method generates the game map as a single image entity, scaling it to match the specified world dimensions and optionally positioning it either at the bottom-left corner or centered in the world. It returns the fully prepared entity ready for rendering in the game.

``` public Entity createLevelOneMap(float worldWidth, float worldHeight, boolean bottomLeft) {
    // Ensure the texture is loaded
    if (!resourceService.containsAsset(MAP_IMAGE, Texture.class)) {
      resourceService.loadTextures(new String[] {MAP_IMAGE});
      resourceService.loadAll();
    }

    Texture texture = resourceService.getAsset(MAP_IMAGE, Texture.class);
    if (texture == null) {
      logger.error("Failed to load map texture: {}", MAP_IMAGE);
      return null;
    }

    TextureRenderComponent renderComponent = new TextureRenderComponent(texture);
    Entity mapEntity = new Entity().addComponent(renderComponent);

    // Scale the entity to fit the world dimensions
    float scaleX = worldWidth / texture.getWidth();
    float scaleY = worldHeight / texture.getHeight();
    mapEntity.setScale(scaleX, scaleY);

    // Position the map
    if (bottomLeft) {
      mapEntity.setPosition(0f, 0f);
    } else {
      mapEntity.setPosition(worldWidth / 2f, worldHeight / 2f);
    }
```
