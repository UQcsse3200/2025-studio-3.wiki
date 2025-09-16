Defense generators assist players in generating sufficient in-game currency to purchase new human entities. The furnace is the main defense generator, and it generates 25 pieces of scrap metal every 15 seconds. 

## Key Components
* `DefenceFactory`: creates the furnace entity and links it to `CurrencyGeneratorComponent`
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



