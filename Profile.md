# Profile System

## Introduction

The Profile system serves as the central data container for all player progression and persistent data across game sessions. It acts as a registry that manages the player's wallet, inventory, skills, achievements, statistics, arsenal, and current level information. The profile is the backbone of the game's progression system, ensuring that player data persists between sessions and can be easily accessed throughout the game.

## Key Components

* **`Profile` class**: Core data container for all player progression information
* **`Wallet` integration**: Manages player currency and skill points
* **`Inventory` integration**: Tracks collected items
* **`Statistics` integration**: Records player achievements and statistics
* **`Arsenal` integration**: Manages unlocked defence structures
* **`SkillSet` integration**: Handles skill tree progression

## Implementation

The Profile system uses a composition pattern where the Profile class contains instances of various progression systems. It supports both default initialization for new players and parameterized construction for loading saved data. The system integrates with the Persistence layer for save/load operations and provides a centralized interface for accessing all player-related data throughout the game.

```mermaid
classDiagram
    class Profile {
        -String name
        -Wallet wallet
        -Inventory inventory
        -SkillSet skillset
        -Statistics statistics
        -Arsenal arsenal
        -String currentLevel
        +Profile()
        +Profile(name, wallet, inventory, skillset, statistics, arsenal, currentLevel)
        +getName() String
        +setName(name) void
        +getCurrentLevel() String
        +setCurrentLevel(currentLevel) void
        +getWallet() Wallet
        +getInventory() Inventory
        +getSkillset() SkillSet
        +getStatistics() Statistics
        +getArsenal() Arsenal
    }
    
    class Wallet {
        +getCoins() int
        +addCoins(amount) void
        +getSkillPoints() int
        +addSkillPoints(amount) void
    }
    
    class Inventory {
        +addItem(itemKey) void
        +removeItem(itemKey) void
        +contains(itemKey) boolean
        +getKeys() List~String~
    }
    
    class Statistics {
        +getStatistic(key) int
        +setStatistic(key, value) void
        +incrementStatistic(key) void
        +isAchievementUnlocked(key) boolean
    }
    
    class Arsenal {
        +unlockDefence(defenceKey) void
        +lockDefence(defenceKey) void
        +contains(defenceKey) boolean
        +getKeys() List~String~
    }
    
    class SkillSet {
        +getUnlockedSkills() List~String~
        +unlockSkill(skillKey) void
    }
    
    Profile --> Wallet : contains
    Profile --> Inventory : contains
    Profile --> Statistics : contains
    Profile --> Arsenal : contains
    Profile --> SkillSet : contains
```

## Usage

### Key Public Methods

**`getName()`** - Gets the player's profile name. Use this for display purposes and save file identification.

**`setName(String name)`** - Sets the player's profile name. Use this when creating a new profile or updating the name.

**`getCurrentLevel()`** - Gets the player's current level identifier. Use this to determine which level to load.

**`setCurrentLevel(String currentLevel)`** - Sets the player's current level. Use this when progressing through levels.

**`getWallet()`** - Gets the player's wallet for currency management. Use this to access coins and skill points.

**`getInventory()`** - Gets the player's inventory for item management. Use this to add/remove items.

**`getStatistics()`** - Gets the player's statistics for tracking progress. Use this for achievement systems.

**`getArsenal()`** - Gets the player's arsenal for defence management. Use this to check unlocked defences.

**`getSkillset()`** - Gets the player's skill set for skill tree management. Use this for skill progression.

### Example Usage

```java
// Get profile from ProfileService
Profile profile = ServiceLocator.getProfileService().getProfile();

// Access player data
String playerName = profile.getName();
int coins = profile.getWallet().getCoins();
boolean hasSword = profile.getInventory().contains("sword");

// Update player data
profile.getWallet().addCoins(100);
profile.getInventory().addItem("potion");
profile.getStatistics().incrementStatistic("enemiesKilled");

// Check progression
if (profile.getArsenal().contains("turret")) {
    // Player can place turrets
}

// Update level progress
profile.setCurrentLevel("level2");
```

## Visual Interface

The Profile system is accessible through the main game interface:

<img width="630" height="390" alt="Profile Interface" src="https://github.com/user-attachments/assets/288ea70d-157e-45ea-b723-354bf71a3a79" />

Accessed by pressing the profile icon from the main map screen (created in `HudDisplay`).

## Testing

The Profile system includes comprehensive unit testing through `ProfileTest` class, covering both default and parameterized constructor initialization, proper storage and retrieval of all component data, and setter method functionality. The tests verify that all progression systems (wallet, inventory, statistics, arsenal, skillset) are correctly initialized and accessible through the Profile interface, ensuring reliable data management across different game scenarios.