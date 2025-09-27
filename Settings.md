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

**SettingsService.getSettings()**
- Returns the current Settings object
- Use when you need to read current configuration values
- Example: `float volume = settingsService.getSettings().getSoundVolume()`

**SettingsService.changeDisplayMode(Settings.Mode mode)**
- Changes between windowed, fullscreen, and borderless modes
- Automatically applies changes to LibGDX graphics system
- Use when user selects a different display preference

**SettingsService.changeAudioSettings(float music, float sound, float voice, float master)**
- Updates all audio volume levels with validation
- Automatically applies master volume scaling
- Use when user adjusts audio sliders in settings UI

**SettingsService.changeKeybinds(int pause, int skip, int interaction, int up, int down, int left, int right)**
- Updates all input key mappings
- Use when user rebinds controls in settings menu

**SettingsService.saveSettings()**
- Persists current settings to external JSON file
- Automatically called after settings changes
- Use to ensure settings are saved before application exit

## Testing

The Settings system includes comprehensive unit testing covering all major functionality. The `SettingsTest` class tests the core Settings model with mocked LibGDX dependencies, validating getter/setter methods, resolution calculations, and enum handling. The `SettingsServiceTest` class provides extensive integration testing with 20+ test cases covering display mode changes, audio settings validation, keybind updates, and file persistence operations. The `DeserializedSettingsTest` class ensures proper serialization/deserialization functionality. Visual testing is performed by running the game and accessing the settings screen through the main menu, where users can interact with all settings controls and observe real-time changes to display modes, audio levels, and input responsiveness. Integration testing validates the complete settings lifecycle from UI interaction through persistence and reload on application restart.
