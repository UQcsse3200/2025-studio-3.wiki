# Shop System

## Introduction

The Shop system provides a comprehensive user interface for players to purchase items using their in-game currency. It features a rotating selection of three randomly generated items that reset hourly, handles complete purchase transactions with wallet validation, and manages item transfer to the player's inventory. The system includes real-time countdown timers, purchase confirmation dialogs, and comprehensive statistics tracking for all transactions.

## Key Components

* **`ShopScreen` class**: Main game screen managing shop services and UI creation
* **`ShopDisplay` class**: Core UI component rendering the shop interface with item slots and timer
* **`ShopActions` class**: Handles navigation and user interactions within the shop
* **`ShopRandomizer` class**: Utility for generating randomized item selections based on player and time
* **`MainMapNavigationMenu` class**: Displays current wallet balance in the shop interface

## Implementation

The Shop system uses a layered architecture where ShopScreen manages service registration and asset loading, while ShopDisplay handles the complete UI presentation including item randomization, purchase flow, and timer management. The system integrates with ConfigService for item data, ProfileService for wallet and inventory access, and DialogService for purchase confirmations. Items are randomized using a combination of player name and current time to ensure varied selections that reset hourly.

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
        -unloadAssets() void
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
        -initializeShopItems() void
        -onItemSlotClicked(slotIndex, itemTexture) void
        -onPurchaseClicked(itemKey) void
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
    
    class ConfigService {
        +getItemConfigs() BaseItemConfig[]
        +getItemKeys() String[]
        +getItemConfig(key) BaseItemConfig
    }
    
    class ProfileService {
        +getProfile() Profile
    }
    
    class DialogService {
        +warning(title, message, onConfirm, onCancel) void
        +error(title, message) void
        +info(title, message) void
    }
    
    ShopScreen --> ShopDisplay : contains
    ShopScreen --> ShopActions : contains
    ShopDisplay --> ShopRandomizer : uses
    ShopDisplay --> ConfigService : loads item data
    ShopDisplay --> ProfileService : accesses wallet/inventory
    ShopDisplay --> DialogService : shows purchase dialogs
```

## Usage

### Key Public Methods

**`ShopScreen(GdxGame game)`** - Initializes the shop screen with all required services and loads assets. Use this to create the complete shop experience.

**`ShopDisplay()`** - Creates the shop display component with randomized items and timer. Use this to render the interactive shop interface.

**`ShopActions(GdxGame game)`** - Handles navigation events like returning to the world map. Use this to manage user interactions.

**`ShopRandomizer.getShopItemIndexes(String seed, int min, int max, LocalDateTime dateTime)`** - Generates three randomized item indexes for shop selection. Use this to create varied item offerings that change based on player and time.

**`updateTimer()`** - Updates the countdown display showing time until shop reset. Use this to provide real-time feedback to players.

**`onItemSlotClicked(int slotIndex, String itemTexture)`** - Handles item selection and shows purchase dialog. Use this to process user item selection.

**`onPurchaseClicked(String itemKey)`** - Processes the complete purchase transaction including wallet validation and inventory updates. Use this to finalize purchases.

### Example Usage

```java
// Create shop screen with all services
ShopScreen shopScreen = new ShopScreen(game);

// Shop display automatically initializes with random items
ShopDisplay display = new ShopDisplay();
display.create(); // Sets up UI and randomizes items

// Items are automatically randomized using player name and current time
String playerName = ServiceLocator.getProfileService().getProfile().getName();
int[] itemIndexes = ShopRandomizer.getShopItemIndexes(
    playerName, 0, allItemKeys.length - 1, LocalDateTime.now());

// Purchase flow is handled automatically through click listeners
// When player clicks item, it shows confirmation dialog
// On confirmation, it validates wallet, processes payment, adds to inventory
// and updates statistics (purchasesMade, itemsCollected, coinsSpent)

// Timer updates automatically every frame
display.update(); // Updates countdown timer display
```

## Visual Interface

The Shop system provides an intuitive interface with hourly rotating items:

<img width="625" height="390" alt="Shop Interface" src="https://github.com/user-attachments/assets/57f1736e-120c-486f-913b-6e1cb0d4a30f" />

<img width="625" height="390" alt="Shop with Items" src="https://github.com/user-attachments/assets/0a9d1333-4655-4878-a005-ea014dc49802" />

## Testing

The Shop system includes comprehensive testing through `ShopRandomizerTest` for randomization functionality and extensive visual testing for the complete user experience. Unit tests verify that the randomizer generates exactly 3 item indexes, maintains proper index ranges, provides consistent results with the same seed and time, and produces different results with different seeds. Visual testing ensures the shop display renders correctly with proper item positioning, purchase transactions work seamlessly with wallet integration, currency displays update in real-time, purchase confirmation dialogs function properly, and purchased items appear correctly in the inventory. The testing covers the complete purchase flow from item selection through confirmation to inventory storage and statistics updates.