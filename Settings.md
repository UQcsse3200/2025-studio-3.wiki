# Settings

## Introduction

The Settings system provides comprehensive user configuration management for the game, handling display settings, audio controls, input keybinds, and gameplay preferences. It features persistent storage, cross-platform compatibility, and real-time application of settings changes. The system automatically loads saved settings on startup and provides fallback defaults for new users.

## Key Components

- **Settings**: Core data model containing all user preferences including display modes, audio volumes, keybinds, UI scale, and gameplay settings
- **DeserializedSettings**: Serialization wrapper class for JSON persistence, handling the conversion between Settings objects and JSON format
- **SettingsService**: Service layer managing settings lifecycle, providing high-level operations for changing settings and applying them to the game engine
- **FileLoader**: Utility for reading/writing settings to external JSON files with proper error handling
- **EnvironmentUtils**: Platform-specific utilities for display mode detection and resolution management

Visual Components:
- **SettingsScreen**: game screen that serves as container for all settings-related UI components and manages the overall settings interface
- **SettingsMenu**: primary settings menu component that displays navigation buttons for accessing different settings categories and handles transitioning between them
- **DisplaySettingsMenu**: UI component that, when displayed, allows users to configure display-related options
- **GameSettingsMenu**: UI component that, when displayed, allows users to configure game-specific settings such as keybinds
- **AudioSettingsMenu**: UI component that, when displayed, allows users to control volumes for different types of audio

## Implementation

The Settings system follows a layered architecture with clear separation of concerns. The `Settings` class serves as the core data model with comprehensive getter/setter methods and validation logic. The `DeserializedSettings` class handles serialization concerns, providing a clean interface for JSON persistence. The `SettingsService` acts as the facade, orchestrating settings operations and managing the integration with LibGDX's graphics and input systems. The system uses dependency injection through the service locator pattern, making it accessible throughout the game. Settings are automatically saved to external storage and loaded on application startup, with robust error handling for corrupted or missing settings files.

Settings are accessible on the Main Menu as well as within the game (World Map). The various display menu components allow the user to view and edit the Settings. In particular, users can set up their own keybinds to use in the game. Keybinds are displayed as images of keys which are clickable and update according to user input of a key press. When a user clicks on the key, it will show a blank key until they input a keybind or click into a different keybind field. Only certain keys are allowed, and error dialog popups will display if a user attempts to set a key that is not allowed or is already mapped to another button. Another important setting is UI scale, which allows users to customise the size of buttons/components displayed across the game in a uniform manner (see also [UI](UI)).

```mermaid
classDiagram
    %% Core Settings Class
    class Settings {
        -Logger logger$
        -List~Pair~ RESOLUTIONS$
        -ArrayList~Integer~ ALLOWED_KEYS$
        -Monitor[] availableMonitors
        -Monitor currentMonitor
        -EnumMap~Mode String~ availableModes
        -Mode currentMode
        -List~Pair~ availableResolutions
        -Pair~Integer Integer~ currentResolution
        -Pair~Integer Integer~ windowedResolution
        -boolean vsync
        -int refreshRate
        -int fps
        -UIScale currentUIScale
        -Quality quality
        -Difficulty difficulty
        -int pauseButton
        -int skipButton
        -int interactionButton
        -int upButton
        -int downButton
        -int leftButton
        -int rightButton
        -int zoomInButton
        -int zoomOutButton
        -float musicVolume
        -float soundVolume
        -float voiceVolume
        -float masterVolume
        +Settings()
        +Settings(DeserializedSettings)
        +getSoundVolume() float
        +getVoiceVolume() float
        +getMusicVolume() float
        +getMasterVolume() float
        +getDifficulty() Difficulty
        +getPauseButton() int
        +getSkipButton() int
        +getInteractionButton() int
        +getUpButton() int
        +getDownButton() int
        +getLeftButton() int
        +getRightButton() int
        +getZoomInButton() int
        +getZoomOutButton() int
        +getAvailableResolutions() List
        +getCurrentResolution() Pair
        +getRefreshRate() int
        +getFps() int
        +isVsync() boolean
        +getCurrentUIScale() UIScale
        +getQuality() Quality
        +getAvailableModes() Map
        +getAvailableMonitors() Monitor[]
        +getCurrentMonitor() Monitor
        +getCurrentMode() Mode
        +getAllowedKeys() ArrayList
        +setSoundVolume(float) void
        +setVoiceVolume(float) void
        +setMusicVolume(float) void
        +setMasterVolume(float) void
        +setDifficulty(Difficulty) void
        +setPauseButton(int) void
        +setSkipButton(int) void
        +setInteractionButton(int) void
        +setUpButton(int) void
        +setDownButton(int) void
        +setLeftButton(int) void
        +setRightButton(int) void
        +setZoomInButton(int) void
        +setZoomOutButton(int) void
        +resetKeyBinds() void
        +checkButtonSettings() void
        +getWindowedResolution() Pair
        +setWindowedResolution(Pair) void
        +setCurrentResolution(Pair) void
        +setRefreshRate(int) void
        +setFps(int) void
        +setVsync(boolean) void
        +setCurrentUIScale(UIScale) void
        +setQuality(Quality) void
        +setCurrentMode(Mode) void
        +setCurrentMonitor(Monitor) void
        +setAvailableResolutions() void
        +toString() String
    }

    %% Enums
    class Mode {
        <<enumeration>>
        WINDOWED
        FULLSCREEN
        BORDERLESS
    }

    class Difficulty {
        <<enumeration>>
        EASY
        NORMAL
        HARD
    }

    class Quality {
        <<enumeration>>
        LOW
        HIGH
    }

    class UIScale {
        <<enumeration>>
        SMALL
        MEDIUM
        LARGE
    }

    %% Service Layer
    class SettingsService {
        -Logger logger$
        -Settings settings
        -String PATH$
        -float gameplaySpeedScale
        +SettingsService()
        +getSettings() Settings
        +getGameplaySpeedScale() float
        +setGameplaySpeedScale(float) void
        +changeDisplayMode(Mode) void
        +changeDisplaySettings(int, boolean, UIScale, Quality) void
        +switchMonitor(Monitor) void
        +switchResolution(Pair) void
        +changeAudioSettings(float, float, float, float) void
        +changeKeybinds(int, int, int, int, int, int, int, int, int) void
        +resetKeyBinds() void
        +getSoundVolume() float
        +getVoiceVolume() float
        +getMusicVolume() float
        +saveSettings() void
    }

    %% Persistence Layer
    class DeserializedSettings {
        -float musicVolume
        -float soundVolume
        -float voiceVolume
        -float masterVolume
        -Difficulty difficulty
        -int pauseButton
        -int skipButton
        -int interactionButton
        -int upButton
        -int downButton
        -int leftButton
        -int rightButton
        -int zoomInButton
        -int zoomOutButton
        -UIScale currentUIScale
        -Quality quality
        -Mode currentMode
        -int fps
        -boolean vsync
        -int windowedResolutionWidth
        -int windowedResolutionHeight
        +DeserializedSettings()
        +DeserializedSettings(Settings)
        +getMusicVolume() float
        +getSoundVolume() float
        +getVoiceVolume() float
        +getMasterVolume() float
        +getDifficulty() Difficulty
        +getPauseButton() int
        +getSkipButton() int
        +getInteractionButton() int
        +getUpButton() int
        +getDownButton() int
        +getLeftButton() int
        +getRightButton() int
        +getZoomInButton() int
        +getZoomOutButton() int
        +getCurrentUIScale() UIScale
        +getQuality() Quality
        +getCurrentMode() Mode
        +getFps() int
        +isVsync() boolean
        +getWindowedResolution() Pair
        +setMusicVolume(float) void
        +setSoundVolume(float) void
        +setVoiceVolume(float) void
        +setMasterVolume(float) void
        +setDifficulty(Difficulty) void
        +setPauseButton(int) void
        +setSkipButton(int) void
        +setInteractionButton(int) void
        +setUpButton(int) void
        +setDownButton(int) void
        +setLeftButton(int) void
        +setRightButton(int) void
        +setZoomInButton(int) void
        +setZoomOutButton(int) void
        +setCurrentUIScale(UIScale) void
        +setQuality(Quality) void
        +setCurrentMode(Mode) void
        +setFps(int) void
        +setVsync(boolean) void
        +setWindowedResolution(Pair) void
    }

    %% UI Components Base
    class UIComponent {
        <<abstract>>
        +create() void
        +dispose() void
        +getLayer() int
        +getZIndex() float
        +resize() void
    }

    class SettingsScreen {
        +SettingsScreen(GdxGame)
        #constructEntity(Stage) Entity
    }

    class SettingsMenu {
        -GdxGame game
        -Table rootTable
        -TextButton exitBtn
        -Logger logger
        +SettingsMenu(GdxGame)
        +create() void
        -addActors() void
        -makeCloseBtn() void
        -exitMenu() void
        -showMenu() void
        -hideMenu() void
        -rebuild() void
        +dispose() void
    }

    class AudioSettingsMenu {
        -Table rootTable
        -Table bottomRow
        -Slider masterVolumeSlider
        -Slider musicVolumeSlider
        -Slider soundVolumeSlider
        -Slider voiceVolumeSlider
        +AudioSettingsMenu()
        +create() void
        -addActors() void
        -applyChanges() void
        -showMenu() void
        -hideMenu() void
        +dispose() void
    }

    class DisplaySettingsMenu {
        -Table rootTable
        -Table bottomRow
        -int previousFps
        -SelectBox~String~ displayModeSelect
        -SelectBox~String~ resolutionSelect
        -Label resolutionLabel
        -TextField fpsText
        -CheckBox vsyncCheck
        -SelectBox~String~ uiScaleSelect
        -SelectBox~String~ qualitySelect
        -boolean displayModeChanged
        +DisplaySettingsMenu()
        +create() void
        -addActors() void
        -applyDisplayModeChange(String) void
        -applyResolutionChange() void
        -applyChanges() void
        -parseOrNull(String) Integer
        -showMenu() void
        -hideMenu() void
        +dispose() void
    }

    class GameSettingsMenu {
        -Table rootTable
        -Table bottomRow
        -SelectBox~String~ difficultySelect
        -Map~String Integer~ keybinds
        -Map~String Image~ keyImages
        +GameSettingsMenu()
        +create() void
        -addActors() void
        -setupKeybindTextField(TextField) void
        -makeKeyImageStack(TextField, int) Stack
        -setKeyImage(Image, int) void
        -applyChanges() void
        -resetKeyBinds() void
        -showMenu() void
        -hideMenu() void
        +dispose() void
    }

    %% File I/O Layer
    class FileLoader {
        <<utility>>
        -Logger logger$
        -Json json$
        +readClass(Class~T~, String)$ T
        +readClass(Class~T~, String, Location)$ T
        +readClass(Class~T~, FileHandle)$ T
        +writeClass(Object, String)$ void
        +writeClass(Object, String, Location)$ void
        -getFileHandle(String, Location)$ FileHandle
    }


    %% Relationships
    Settings *-- Mode
    Settings *-- Difficulty
    Settings *-- Quality
    Settings *-- UIScale
    
    SettingsService --> Settings : manages
    SettingsService ..> DeserializedSettings : uses for serialization
    SettingsService ..> FileLoader : loads/saves via
    FileLoader ..> DeserializedSettings : reads/writes
    
    Settings ..> DeserializedSettings : creates from
    DeserializedSettings ..> Settings : serializes
    
    SettingsScreen --> SettingsMenu : creates
    SettingsMenu *-- AudioSettingsMenu : contains
    SettingsMenu *-- DisplaySettingsMenu : contains
    SettingsMenu *-- GameSettingsMenu : contains
    
    UIComponent <|-- SettingsMenu
    UIComponent <|-- AudioSettingsMenu
    UIComponent <|-- DisplaySettingsMenu
    UIComponent <|-- GameSettingsMenu
    
    AudioSettingsMenu ..> SettingsService : uses
    DisplaySettingsMenu ..> SettingsService : uses
    GameSettingsMenu ..> SettingsService : uses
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

**SettingsService.getSettings().getZoomInButton()**
- Returns the key code for the zoom in button
- Use for input handling and zoom in function on WorldMap
- Example: `int zoomInButton = settingsService.getSettings().getZoomInButton()`

**SettingsService.getSettings().getZoomOutButton()**
- Returns the key code for the zoom out button
- Use for input handling and zoom out function on WorldMap
- Example: `int zoomOutButton = settingsService.getSettings().getZoomOutButton()`

**SettingsService.getSettings().resetKeyBinds()**
- Resets all set keybinds to default values
- Example: `settingsService.resetKeyBinds()`

## Testing

The Settings system includes comprehensive unit testing covering all major functionality. The `SettingsTest` class tests the core Settings model with mocked LibGDX dependencies, validating getter/setter methods, resolution calculations, and enum handling. The `SettingsServiceTest` class provides extensive integration testing with 20+ test cases covering display mode changes, audio settings validation, keybind updates, and file persistence operations. The `DeserializedSettingsTest` class ensures proper serialization/deserialization functionality. Visual testing is performed by running the game and accessing the settings screen through the main menu, where users can interact with all settings controls and observe real-time changes to display modes, audio levels, and input responsiveness. Integration testing validates the complete settings lifecycle from UI interaction through persistence and reload on application restart.

Significant visual testing was conducted, particularly for UI elements and ensuring ability to interact with the Settings correctly. For example, checking display mode and UI scales change immediately (upon selection or clicking Apply). Further, various visual testing was conducted by opening Settings, changing different settings, then exiting and re-entering to check the new settings were displayed. Keybinds in particular were extensively visually tested to ensure the key images displayed in a cohesive and accurate way, and that all previous functionality/behaviour when the keybinds were displayed as TextFields was preserved. Logger testing was also used for keybind testing, by reviewing the loggers in terminal upon different actions being done in game. For example, checking the correct if-statements were entered when a user inputs a new keybind, by looking at the logger displayed (conflict/not conflict). This was also done for bug testing. A progression of fixing bugs (keybinds allowing blanks if click away with entering, keybinds giving error if set button to same keybind as previous, keybinds staying blank when exiting Game Settings and re-entering) are shown below as to some of the visual testing conducted:

![setting](https://github.com/user-attachments/assets/0943406b-c7fc-4ee5-9e31-47871bbaef61)
![settings 2 2](https://github.com/user-attachments/assets/7f02c4b5-18e3-41d5-bb9f-13e2f86cad29)

An example of subsequent visual testing for the introduction of the key assets instead of text fields is shown visually below:
![settings 3](https://github.com/user-attachments/assets/c513c7b3-d880-4288-8331-6abc02161025)