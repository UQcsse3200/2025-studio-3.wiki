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
`load(savefile)`: used to load a specific savefile into the current game's profile\
`load()`: used to create a new profile - also creates an autosave in the background\
`save()`: saves the current profile

### Implementation (UML Diagram)

<img width="854" height="650" alt="Persistence Class" src="https://github.com/user-attachments/assets/25bfce27-0fd0-4f0e-a40e-465a73791930" />

### Testing Plan
