# Introduction

The aim of this implementation is to simplify the map loading process by cutting away the tiling logic.

<img width="576" height="256" alt="level-1-map-v1" src="https://github.com/user-attachments/assets/3cd63e3f-c96f-4a3f-8901-2bd1ef7bd840" />


# Creating and Using

To create the map as a single image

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
