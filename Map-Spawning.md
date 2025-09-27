# Introduction

The aim of this implementation is to simplify the map loading process by cutting away the tiling logic.

<img width="600" alt="Level 1 Map" src="https://github.com/user-attachments/assets/daafceec-3c90-4403-a8fd-5220f3eaab72" />


# Creating and Using

This method generates the game map as a single image entity, scaling it to match the specified world dimensions and optionally positioning it either at the bottom-left corner or centered in the world. It returns the fully prepared entity ready for rendering in the game.
Also, it can be used by mapping the level integer to a TerrainFactory.TerrainType (currently supporting levels 1 and 2). If an unsupported level is provided, it logs an error and returns null.

````java
public Entity createLevelMap(int level) {
    TerrainFactory.TerrainType terrainType;

    switch (level) {
      case 1:
        terrainType = TerrainFactory.TerrainType.LEVEL_ONE_MAP;
        break;
      case 2:
        terrainType = TerrainFactory.TerrainType.LEVEL_TWO_MAP;
        break;
      default:
        logger.error("Unsupported level: {}", level);
        return null;
    }

    TerrainComponent terrain = terrainFactory.createTerrain(terrainType);
    if (terrain == null) {
      logger.error("Failed to create map terrain for level {}", level);
      return null;
    }

    Entity mapEntity = new Entity().addComponent(terrain);
    logger.debug("Map entity for level {} created successfully", level);
    return mapEntity;
  }
}
```
