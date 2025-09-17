# Wallet System

## Introduction

The Wallet system manages a player's in-game currency and skill points, providing the foundation for the game's economy and progression mechanics. It tracks both coins and skill points, handles currency transactions for shop purchases and skill unlocks, and ensures proper validation for all monetary operations. The system integrates with various game systems to support purchasing items, unlocking skills, and displaying current balances throughout the game interface.

## Key Components

* **`Wallet` class**: Core data management for storing and updating coins and skill points
* **`HudDisplay` class**: UI component for displaying currency on the main game screen
* **`ShopScreen` integration**: Displays wallet balance during item purchases
* **`SkillTreeScreen` integration**: Shows skill points for skill unlocking

## Implementation

The Wallet system uses a simple data container approach with validation for all currency operations. It maintains separate counters for coins and skill points, provides methods for both direct setting and incremental changes, and includes built-in validation to prevent negative values. The system integrates with the Profile system for persistence and connects to various UI components for real-time balance display. All currency operations are logged for debugging and tracking purposes.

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
        +addSkillsPoints(skillsPoints) void
        +purchaseShopItem(itemCost) boolean
        +unlockSkill(skillCost) void
    }
    
    class HudDisplay {
        -Label coinsLabel
        +updateCoinsDisplay() void
        +refreshUI() void
    }
    
    class ShopScreen {
        -Wallet wallet
        +displayWalletBalance() void
        +validatePurchase(cost) boolean
    }
    
    class SkillTreeScreen {
        -Wallet wallet
        +displaySkillPoints() void
        +validateSkillUnlock(cost) boolean
    }
    
    class Profile {
        -Wallet wallet
        +getWallet() Wallet
    }
    
    Wallet --> HudDisplay : displays balance
    Wallet --> ShopScreen : validates purchases
    Wallet --> SkillTreeScreen : validates unlocks
    Profile --> Wallet : contains
```

## Usage

### Key Public Methods

**`getCoins()`** - Gets the current coin balance. Use this to display currency or check available funds.

**`getSkillsPoints()`** - Gets the current skill points balance. Use this for skill tree displays and validation.

**`setCoins(int coins)`** - Sets the coin balance to a specific value. Use this for initialization or direct balance updates.

**`setSkillsPoints(int skillsPoints)`** - Sets the skill points balance to a specific value. Use this for initialization or direct balance updates.

**`addCoins(int coins)`** - Adds coins to the current balance. Use this when players collect coins in-game.

**`addSkillsPoints(int skillsPoints)`** - Adds skill points to the current balance. Use this when players earn skill points from achievements.

**`purchaseShopItem(int itemCost)`** - Attempts to purchase an item with coins. Use this for shop transactions - returns true if successful, false if insufficient funds.

**`unlockSkill(int skillCost)`** - Deducts skill points for skill unlocking. Use this when players unlock skills in the skill tree.

### Example Usage

```java
// Get wallet from profile
Wallet wallet = ServiceLocator.getProfileService().getProfile().getWallet();

// Check current balances
int coins = wallet.getCoins();
int skillPoints = wallet.getSkillsPoints();

// Add currency when earned
wallet.addCoins(50); // Player collected coins
wallet.addSkillsPoints(2); // Player earned skill points

// Purchase shop item
if (wallet.purchaseShopItem(25)) {
    System.out.println("Item purchased successfully!");
} else {
    System.out.println("Insufficient funds!");
}

// Unlock skill
if (wallet.getSkillsPoints() >= 5) {
    wallet.unlockSkill(5);
    System.out.println("Skill unlocked!");
}

// Set specific values (for initialization)
wallet.setCoins(100);
wallet.setSkillsPoints(10);
```

## Testing

The Wallet system includes comprehensive unit testing through `WalletTest` class, covering both default and parameterized constructor initialization, getter and setter method functionality, currency addition and deduction operations, and edge cases like negative value handling and insufficient funds scenarios. Visual testing ensures that currency displays update correctly across all UI components (HudDisplay, ShopScreen, SkillTreeScreen) and that balance changes are reflected immediately in the interface. Integration testing verifies that wallet operations work correctly with the Profile system for persistence and with other game systems for currency transactions.

