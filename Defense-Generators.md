Defence generators are non-damaging defence entities that boost game/player statistics. For example, the furnace contributes to in-game currency generation - allowing the player to purchase new human entities. The creation and usage of generators is essentially the same as regular defense entities through parallel implementation.

## Key Components
* `GeneratorFactory`: creates the furnace entity and links it to `CurrencyGeneratorComponent`
* `LevelGameArea`: links in-game currency generation to furnace spawning.
* `defences.json`: specifies all necessary config details.
* `CurrencyGeneratorComponent`: handles the initialisation and animation of said scrap components.
* `Currency`: handles the behind-the-scenes currency system where additions and spending are implemented.

## Implementation
* `defences.json` - generator entities require fewer configs as they do not need to store attack stat information
``` java
"furnace": {
        "name": "Furnace",
        "description": "This building produces scrap, used to install new defences.",
        "assetPath": "images/entities/defences/forge_1.png",
        "atlasPath": "images/entities/defences/forge.atlas",
        "health": 1,
        "interval": 7,
        "scrapValue": 25,
        "cost": 50,
        "soundPath": "sounds/forge-place.mp3"
      }
```
* `BaseGeneratorConfig` & `GeneratorStatsComponent` - Both operate in a similar way to their defense counterparts
* `GeneratorFactory` - A base generator entity is created in `createBaseGenerator` with common physics and hitbox components. This entity is then extended on in `createGeneratorUnit` which reads in the config specifications, including soundPath and animation paths.
``` java
public static Entity createBaseGenerator() {

    ColliderComponent solid =
        new ColliderComponent()
            .setCollisionFilter(
                PhysicsLayer.NPC,
                (short) (PhysicsLayer.DEFAULT | PhysicsLayer.OBSTACLE | PhysicsLayer.ENEMY));

    Entity npc =
        new Entity()
            .addComponent(solid)
            .addComponent(new PhysicsComponent().setBodyType(BodyDef.BodyType.StaticBody))
            .addComponent(new HitboxComponent().setLayer(PhysicsLayer.NPC))
            .addComponent(new ColliderComponent())
            .addComponent(new HitMarkerComponent());

    npc.getComponent(PhysicsComponent.class).setBodyType(BodyDef.BodyType.StaticBody);
    PhysicsUtils.setScaledCollider(npc, 0.9f, 0.4f);
    return npc;
  }
```
* `LevelGameArea` - Just as defenders must be included in the arsenal, all generators are spawned in the level through the arsenal. Importantly, if the spawned entity is a furnace, `spawnScrap` is called, which initialises currency generation
   * A smaller sized scrap metal sprite appears just below the furnace after 15 seconds. When this is clicked, it is added to the Currency count, controlled by `ScrapHudDisplay`

## Usage
* Scrap metal can be increased in the following ways:
   * A new entity with associated `CurrencyGeneratorComponent` can be initialised which will increase currency via scrap metal spawn animation
   * via `getCurrencyService`, scrap metal can be added directly to the display using the `add` function
* When using the furnace the price of the furnace will increase after every use at a rate of 50 scrap. This is to reduce players over using this defense generator.

## Current Generator Designs
<img width="236" height="236" alt="image" src="https://github.com/user-attachments/assets/90cba83a-2f43-465d-944b-49e36f5420ed" />

<img width="240" height="240" alt="healer_1" src="https://github.com/user-attachments/assets/899c9269-5286-4488-b849-25d3e50f8faa" />

## UML Diagrams
### Defence Entity
<img width="800" height="600" alt="DefencesUML" src="https://github.com/user-attachments/assets/fe76ab1a-a9dd-49da-9df9-db5468fe176d" />

### Currency System
<img width="800" height="600" alt="CurrencyUML" src="https://github.com/user-attachments/assets/17f610de-9d4f-46d6-9fec-cc7ea61ee82f" />

