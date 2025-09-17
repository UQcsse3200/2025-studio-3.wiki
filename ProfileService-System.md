# ProfileService System

## Introduction

The ProfileService system provides a centralized service-based interface for managing player profiles and save operations. It acts as a wrapper around the Persistence layer, offering a clean service-oriented API for profile creation, loading, saving, and management. The service maintains the current active profile state and provides methods for slot-based save management, making it easier for other systems to interact with player data.

## Key Components

* **`ProfileService` class**: Core service for profile management and save operations
* **`Persistence` integration**: Handles actual file I/O operations through the Persistence layer
* **`Savefile` integration**: Manages save file metadata and organization
* **`Profile` integration**: Maintains the current active profile state

## Implementation

The ProfileService follows a service-oriented architecture where it maintains the current profile state and provides a clean interface for all profile-related operations. It wraps the static Persistence methods with instance-based operations, tracks the active profile and current slot, and provides validation for slot-based operations. The service integrates with the ServiceLocator pattern for easy access throughout the game.

```mermaid
classDiagram
    class ProfileService {
        -Profile profile
        -boolean isActive
        -int currentSlot
        +ProfileService()
        +getProfile() Profile
        +getCurrentSlot() int
        +isActive() boolean
        +createProfile(profileName, slot) void
        +loadProfile(savefile) void
        +saveCurrentProfile() void
        +saveProfileToSlot(slot) void
        +getAllSaves() List~Savefile~
        +getSaveFromSlot(slot) Savefile
        +clear() void
        +isSlotEmpty(slot) boolean
        +getUsedSlotCount() int
    }
    
    class Persistence {
        +create(profileName, slot) Pair~Profile, Integer~
        +load(savefile) Pair~Profile, Integer~
        +save(slot, profile) void
        +fetch() List~Savefile~
    }
    
    class Savefile {
        +getName() String
        +getSlot() int
        +getDisplayName() String
        +getDisplayDate() String
    }
    
    class Profile {
        +getName() String
        +getWallet() Wallet
        +getInventory() Inventory
        +getStatistics() Statistics
    }
    
    ProfileService --> Persistence : uses
    ProfileService --> Savefile : manages
    ProfileService --> Profile : maintains
```

## Usage

### Key Public Methods

**`getProfile()`** - Gets the current active profile. Use this to access player data throughout the game.

**`isActive()`** - Checks if a profile is currently loaded. Use this to verify profile state before operations.

**`getCurrentSlot()`** - Gets the current slot number (1-3). Use this to track which slot is active.

**`createProfile(String profileName, int slot)`** - Creates a new profile and saves it to the specified slot. Use this when starting a new game.

**`loadProfile(Savefile savefile)`** - Loads a profile from a savefile. Use this to restore a previous game session.

**`saveCurrentProfile()`** - Saves the current profile to its current slot. Use this for regular save operations.

**`saveProfileToSlot(int slot)`** - Saves the current profile to a specific slot. Use this for save-as operations.

**`getAllSaves()`** - Gets all available savefiles organized by slot. Use this to populate save/load menus.

**`getSaveFromSlot(int slot)`** - Gets the savefile from a specific slot. Use this to check what's in a particular slot.

**`isSlotEmpty(int slot)`** - Checks if a slot is empty. Use this to determine if a slot is available for saving.

**`getUsedSlotCount()`** - Gets the number of used slots. Use this to display save statistics.

### Example Usage

```java
// Get ProfileService from ServiceLocator
ProfileService profileService = ServiceLocator.getProfileService();

// Create a new profile
profileService.createProfile("Player1", 1);
if (profileService.isActive()) {
    Profile profile = profileService.getProfile();
    System.out.println("Created profile: " + profile.getName());
}

// Load an existing save
List<Savefile> saves = profileService.getAllSaves();
Savefile save = saves.get(0); // Get first slot
if (save != null) {
    profileService.loadProfile(save);
    System.out.println("Loaded: " + save.getDisplayName());
}

// Save current profile
profileService.saveCurrentProfile();

// Save to different slot
if (profileService.isSlotEmpty(2)) {
    profileService.saveProfileToSlot(2);
}

// Check save status
int usedSlots = profileService.getUsedSlotCount();
System.out.println("Used slots: " + usedSlots + "/3");
```

## Service Integration

The ProfileService integrates with the ServiceLocator pattern and should be registered during game initialization:

```java
// Register the service
ServiceLocator.registerProfileService(new ProfileService());

// Access throughout the game
ProfileService profileService = ServiceLocator.getProfileService();
```

## Error Handling

The service includes proper error handling for common scenarios:

- **No profile loaded**: Throws `IllegalStateException` when trying to save without an active profile
- **Invalid slot numbers**: Throws `IllegalArgumentException` for slots outside the 1-3 range
- **File operations**: Handles file I/O errors through the Persistence layer

## Testing

The ProfileService system includes comprehensive unit testing through `ProfileServiceTest` class, covering profile creation and loading operations, save functionality across different slots, slot management and validation, and error handling for edge cases. The tests use mocking to isolate the service from file I/O operations and verify that all profile management operations work correctly with proper state tracking and validation.
