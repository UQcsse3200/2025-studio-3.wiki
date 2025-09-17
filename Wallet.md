# Wallet System

## Introduction

The Wallet system manages a player's in-game currency and skill points, providing the foundation for the game's economy and progression mechanics. It tracks both coins and skill points with default starting values (30 coins, 1 skill point), handles currency transactions for shop purchases and skill unlocks, and ensures proper validation to prevent negative values. The system integrates with various game systems to support purchasing items, unlocking skills, and displaying current balances throughout the game interface.

## Key Components

* **`Wallet` class**: Core data management for storing and updating coins and skill points
* **`MainMapNavigationMenu` class**: UI component displaying wallet balance in the top-right corner
* **`ShopScreen` integration**: Displays wallet balance during item purchases
* **`SkillTreeScreen` integration**: Shows skill points for skill unlocking

## Implementation

The Wallet system uses a simple data container approach with built-in validation for all currency operations. It maintains separate counters for coins and skill points, provides methods for both direct setting and incremental changes, and includes validation to prevent negative values with error logging. The system integrates with the Profile system for persistence and connects to various UI components for real-time balance display. All currency operations are logged for debugging and tracking purposes.

```mermaid
classDiagram
    class Wallet {
        -int coins
        -int skillsPoints
        +Wallet()
        +Wallet(coins, skillsPoints)
        +getCoins() int
        +getSkillsPoints() int
        +setCoins(coins) void
        +setSkillsPoints(skillsPoints) void
        +addCoins(coins) void
        +addSkillsPoints(achievementSkillsPoints) void
        +purchaseShopItem(itemCost) boolean
        +unlockSkill(skillCost) void
    }
    
    class MainMapNavigationMenu {
        -Label skillPointsLabel
        -Label coinsLabel
        +updateDisplay() void
        +setSkillPoints(amount) void
        +setCoins(amount) void
    }
    
    class ShopScreen {
        -MainMapNavigationMenu navigationMenu
        +displayWalletBalance() void
    }
    
    class SkillTreeScreen {
        -Wallet wallet
        +displaySkillPoints() void
    }
    
    class Profile {
        -Wallet wallet
        +getWallet() Wallet
    }
    
    Wallet --> MainMapNavigationMenu : displays balance
    Wallet --> ShopScreen : validates purchases
    Wallet --> SkillTreeScreen : validates unlocks
    Profile --> Wallet : contains
```

## Usage

### Key Public Methods

**`getCoins()`** - Gets the current coin balance. Use this to display currency or check available funds.

**`getSkillsPoints()`** - Gets the current skill points balance. Use this for skill tree displays and validation.

**`setCoins(int coins)`** - Sets the coin balance to a specific value with validation. Use this for initialization or direct balance updates - prevents negative values.

**`setSkillsPoints(int skillsPoints)`** - Sets the skill points balance to a specific value with validation. Use this for initialization or direct balance updates - prevents negative values.

**`addCoins(int coins)`** - Adds coins to the current balance. Use this when players collect coins in-game - allows negative values for deductions.

**`addSkillsPoints(int achievementSkillsPoints)`** - Adds skill points to the current balance. Use this when players earn skill points from achievements - allows negative values for deductions.

**`purchaseShopItem(int itemCost)`** - Attempts to purchase an item with coins. Use this for shop transactions - returns true if successful, false if insufficient funds, with logging.

**`unlockSkill(int skillCost)`** - Deducts skill points for skill unlocking. Use this when players unlock skills in the skill tree - assumes validation is handled externally.

### Example Usage

```java
// Get wallet from profile
Wallet wallet = ServiceLocator.getProfileService().getProfile().getWallet();

// Check current balances (default: 30 coins, 1 skill point)
int coins = wallet.getCoins(); // Returns 30
int skillPoints = wallet.getSkillsPoints(); // Returns 1

// Add currency when earned
wallet.addCoins(50); // Player collected coins
wallet.addSkillsPoints(2); // Player earned skill points from achievement

// Purchase shop item with validation
if (wallet.purchaseShopItem(25)) {
    System.out.println("Item purchased successfully!");
    // Coins reduced by 25, logged as "Item purchased"
} else {
    System.out.println("Insufficient funds!");
    // Logged as "Not enough coins to purchase"
}

// Unlock skill (assumes external validation)
wallet.unlockSkill(5); // Reduces skill points by 5

// Set specific values (for initialization with validation)
wallet.setCoins(100); // Sets to 100
wallet.setSkillsPoints(10); // Sets to 10
wallet.setCoins(-10); // Ignored, logged as error
```

## Testing

The Wallet system includes comprehensive unit testing through `WalletTest` class, covering both default constructor (30 coins, 1 skill point) and parameterized constructor initialization, getter and setter method functionality with negative value validation, currency addition and deduction operations including negative additions, and edge cases like insufficient funds scenarios and exact amount purchases. Visual testing ensures that currency displays update correctly in the MainMapNavigationMenu component and that balance changes are reflected immediately across all UI components. Integration testing verifies that wallet operations work correctly with the Profile system for persistence and with other game systems for currency transactions, including proper error handling and logging.

