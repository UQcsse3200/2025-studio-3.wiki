# Statistics & Achievements

## Introduction

The Statistics & Achievements system is a comprehensive tracking and achievement management system that monitors player progress throughout the game. It maintains cumulative data such as enemies killed, shots fired, levels completed, coins collected, and skill points earned. The system automatically unlocks achievements when players reach specific milestones and integrates with the game's progression systems to reward players with skill points and display achievement notifications.

## Key Components

* **`Statistics` class**: Core data management for storing and updating player statistics with automatic achievement checking
* **`StatisticsDisplay` class**: UI component that renders a formatted table of player statistics on screen
* **`StatisticsScreen` class**: Game screen containing the statistics display with navigation controls
* **Achievement integration**: Automatic achievement unlocking based on statistic thresholds
* **Profile integration**: Statistics are linked to player profiles for persistence across sessions
* **Dialog service integration**: Achievement popup notifications when milestones are reached

## Implementation

The Statistics system follows a modular architecture where the core `Statistics` class manages data persistence and achievement logic, while UI components handle presentation. The system integrates with the game's service locator pattern to access configuration services for achievement definitions and dialog services for notifications. Statistics are automatically initialized with default values and can be updated through various methods that trigger achievement checks. The system uses a HashMap for efficient statistic storage and an ArrayList for tracking unlocked achievements.

```mermaid
classDiagram
    class Statistics {
        -Map~String, Integer~ stats
        -List~String~ achievements
        +Statistics()
        +Statistics(stats, achievements)
        +getStatistic(key) int
        +getAllStatistics() Map
        +setStatistic(key, value) void
        +incrementStatistic(key, amount) void
        +isAchievementUnlocked(key) boolean
        -checkAchievements(key, value) void
        -unlockAchievement(key, config) void
    }
    
    class StatisticsDisplay {
        -GdxGame game
        -Table rootTable
        +StatisticsDisplay(game)
        +create() void
        -addActors() void
        -makeStatisticsTable() Table
    }
    
    class StatisticsScreen {
        -GdxGame game
        +StatisticsScreen(game)
        +create() void
        -createUI() void
    }
    
    class ConfigService {
        +getAchievementConfigs() Map
    }
    
    class DialogService {
        +achievement(name, desc, points, tier) void
    }
    
    class Profile {
        +getStatistics() Statistics
    }
    
    Statistics --> ConfigService : uses
    Statistics --> DialogService : uses
    Statistics --> Profile : belongs to
    StatisticsDisplay --> Statistics : displays
    StatisticsScreen --> StatisticsDisplay : contains
```

## Usage

### Key Public Methods

**`getStatistic(String key)`** - Retrieves the current value of a specific statistic. Use this to display current progress or check milestone thresholds.

**`setStatistic(String key, int newValue)`** - Sets a statistic to a specific value and triggers achievement checks. Use this when you know the exact value to set.

**`incrementStatistic(String key, int amount)`** - Increases a statistic by a specified amount and triggers achievement checks. Use this for cumulative updates like adding coins or counting kills.

**`incrementStatistic(String key)`** - Increments a statistic by 1. Use this for simple counting operations.

**`getAllStatistics()`** - Returns a copy of all current statistics. Use this for displaying complete statistics tables or saving game state.

**`isAchievementUnlocked(String achievementKey)`** - Checks if a specific achievement has been unlocked. Use this to conditionally display achievement-related UI elements.

**`getUnlockedAchievements()`** - Returns a list of all unlocked achievement keys. Use this to display the player's achievement progress.

### Example Usage

```java
// Get player statistics
Statistics stats = ServiceLocator.getProfileService().getProfile().getStatistics();

// Track enemy kills
stats.incrementStatistic("enemiesKilled");

// Track coins collected
stats.incrementStatistic("coinsCollected", 50);

// Check achievement status
if (stats.isAchievementUnlocked("firstKill")) {
    // Show special UI for first kill achievement
}

// Display all statistics
Map<String, Integer> allStats = stats.getAllStatistics();
```

## Testing

The Statistics system includes comprehensive unit testing through `StatisticsTest` class, covering constructor initialization, statistic updates, achievement unlocking logic, and edge cases like null inputs and negative values. Visual testing was conducted to verify the `StatisticsScreen` displays correctly with proper layout and navigation. Integration testing involved running the complete game flow to ensure statistics update properly during gameplay and that achievement notifications appear correctly when milestones are reached. The test suite validates both the core functionality and the user interface components, ensuring reliable operation across different game scenarios.