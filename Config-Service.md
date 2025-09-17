# Config Service

## Introduction

The Config Service centralizes the management of game configuration data, solving issues around config loading, file management, and cross-system data access. It loads all configuration files at registration and provides a unified interface for accessing item, defence, enemy, and achievement configurations throughout the game. The service is designed to be extensible and can defer loading of non-crucial configs if needed.

## Key Components

* **`ConfigService` class**: Core service for loading and managing all game configurations
* **Base Config classes**: `BaseItemConfig`, `BaseDefenceConfig`, `BaseEntityConfig`, `BaseAchievementConfig` for structured data
* **Deserialized Config wrappers**: Helper classes for JSON deserialization with FileLoader
* **FileLoader integration**: Handles loading configuration data from JSON files

## Implementation

The Config Service follows a centralized architecture where all configuration data is loaded at service registration and stored in HashMap collections for efficient access. The service uses the FileLoader with deserialized wrapper classes to handle JSON parsing, providing a clean separation between data loading and business logic. Each config type has its own dedicated methods for retrieval, supporting both individual item access and bulk operations. An example of an integration, with Items, is shown below.

```mermaid
classDiagram
    class ConfigService {
        -Map~String, BaseDefenceConfig~ defenceConfigs
        -Map~String, BaseEntityConfig~ enemyConfigs
        -Map~String, BaseItemConfig~ itemConfigs
        -Map~String, BaseAchievementConfig~ achievementConfigs
        +ConfigService()
        +loadItemConfigs(filename) Map
        +loadDefenceConfigs(filename) Map
        +loadEnemyConfigs(filename) Map
        +loadAchievementConfigs(filename) Map
        +getItemConfig(key) BaseItemConfig
        +getDefenceConfig(key) BaseDefenceConfig
        +getEnemyConfig(key) BaseEntityConfig
        +getAchievementConfig(key) BaseAchievementConfig
        +getItemConfigs() BaseItemConfig[]
        +getDefenceConfigs() BaseDefenceConfig[]
        +getEnemyConfigs() BaseEntityConfig[]
        +getAchievementConfigs() Map
    }
    
    class BaseItemConfig {
        -String name
        -String description
        -String eventName
        -int cost
        +getName() String
        +getDescription() String
        +getEventName() String
        +getCost() int
    }
    
    class DeserializedItemConfig {
        -HashMap~String, BaseItemConfig~ config
        +setConfig(config) void
        +getConfig() Map
    }
    
    class FileLoader {
        +readClass(class, filename) T
    }
    
    ConfigService --> FileLoader : uses
    ConfigService --> BaseItemConfig : manages
    DeserializedItemConfig --> BaseItemConfig : wraps
```

## Usage

### Key Public Methods

**`getItemConfig(String key)`** - Retrieves a specific item configuration by key. Use this to get detailed item information for display or gameplay logic.

**`getDefenceConfig(String key)`** - Retrieves a specific defence configuration by key. Use this to get defence properties for placement and behavior.

**`getEnemyConfig(String key)`** - Retrieves a specific enemy configuration by key. Use this to spawn enemies with correct properties.

**`getAchievementConfig(String key)`** - Retrieves a specific achievement configuration by key. Use this for achievement system integration.

**`getItemConfigs()`** - Returns all item configurations as an array. Use this to iterate through all available items.

**`getDefenceConfigs()`** - Returns all defence configurations as an array. Use this to display available defences.

**`getEnemyConfigs()`** - Returns all enemy configurations as an array. Use this for enemy spawning systems.

**`getAchievementConfigs()`** - Returns all achievement configurations as a map. Use this for achievement tracking and validation.

### Example Usage

```java
// Get ConfigService from ServiceLocator
ConfigService configService = ServiceLocator.getConfigService();

// Get specific item configuration
BaseItemConfig swordConfig = configService.getItemConfig("sword");
if (swordConfig != null) {
    System.out.println("Sword cost: " + swordConfig.getCost());
}

// Get all available items
BaseItemConfig[] allItems = configService.getItemConfigs();
for (BaseItemConfig item : allItems) {
    System.out.println("Item: " + item.getName());
}

// Check if defence is available
BaseDefenceConfig turretConfig = configService.getDefenceConfig("turret");
if (turretConfig != null) {
    // Allow player to place turret
}
```

## Integration Guide

### Config File Structure

Each config type should have its own JSON file with a top-level "config" property. Every item must have a unique key:

```json
{
  "config": {
    "item1": {
      "name": "Item 1",
      "description": "Item 1 description", 
      "eventName": "item1",
      "cost": 30
    },
    "item2": {
      "name": "Item 2",
      "description": "Item 2 description",
      "eventName": "item2", 
      "cost": 30
    }
  }
}
```

### Base Config Class Structure

Create Base config classes with protected fields and getter/setter methods. Include a DeserializedXConfig subclass for FileLoader compatibility:

```java
public class BaseItemConfig {
  private String name;
  private String description;
  private String eventName;
  private int cost;

  public BaseItemConfig() {
    // Used for JSON deserialization
  }

  // Getters and setters...
  
  public static class DeserializedItemConfig {
    private HashMap<String, BaseItemConfig> config;
    
    public void setConfig(Map<String, BaseItemConfig> config) {
      this.config = new HashMap<>(config);
    }
    
    public Map<String, BaseItemConfig> getConfig() {
      return config;
    }
  }
}
```

**Important Notes:**
- The service is registered as a global service currently
- Ensure to include a separate name attribute within config objects (not just the key)
- The service loads all configs at registration but can be extended for deferred loading

## Testing

The Config Service includes unit testing through `ConfigServiceTest` class, covering valid config file loading, missing file handling, and invalid file error cases. The tests verify that configurations are loaded correctly with proper data validation and that error conditions are handled gracefully. Integration testing ensures the service works correctly with the FileLoader and ServiceLocator systems across different game scenarios.