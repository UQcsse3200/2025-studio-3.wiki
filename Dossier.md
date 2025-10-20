# Introduction
The Dossier displays all the information about each [robot](enemy) and [human](Defense-Entities) entity in a user-friendly book-style interface.  The information is first read from their respective JSON config files and then passed through the `ConfigService` that loads and manages the entity data. The `DossierDisplay` component then renders this information in a formatted book layout with dynamic background switching, navigation controls, and a two-page design for optimal information display.


# Key Components
* `DossierDisplay` class: UI component that renders all information formatted in a book-style layout with dynamic backgrounds and navigation controls.
* `DossierScreen` class: [Game Screen](Game-Screens) containing the dossier page that initializes services and creates the UI.
* `ConfigService` class: Service that loads and manages all entity configurations from JSON files.


# Implementation
Predefined information about each robot and human entity is stored inside their respective JSON config files (`configs/enemies.json` for robots and `configs/defences.json` for humans). These files are loaded by the `ConfigService` during initialization, which provides the data to the `DossierDisplay` component through service locator pattern.


### ConfigService Methods::
- `ConfigService()`: Constructor that loads all config files including enemies, defenders, and generators.
- `getEnemyConfigs()`: Returns a map of all enemy configurations.
- `getDefenderConfigs()`: Returns a map of all defender configurations.
- `getGeneratorConfigs()`: Returns a map of all generator configurations.
- `getEnemyConfig(String key)`: Returns the config for a specific enemy entity.
- `getDefenderConfig(String key)`: Returns the config for a specific defender entity.
- `getGeneratorConfig(String key)`: Returns the config for a specific generator entity.

### DossierDisplay Methods:
- `DossierDisplay(GdxGame game)`: Constructor that initializes the display and loads entity configurations from ConfigService.
- `create()`: Initializes the component, sets up event listeners, and creates the UI.
- `addActors()`: Creates the main UI layout including title, swap buttons, dossier table, and entity buttons.
- `changeTypeListener()`: Event listener for switching between human and robot entity types.
- `makeSwapBtn()`: Creates the bookmark-style buttons for switching between entity types.
- `updateDossierInfoListener()`: Event listener for updating entity information when browsing.
- `makeEntitiesButtons()`: Creates buttons for each entity in the current type with event listeners.
- `makeDossierTable()`: Constructs the main book-style layout with entity image and information.
- `getEntityName(String entityKey)`: Retrieves the display name for an entity.
- `getEntitySprite(String entityKey)`: Retrieves the sprite image for an entity.
- `getEntityInfo(String entityKey)`: Retrieves formatted information text for an entity.

### Key Features:
- **Entity Type Switching**: Toggle between human (defenders + generators) and robot (enemies) entities
- **Book-Style Layout**: Two-page design with entity sprite on the left and information on the right
- **Dynamic Entity Loading**: Automatically loads entities from config files without hardcoding
- **Sound Effects**: Plays page turn sound when switching entities
- **Responsive Design**: Uses UIFactory patterns for consistent scaling and styling

# Usage
* **Adding New Entities**: New robots or humans can be added by:
  1. Adding the entity configuration to the appropriate JSON file (`configs/enemies.json` for robots, `configs/defences.json` for humans)
  2. Ensuring the entity has proper configuration fields (name, description, health, attack, assetPath, etc.)
  3. The entity will automatically appear in the dossier without code changes

* **Entity Configuration Format** (example for enemies):
```json
{
  "standardRobot": {
    "name": "Standard Robot",
    "description": "A basic robotic enemy unit",
    "health": 100,
    "attack": 25,
    "assetPath": "images/entities/robots/standard_robot.png"
  }
}
```

* **Entity Configuration Format** (example for defenders):
```json
{
  "turret": {
    "name": "Defense Turret",
    "description": "A stationary defensive structure",
    "health": 200,
    "damage": 50,
    "assetPath": "images/entities/defenders/turret.png"
  }
}
```

* **Asset Requirements**: The dossier system requires:
  - `images/ui/human-dossier.png`: Book-style with human bookmark
  - `images/ui/robot-dossier.png`: Book-style with robot bookmark
  - `sounds/dossier_page_turn.mp3`: Sound effect for page turning
  - Entity sprite images referenced in config files

# Testing
* **Functional Testing**: Event listeners are tested by logging button press information to verify correct behavior.
* **Visual Testing**: Manual testing ensures all buttons work correctly, resizing functions properly, and information displays accurately.
* **Integration Testing**: Verifies that entity configurations are loaded correctly from JSON files and displayed properly in the UI.

Checking all functionality works as intended below:

https://github.com/user-attachments/assets/52e48d46-007a-40ac-97b9-e63737ae4c11

# UML Diagram
<img width="1106" height="1256" alt="image" src="https://github.com/user-attachments/assets/4fbc9d24-2cbe-4399-b9d3-abcf02ccc7a5" />
<img width="858" height="795" alt="image" src="https://github.com/user-attachments/assets/7902fb1a-b5e7-43e6-8079-14e750846e85" />
<img width="460" height="1262" alt="image" src="https://github.com/user-attachments/assets/8ed2e8f4-cf06-48a6-aea8-5349689b6c23" />
