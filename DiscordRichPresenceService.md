# DiscordRichPresenceService

## Introduction

The DiscordRichPresenceService provides integration with Discord's Rich Presence API, allowing the game to display real-time status information to Discord users. This service enables players to share their current game state with friends on Discord. The service handles Discord SDK initialization, presence updates, and graceful shutdown, with comprehensive error handling and logging throughout the integration lifecycle.

## Key Components

- **DiscordRichPresenceService**: Main service class managing Discord SDK integration and presence updates
- **Core**: Discord SDK core instance handling the connection to Discord
- **ActivityManager**: Discord SDK component for managing rich presence activities
- **Activity**: Discord SDK object representing the current game state and metadata
- **CreateParams**: Configuration object for Discord SDK initialization with application ID and flags

## Implementation

The DiscordRichPresenceService follows a service-oriented architecture with dependency injection support for testing. The service uses the Discord Game SDK 4J library to interface with Discord's Rich Presence API. The implementation features dependency injection for Core and Activity creation, enabling easy mocking in unit tests. The service maintains an initialization state and provides comprehensive error handling for Discord API failures. The architecture includes callback-based presence updates with proper resource management using try-with-resources patterns. The service integrates with the game's service locator pattern and provides thread-safe operations for presence updates.

```mermaid
classDiagram
    class DiscordRichPresenceService {
        -Core core
        -ActivityManager activityManager
        -boolean isInitialized
        -long startTime
        -Supplier~CreateParams~ createParamsSupplier
        -Function~CreateParams,Core~ coreFactory
        -Supplier~Activity~ activitySupplier
        +initialize() void
        +setPresence(String) void
        +updateGamePresence(String,int) void
        +shutdown() void
        +isInitialized() boolean
        +runCallbacks() void
    }
    
    class Core {
        +activityManager() ActivityManager
        +runCallbacks() void
        +close() void
    }
    
    class ActivityManager {
        +updateActivity(Activity,Callback) void
    }
    
    class Activity {
        +setDetails(String) void
        +setState(String) void
        +assets() Assets
        +timestamps() Timestamps
    }
    
    class CreateParams {
        +setClientID(long) void
        +setFlags(long) void
    }
    
    DiscordRichPresenceService --> Core : manages
    DiscordRichPresenceService --> ActivityManager : uses
    DiscordRichPresenceService --> Activity : creates
    DiscordRichPresenceService --> CreateParams : uses for initialization
    Core --> ActivityManager : provides
    ActivityManager --> Activity : updates
```

## Usage

### Key Public Methods

**DiscordRichPresenceService.setPresence(String state)**
- Updates Discord presence with custom state information
- Sets game details, large image, and timestamp automatically
- Use when displaying general game status to Discord friends
- Example: `discordService.setPresence("In Main Menu")`

**DiscordRichPresenceService.updateGamePresence(String level, int wave)**
- Updates presence with specific game progress information
- Formats level and wave data into readable status
- Use during gameplay to show current progress
- Example: `discordService.updateGamePresence("Level 3", 5)`

## Testing

The DiscordRichPresenceService includes comprehensive unit testing with mocked Discord SDK dependencies. The test suite covers initialization success and failure scenarios, presence update operations, and proper resource cleanup. Integration testing validates the complete Discord connection lifecycle from initialization through presence updates to shutdown. Visual testing is performed by running the game with Discord running, where developers can observe real-time presence updates in Discord's user interface. The service includes extensive logging for debugging Discord API issues and connection problems. Error handling is tested for various failure scenarios including Discord not running, network connectivity issues, and invalid application IDs.
