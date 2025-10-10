Defence generators are non-damaging defence entities.  Their main role is to assist players in gaining more / maintaining defence entities. For example, the furnace generates sufficient in-game currency to purchase new human entities and the healer adds more health to the current Defence Entities on the grid.  They are distinguished from damaging defence entities via the attachment of the GeneratorStatsComponent and only not having an attack animation.

## Key Components
* `GeneratorFactory`: creates the furnace entity and links it to `CurrencyGeneratorComponent`
* `LevelGameArea`: links in-game currency generation to furnace spawning.
* `CurrencyGeneratorComponent`: handles the initialisation and animation of said scrap components.
* `Currency`: handles the behind-the-scenes currency system where additions and spending are implemented.

## Implementation
* `createFurnace` is called in `LevelGameArea` within the defense deck, meaning upon selection, furnaces can be placed on the grid
* As soon as a furnace is placed on the grid `spawnScrap` is called, which initialises currency generation
   * A smaller sized scrap metal sprite appears just below the furnace after 15 seconds. When this is clicked, it is added to the Currency count, controlled by `ScrapHudDisplay`

## Usage
* Scrap metal can be increased in the following ways:
   * A new entity with associated `CurrencyGeneratorComponent` can be initialised which will increase currency via scrap metal spawn animation
   * via `getCurrencyService`, scrap metal can be added directly to the display using the `add` function

## Designs
The basic furnace sprite:

![furnace](https://github.com/user-attachments/assets/ead2d2b7-3de3-448a-b00b-a162e44afd47)

The basic healer sprite:

<img width="240" height="240" alt="healer_1" src="https://github.com/user-attachments/assets/899c9269-5286-4488-b849-25d3e50f8faa" />

## UML Diagrams
### Defence Entity
<img width="800" height="600" alt="DefencesUML" src="https://github.com/user-attachments/assets/fe76ab1a-a9dd-49da-9df9-db5468fe176d" />

### Currency System
<img width="800" height="600" alt="CurrencyUML" src="https://github.com/user-attachments/assets/17f610de-9d4f-46d6-9fec-cc7ea61ee82f" />

