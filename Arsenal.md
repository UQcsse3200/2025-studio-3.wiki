# Arsenal

## Introduction

The Arsenal system manages the player's collection of unlocked defence structures throughout the game. It provides a simple container for storing defence keys, allowing players to unlock and access various defensive structures for use in gameplay. The system tracks which defences are available to the player and provides methods to check availability before placement.

## Key Components

* **`Arsenal` class**: Core data management for storing and retrieving unlocked defence structures

## Implementation

The Arsenal system uses a simple ArrayList-based architecture for storing defence keys, providing efficient add/remove operations and easy iteration. The system follows a similar pattern to the Inventory system but is specifically designed for defence structures. It allows players to unlock new defences and check their availability before attempting to place them in the game world.

```mermaid
classDiagram
    class Arsenal {
        -List~String~ defences
        +Arsenal()
        +unlockDefence(defenceKey) void
        +lockDefence(defenceKey) void
        +getKeys() List~String~
        +contains(defenceKey) boolean
    }
    
    class Profile {
        +getArsenal() Arsenal
    }
    
    Arsenal --> Profile : belongs to
```

## Usage

### Key Private Constants
**ALL_DEFENCES** - A map containing all potential defense keys coupled with their associated level. This level is defined as the first level on which the defense entity is playable. For example, if an entity is unlocked after the completion of level 1, their associated level is level 2.

**ALL_GENERATORS** - The same as above except for generators.
_Please note:_ Any new defense entities must be added to these constants in order to be unlockable. 

### Key Public Methods

**`unlockDefence(String defenceKey)`** - Unlocks a defence structure for the player. Use this when a player completes an achievement or reaches a milestone that grants access to new defences.

**`lockDefence(String defenceKey)`** - Removes a defence from the arsenal. Use this for special game mechanics that might temporarily restrict access to certain defences.

**`contains(String defenceKey)`** - Checks if the arsenal contains a specific defence. Use this to verify if a player can place a particular defence structure before allowing placement.

**`getKeys()`** - Returns a list of all unlocked defence keys. Use this to display available defences in the UI or iterate through all unlocked defences.

### Example Usage

```java
// Get player arsenal
Arsenal arsenal = ServiceLocator.getProfileService().getProfile().getArsenal();

// Unlock defences when earned
arsenal.unlockDefence("turret");
arsenal.unlockDefence("wall");

// Check if player can place a defence
if (arsenal.contains("cannon")) {
    // Allow player to place cannon
}

// Display available defences
List<String> defences = arsenal.getKeys();
for (String defence : defences) {
    System.out.println("Available defence: " + defence);
}
```

## Testing

The Arsenal system includes comprehensive unit testing through `ArsenalTest` class, covering basic operations like unlocking and locking defences, edge cases such as handling non-existent defences and empty arsenals, duplicate defence management, and proper order maintenance. The tests verify that the ArrayList-based implementation handles all scenarios correctly, including null key handling and large-scale operations. The testing ensures reliable defence management throughout the game.
