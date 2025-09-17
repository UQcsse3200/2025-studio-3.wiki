# Persistence System

## Introduction

The Persistence system provides a static utility class for managing game save files and profile data across sessions. It handles saving and loading player profiles, managing save file slots, and organizing save data with timestamps and slot information. The system maintains up to three save slots and uses a structured file format to ensure reliable data persistence and easy retrieval of player progression data.

## Key Components

* **`Persistence` class**: Static utility class for save file operations and profile management
* **`Savefile` class**: Data structure representing individual save files with metadata
* **`FileLoader` integration**: Handles actual file I/O operations for saving and loading

## Implementation

The Persistence system uses a static utility pattern with external file storage for save data. Save files are stored in a structured format with profile name, timestamp, and slot information. The system supports up to three save slots and uses regex parsing to validate and organize save files. All operations are performed through the FileLoader utility to ensure consistent file handling across the game.

```mermaid
classDiagram
    class Persistence {
        -String ROOT_DIR
        -String SAVE_FILE_PATTERN
        +load(savefile) Pair~Profile, Integer~
        +create(profileName, slot) Pair~Profile, Integer~
        +fetch() List~Savefile~
        +save(slot, profile) void
        -getPath(save) String
        -ensureDirectoryExists() void
        -parseSavefile(file) Savefile
    }
    
    class Savefile {
        -String name
        -Long date
        -int slot
        +Savefile(name, date, slot)
        +fromString(savefileString) Savefile
        +toString() String
        +getName() String
        +getDate() Long
        +getSlot() int
        +getDisplayName() String
        +getDisplayDate() String
        +createName() String
    }
    
    class FileLoader {
        +readClass(class, path, location) T
        +writeClass(object, path, location) void
    }
    
    class Profile {
        +getName() String
        +getWallet() Wallet
        +getInventory() Inventory
        +getStatistics() Statistics
    }
    
    Persistence --> FileLoader : uses
    Persistence --> Savefile : manages
    Persistence --> Profile : loads/saves
```

## Usage

### Key Public Methods

**`load(Savefile savefile)`** - Loads a profile from a specific savefile. Use this to restore a player's progress from a previous session.

**`create(String profileName, int slot)`** - Creates a new profile with the specified name and saves it to the given slot. Use this when starting a new game.

**`fetch()`** - Retrieves all available savefiles organized by slot. Use this to display the save/load menu with available saves.

**`save(int slot, Profile profile)`** - Saves a profile to a specific slot. Use this to persist the current game state.

### Savefile Methods

**`getName()`** - Gets the raw name of the savefile. Use this for internal operations.

**`getDisplayName()`** - Gets the display name (shows "Autosave" for UUID-based names). Use this for UI display.

**`getDate()`** - Gets the timestamp of the savefile. Use this for sorting by date.

**`getDisplayDate()`** - Gets a formatted date string. Use this for UI display.

**`getSlot()`** - Gets the slot number (1-3). Use this to organize saves by slot.

**`createName()`** - Creates a unique UUID name. Use this for autosave functionality.

### Example Usage

```java
// Create a new profile
Pair<Profile, Integer> result = Persistence.create("Player1", 1);
Profile newProfile = result.getKey();
int slot = result.getValue();

// Load an existing save
Savefile savefile = new Savefile("Player1", 1234567890L, 1);
Pair<Profile, Integer> loaded = Persistence.load(savefile);
Profile loadedProfile = loaded.getKey();

// Get all available saves
List<Savefile> saves = Persistence.fetch();
for (int i = 0; i < saves.size(); i++) {
    Savefile save = saves.get(i);
    if (save != null) {
        System.out.println("Slot " + (i+1) + ": " + save.getDisplayName());
    }
}

// Save current profile
Persistence.save(1, currentProfile);
```

## File Format

Save files are stored in the format: `<profilename>$<unixtimestamp>$<slot>.json`

Example: `Player1$1703123456789$1.json`

This format allows for:
- Easy identification of save files
- Chronological sorting by timestamp
- Slot-based organization
- Automatic cleanup of old saves in the same slot

## Testing

The Persistence system includes comprehensive unit testing through `PersistenceTest` and `SavefileTest` classes. The tests cover profile loading and saving operations, savefile parsing and validation, display formatting for both UUID and regular names, and error handling for invalid file formats. The testing ensures reliable save/load functionality and proper handling of edge cases like missing files and corrupted data.
