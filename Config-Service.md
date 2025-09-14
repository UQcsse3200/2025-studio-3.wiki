# Config Service 

The config service in theory will solve some of the issues being run into with confusion around configs / loading multiple files / needing to access config data across multiple areas in the game.

As I don't want to break any existing code, none of the existing configs have been migrated other than items.

## TLDR

Config service loads all configs from the config json files when registered. I envision this to be after loading a game or creating a new save. Although it's currently set up to load all of them at registration, it's extensible enough to defer loading non-crucial configs until later if we choose to do so.

## Integration guide

Each particular type of config (ie Items, Defences, Enemies, Levels, Waves) etc should have its own config file. It should be a json file with a top level property called "config". Every item must also have a key or id, eg "item1" in this example:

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

You'll need to create or update your Base config (ie BaseItemConfig or BaseDefenceConfig). It should have the fields as protected and have getter and setter methods (this is not strictly necessary but it will appease SonarCloud and is fine for serialisation). It also needs to have a DeserialisedXConfig subclass that acts as a wrapper of the config for when read by the FileLoader. It's not the most elegant solution, but its needed to make the FileLoader work. You can copy this one and just change the type to be the BaseXConfig. Example below (comments omitted):

```java
package com.csse3200.game.entities.configs;

import java.util.HashMap;
import java.util.Map;

public class BaseItemConfig {
  private String name;
  private String description;
  private String eventName;
  private int cost;

  public BaseItemConfig() {
    // Used for JSON deserialization
  }

  public String getName() {
    return name;
  }

  public String getDescription() {
    return description;
  }

  public String getEventName() {
    return eventName;
  }

  public int getCost() {
    return cost;
  }

  public static class DeserializedItemConfig {
    private HashMap<String, BaseItemConfig> config;

    public DeserializedItemConfig() {
      this.config = new HashMap<>();
    }

    public void setConfig(Map<String, BaseItemConfig> config) {
      this.config = new HashMap<>(config);
    }

    public Map<String, BaseItemConfig> getConfig() {
      return config;
    }
  }
}
```

Lastly the service needs to be registered with the service locator in the main game screen / wherever needed.

## How to use

The way I've written it currently is that you can access a specific config's data by calling:
```java
getItemConfig(key)
```
This would return the BaseItemConfig for that item. 

You can then also get all items by calling:
```java
getItemConfigs()
```
This returns an array of config objects, **without** the key. For this reason, **I recommend having a separate name attribute within the config object, rather than it being the key only**.