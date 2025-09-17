# Inventory System

## Introduction

The Inventory system manages the player's collection of items throughout the game. It provides a simple container for storing item keys and retrieving item configurations, allowing players to collect, store, and manage various game items. The system integrates with the game's configuration service to provide detailed item information when needed.

## Key Components

* **`Inventory` class**: Core data management for storing and retrieving player items
* **`InventoryDisplay` class**: UI component that renders a grid of inventory items on screen
* **`InventoryScreen` class**: Game screen containing the inventory display with navigation controls

## Implementation

The Inventory system uses a simple ArrayList-based architecture for storing item keys, providing efficient add/remove operations and easy iteration. The system integrates with the ConfigService to retrieve detailed item configurations when displaying items to the player. The UI components handle the visual presentation of items in a scrollable grid format, making it easy for players to browse their collected items.

```mermaid
classDiagram
    class Inventory {
        -List~String~ items
        +Inventory()
        +addItem(itemKey) void
        +removeItem(itemKey) void
        +getKeys() List~String~
        +contains(itemKey) boolean
        +getInventoryItems() Map~String, BaseItemConfig~
    }
    
    class InventoryDisplay {
        -GdxGame game
        -Table rootTable
        -Map~String, BaseItemConfig~ inventoryItems
        +InventoryDisplay(game)
        +create() void
        -addActors() void
        -makeInventoryGrid() ScrollPane
    }
    
    class InventoryScreen {
        -GdxGame game
        +InventoryScreen(game)
        +create() void
        -createUI() void
    }
    
    class ConfigService {
        +getItemConfig(key) BaseItemConfig
    }
    
    class Profile {
        +getInventory() Inventory
    }
    
    Inventory --> ConfigService : uses
    Inventory --> Profile : belongs to
    InventoryDisplay --> Inventory : displays
    InventoryScreen --> InventoryDisplay : contains
```

## Usage

### Key Public Methods

**`addItem(String itemKey)`** - Adds an item to the inventory by its key. Use this when a player collects or purchases an item.

**`removeItem(String itemKey)`** - Removes the first occurrence of an item from the inventory. Use this when a player uses or consumes an item.

**`contains(String itemKey)`** - Checks if the inventory contains a specific item. Use this to verify if a player has a required item before allowing certain actions.

**`getKeys()`** - Returns a list of all item keys in the inventory. Use this to iterate through all items or display them in a list.

**`getInventoryItems()`** - Returns a map of item keys to their configurations. Use this when you need detailed item information for display purposes.

### Example Usage

```java
// Get player inventory
Inventory inventory = ServiceLocator.getProfileService().getProfile().getInventory();

// Add items when collected
inventory.addItem("sword");
inventory.addItem("potion");

// Check if player has required item
if (inventory.contains("key")) {
    // Allow player to open door
}

// Use an item
inventory.removeItem("potion");

// Display all items
Map<String, BaseItemConfig> items = inventory.getInventoryItems();
for (Map.Entry<String, BaseItemConfig> entry : items.entrySet()) {
    System.out.println("Item: " + entry.getKey());
}
```

## Testing

The Inventory system includes comprehensive unit testing through `InventoryTest` class, covering basic operations like adding and removing items, edge cases such as null and empty string handling, duplicate item management, and large-scale operations with many items. The tests verify that the ArrayList-based implementation maintains proper order and handles all edge cases correctly. Visual testing ensures the `InventoryScreen` displays items properly in a grid layout with appropriate scrolling functionality for large inventories.
