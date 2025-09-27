# Settings

## Introduction

The Settings system provides comprehensive user configuration management for the game, handling display settings, audio controls, input keybinds, and gameplay preferences. It features persistent storage, cross-platform compatibility, and real-time application of settings changes. The system automatically loads saved settings on startup and provides fallback defaults for new users.

## Key Components

- **Settings**: Core data model containing all user preferences including display modes, audio volumes, keybinds, and gameplay settings
- **DeserializedSettings**: Serialization wrapper class for JSON persistence, handling the conversion between Settings objects and JSON format
- **SettingsService**: Service layer managing settings lifecycle, providing high-level operations for changing settings and applying them to the game engine
- **FileLoader**: Utility for reading/writing settings to external JSON files with proper error handling
- **EnvironmentUtils**: Platform-specific utilities for display mode detection and resolution management

## Implementation

The Settings system follows a layered architecture with clear separation of concerns. The `Settings` class serves as the core data model with comprehensive getter/setter methods and validation logic. The `DeserializedSettings` class handles serialization concerns, providing a clean interface for JSON persistence. The `SettingsService` acts as the facade, orchestrating settings operations and managing the integration with LibGDX's graphics and input systems. The system uses dependency injection through the service locator pattern, making it accessible throughout the game. Settings are automatically saved to external storage and loaded on application startup, with robust error handling for corrupted or missing settings files.

```mermaid
classDiagram
    class Settings {
        -Monitor[] availableMonitors
        -Mode currentMode
        -Pair~Integer,Integer~ currentResolution
        -float musicVolume
        -float soundVolume
        -int pauseButton
        -Difficulty difficulty
        +getSoundVolume() float
        +setSoundVolume(float) void
        +getCurrentMode() Mode
        +setCurrentMode(Mode) void
    }
    
    class DeserializedSettings {
        -float musicVolume
        -float soundVolume
        -int pauseButton
        -int windowedResolutionWidth
        +getMusicVolume() float
        +setMusicVolume(float) void
        +getWindowedResolution() Pair
    }
    
    class SettingsService {
        -Settings settings
        -String PATH
        +getSettings() Settings
        +changeDisplayMode(Mode) void
        +changeAudioSettings(float,float,float,float) void
        +saveSettings() void
    }
    
    class FileLoader {
        +readClass(Class, String, Location) T
        +writeClass(Object, String, Location) void
    }
    
    SettingsService --> Settings : manages
    SettingsService --> DeserializedSettings : serializes to/from
    SettingsService --> FileLoader : uses for persistence
    DeserializedSettings --> Settings : converts from/to
```

## Usage

### Key Public Methods

**SettingsService.getSoundVolume()**
- Returns the current sound effects volume with master volume applied (0.0 to 1.0)
- Use for audio system volume calculations with proper scaling
- Example: `float volume = settingsService.getSoundVolume()`

**SettingsService.getMusicVolume()**
- Returns the current music volume with master volume applied (0.0 to 1.0)
- Use for background music volume calculations
- Example: `float volume = settingsService.getMusicVolume()`

**SettingsService.getVoiceVolume()**
- Returns the current voice volume with master volume applied (0.0 to 1.0)
- Use for voice/dialogue volume calculations
- Example: `float volume = settingsService.getVoiceVolume()`

**SettingsService.getSettings().getCurrentUIScale()**
- Returns the current UI scale setting (SMALL, MEDIUM, LARGE)
- Use when determining UI element sizing and scaling
- Example: `UIScale scale = settingsService.getSettings().getCurrentUIScale()`

**SettingsService.getSettings().getDifficulty()**
- Returns the current game difficulty (EASY, NORMAL, HARD)
- Use for gameplay balancing and enemy scaling
- Example: `Difficulty diff = settingsService.getSettings().getDifficulty()`

**SettingsService.getSettings().getQuality()**
- Returns the current graphics quality setting (LOW, HIGH)
- Use for determining rendering quality and performance settings
- Example: `Quality quality = settingsService.getSettings().getQuality()`

**SettingsService.getSettings().getPauseButton()**
- Returns the key code for the pause button
- Use for input handling and pause functionality
- Example: `int pauseKey = settingsService.getSettings().getPauseButton()`

**SettingsService.getSettings().getInteractionButton()**
- Returns the key code for the interaction button
- Use for player interaction with objects and NPCs
- Example: `int interactKey = settingsService.getSettings().getInteractionButton()`

**SettingsService.getSettings().getUpButton()**
- Returns the key code for the up movement button
- Use for player movement input handling
- Example: `int upKey = settingsService.getSettings().getUpButton()`

**SettingsService.getSettings().getDownButton()**
- Returns the key code for the down movement button
- Use for player movement input handling
- Example: `int downKey = settingsService.getSettings().getDownButton()`

**SettingsService.getSettings().getLeftButton()**
- Returns the key code for the left movement button
- Use for player movement input handling
- Example: `int leftKey = settingsService.getSettings().getLeftButton()`

**SettingsService.getSettings().getRightButton()**
- Returns the key code for the right movement button
- Use for player movement input handling
- Example: `int rightKey = settingsService.getSettings().getRightButton()`

## Testing

The Settings system includes comprehensive unit testing covering all major functionality. The `SettingsTest` class tests the core Settings model with mocked LibGDX dependencies, validating getter/setter methods, resolution calculations, and enum handling. The `SettingsServiceTest` class provides extensive integration testing with 20+ test cases covering display mode changes, audio settings validation, keybind updates, and file persistence operations. The `DeserializedSettingsTest` class ensures proper serialization/deserialization functionality. Visual testing is performed by running the game and accessing the settings screen through the main menu, where users can interact with all settings controls and observe real-time changes to display modes, audio levels, and input responsiveness. Integration testing validates the complete settings lifecycle from UI interaction through persistence and reload on application restart.
