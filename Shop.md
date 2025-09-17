# Shop System

## Introduction

The Shop system provides a user interface for players to purchase items using their in-game currency. It displays a rotating selection of items with randomized availability, handles purchase transactions through wallet integration, and manages the transfer of purchased items to the player's inventory. The system ensures proper currency validation and provides visual feedback for successful purchases and insufficient funds.

## Key Components

* **`ShopScreen` class**: Main game screen containing the shop interface
* **`ShopDisplay` class**: UI component that renders the shop interface and item selection
* **`ShopActions` class**: Handles user interactions and navigation within the shop
* **`ShopRandomizer` class**: Utility for generating randomized item selections
* **`ItemRegistry` class**: Central catalog of available items with metadata

## Implementation

The Shop system follows a screen-based architecture where the ShopScreen manages the overall shop experience, while ShopDisplay handles the visual presentation of items and currency. The system uses a randomization approach to provide varied item selections, integrates with the Wallet system for currency validation, and connects to the Inventory system for item storage. The ItemRegistry provides a centralized catalog of available items with their associated metadata and asset paths.

```mermaid
classDiagram
    class ShopScreen {
        -GdxGame game
        -Renderer renderer
        -String[] shopTextures
        -String[] itemTextures
        +ShopScreen(game)
        +render(delta) void
        +resize(width, height) void
        +dispose() void
        -loadAssets() void
        -createUI() void
    }
    
    class ShopDisplay {
        -ImageButton[] itemSlots
        -String[] itemKeys
        -Label timerLabel
        -Table mainTable
        -ImageButton closeButton
        +ShopDisplay()
        +create() void
        +update() void
        -addActors() void
        -createShopUI() void
        -updateTimer() void
    }
    
    class ShopActions {
        -GdxGame game
        +ShopActions(game)
        +create() void
        -onBack() void
    }
    
    class ShopRandomizer {
        +getShopItemIndexes(seed, min, max, dateTime) int[]
    }
    
    class ItemRegistry {
        +ITEMS ItemEntry[]
        +ItemEntry record
    }
    
    class Wallet {
        +getCoins() int
        +purchaseShopItem(cost) boolean
    }
    
    class Inventory {
        +addItem(itemKey) void
        +contains(itemKey) boolean
    }
    
    ShopScreen --> ShopDisplay : contains
    ShopScreen --> ShopActions : contains
    ShopDisplay --> ShopRandomizer : uses
    ShopDisplay --> ItemRegistry : uses
    ShopDisplay --> Wallet : validates purchases
    ShopDisplay --> Inventory : adds purchased items
```

## Usage

### Key Public Methods

**`ShopScreen(GdxGame game)`** - Creates a new shop screen instance. Use this to initialize the shop interface.

**`ShopDisplay()`** - Creates the shop display component. Use this to render the shop UI elements.

**`ShopActions(GdxGame game)`** - Creates shop action handlers. Use this to manage user interactions.

**`ShopRandomizer.getShopItemIndexes(String seed, int min, int max, LocalDateTime dateTime)`** - Generates randomized item indexes for shop selection. Use this to create varied item offerings.

**`ItemRegistry.ITEMS`** - Access the static array of available items. Use this to iterate through all purchasable items.

### Example Usage

```java
// Create shop screen
ShopScreen shopScreen = new ShopScreen(game);

// Access shop display
ShopDisplay display = new ShopDisplay();
display.create();

// Generate random shop items
int[] itemIndexes = ShopRandomizer.getShopItemIndexes("player123", 0, 10, LocalDateTime.now());

// Access item registry
for (ItemRegistry.ItemEntry entry : ItemRegistry.ITEMS) {
    String itemKey = entry.key();
    String assetPath = entry.assetPath();
    // Load item texture and display
}

// Check wallet before purchase
Wallet wallet = ServiceLocator.getProfileService().getProfile().getWallet();
if (wallet.getCoins() >= itemCost) {
    boolean success = wallet.purchaseShopItem(itemCost);
    if (success) {
        // Add item to inventory
        Inventory inventory = ServiceLocator.getProfileService().getProfile().getInventory();
        inventory.addItem(itemKey);
    }
}
```

## Visual Interface

The Shop system provides an intuitive interface for item purchasing:

<img width="625" height="390" alt="Shop Interface" src="https://github.com/user-attachments/assets/57f1736e-120c-486f-913b-6e1cb0d4a30f" />

<img width="625" height="390" alt="Shop with Items" src="https://github.com/user-attachments/assets/0a9d1333-4655-4878-a005-ea014dc49802" />

## Testing

The Shop system includes comprehensive testing through `ShopRandomizerTest` for randomization functionality and visual testing for the complete user experience. Unit tests verify that the randomizer generates correct array sizes, maintains index ranges, and provides consistent results with the same seed. Visual testing ensures the shop display renders correctly, purchase transactions work properly with wallet integration, currency updates are reflected accurately, and purchased items appear in the inventory. The testing covers the complete purchase flow from item selection to inventory storage.