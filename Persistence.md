# Persistence

Persistence is a static utility class that enables a number of functions. These include:

* Saving profiles;
* Loading profiles;
* Fetching the names of savefiles; and
* Reading, writing and deleting savefiles.

### Functionality

By way of brief summary, saving and loading works by the game maintaining an active Profile for the user. The profile tracks the user's out of game progression, ie. wallet, statistics, achievements, inventory and skills. This will likely be extended later to track the user's progression with levels, and unlocked defenses.

Profiles are saved and loaded using the game engine's FileLoader. These are written to files in the format:
```
<savename>$<unixtimestamp>.json
```
There are a max of three of these files that can be stored, indicative of the three slots on the menus. These files have the class Savefile for instantiation when needing to be loaded and analysed.

### Methods

`fetch()`: used to obtain a list of savefiles\
`delete(savefile)`: used to delete a savefile\
`load(savefile)`: used to load a specific savefile into the current game's profile\
`load()`: used to create a new profile - also creates an autosave in the background\
`save()`: saves the current profile\
`profile()`: getter for the currently loaded profile, null if not loaded\
`getPath()` & `ensureDirectoryExists()`: helper methods for I/O

SaveFiles also have a number of methods that can be used for various purposes:

`getName()` & `getDate()`: getters for the savefile attributes\
`getDisplayName()` & `getDisplayDate()`: returns pretty versions of the attributes. Returns "autosave" for any UUID save files.
`createName()`: creates a UUID for the name of the savefile when not chosen by user.

### Implementation (UML Diagram)

<img width="854" height="650" alt="Persistence Class" src="https://github.com/user-attachments/assets/25bfce27-0fd0-4f0e-a40e-465a73791930" />

### Testing Plan

#### SaveFileTest.java
These tests verify the core functionality of the Savefile class, including object construction, serialization/deserialization from strings, and display formatting. They ensure proper handling of both UUID-based autosaves and regular named saves, while validating date formatting and string conversion operations.

**Test breakdown:**

- `testConstructor()`: Verifies that the constructor correctly stores the provided name and date values
- `testFromStringValid()`: Tests successful deserialization of a properly formatted string into a Savefile object
- `testToString()`: Validates that object serialization produces the expected string format with name and date separated by '$'
- `testGetDisplayNameWithUUID()`: Confirms that UUID-based names are displayed as "Autosave" instead of the raw UUID string
- `testGetDisplayNameWithRegularName()`: Ensures regular non-UUID names are displayed unchanged
- `testGetDisplayDate()`: Verifies that timestamp conversion produces a human-readable date format in the expected pattern

#### PersistenceTest.java 
These tests verify the Persistence class's ability to handle game save operations, including loading profiles from save files, saving current game state, and fetching available save files. They focus on proper file path construction, external storage interaction, and integration with the FileLoader utility.

**Test breakdown:**

- `testProfile()`: Verifies that the loaded profile is correctly stored and accessible via the profile() method after a load operation
- `testLoad()`: Tests that loading a savefile constructs the correct file path and properly retrieves the profile using FileLoader
- `testSave()`: Ensures that saving the current profile creates a properly formatted filename with timestamp and writes to external storage
- `testFetch()`: Validates that the system can retrieve and parse save file metadata from the external storage directory
