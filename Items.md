# Items System

## Overview
Items are entities that can be purchased from the [Shop](Shop), using coins. These entities are single-use and will be 'dragged-and-dropped' similar to the placeable defenses. Each item has a different effect and disappears from the game screen after triggering its relevant event on all the affected entities.

## Key Components
* `ItemComponent` - Provides the ability to add an Item Type to an Entity for the purpose of identifying the particular Item an animation Entity is representing.
* `ItemFactory`- Creates item entities with the correct components.
* `items.json` - Config file to distinguish between different items.

## Design
The following textures are currently being used:

<img width="875" height="575" alt="image" src="https://github.com/user-attachments/assets/58c7aec1-b4f4-4add-a87c-dc0b04fff02f" />

## Implementation
* `ItemFactory` - Consists of a private `createBaseItem()` function that creates an `Entity` object and adds relevant components:
```java
private static Entity createBaseItem() {
    Entity item =
        new Entity()
            .addComponent(new PhysicsComponent())
            .addComponent(new PhysicsMovementComponent())
            .addComponent(new ColliderComponent())
            .addComponent(new HitboxComponent().setLayer(PhysicsLayer.ALL));
    PhysicsUtils.setScaledCollider(item, 0.9f, 0.4f);
    return item;
}
```
*Note: it may be discovered (when the items are fully implemented & functional), that they do not require components such as physics since they almost immediately un-render.*

Each item has additional relevant components added to the `Entity` object, for example:
```java
public static Entity createNuke() {
  BaseItemConfig config = configService.getItemConfig("nuke");
  return createBaseItem()
      .addComponent(new TextureRenderComponent(config.getAssetPath()))
      .addComponent(new ItemComponent(ItemComponent.Type.NUKE));
}
```
* `items.json` - Each item has a config containing relevant info, e.g.
```java
"buff": {
  "name": "Buff",
  "description": "Temporarily doubles damage for 30s. One time use.",
  "eventName": "buff",
  "assetPath": "images/items/buff.png",
  "cost": 30
},
```

## Usage
When the selected unit is an item, and `SpawnUnit()` is called, the program is funelled into the following *if* statement:
```java
if (item != null && selectedTile != null) {
      String itemType = item.getType().toString();
      logger.info("Spawning item {}", itemType);
      String key = item.getType().toString().toLowerCase(Locale.ROOT);

      // Remove one instance of the Item from the inventory
      ServiceLocator.getProfileService().getProfile().getInventory().removeItem(key);

      // ...
}
```
Where the effects service is called upon to play the appropriate effect. Then, if the item is one of the few meant to deal damage to robots upon placement:
```java
Set<String> damagingItems = Set.of("GRENADE", "EMP", "NUKE"); // ~ can be changed when we want different items to have different effects
if (damagingItems.contains(item.getType().toString())) {
  // Window query (3x3) ~ can be changed as necessary
  float radius = 1.5f * tileSize;

  List<Entity> toRemove = new ArrayList<>(); // targets
  for (Entity r : robots) {
    Vector2 pos = r.getPosition();
    if (Math.abs(entityPos.x - pos.x) <= radius && Math.abs(entityPos.y - pos.y) <= radius) {
      toRemove.add(r);
    }
  }
  for (Entity r : toRemove) {
    // can be changed to damage partially, once that is implemented by other team
    requestDespawn(r);
    robots.remove(r);
  }
}
```

## Testing
Visual testing of correct de-rendering of robots upon the placement of an area damage item (EMP, grenade, nuke, doom hack). Note that EMP only inflicts damage (20 health) while other items will kill robots instantly as intended based on their radius. 

Visual testing also helped fix a bug where item effect images for buffing items (buff & coffee) would overlap when used within 30 seconds of each other.




https://github.com/user-attachments/assets/db1c0905-2da1-4953-b909-9fdb9c6c20db



## UML Diagrams
```mermaid
classDiagram
    class ItemComponent {
        - enum Type
        - Type type
        + getType() Type
    }

class ItemFactory {
        - ItemFactory()
        - ConfigService configService
        + createGrenade() Entity
        + createCoffee() Entity
        + createBuff() Entity
        + createEmp() Entity
        + createNuke() Entity
        + createBaseItem() Entity
    }

class items {
      - buff : ItemConfig
      - coffee : ItemConfig
      - emp : ItemConfig
      - grenade : ItemConfig
      - nuke : ItemConfig
      - shield : ItemConfig
      - charmHack : ItemConfig
      - scrapper : ItemConfig
      - conscriptionOrder : ItemConfig
      - doomHack : ItemConfig
    }

    class ItemConfig {
      - name : String
      - description : String
      - eventName : String
      - assetPath : String
      - cost : int
    }

    items--> ItemConfig
```