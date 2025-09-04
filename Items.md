# Items System

## Overview
Items are entities that can be purchased from the [Shop](Shop), using coins. These entities are single-use and will be 'dragged-and-dropped' similar to the placeable defenses. Each item has a different effect and disappears from the game screen after triggering its relevant event on all the affected entities.

## Key Components
* `Item` - Abstract base super class for all the following item components. Further details in `Implementation` below
    * `BuffComponent` - doubles the maximum health of a defense unit
    * `CoffeeComponent` - temporarily increases attack speed of a defense unit
    * `EmpComponent` - temporarily disables (freezes) all enemies in a large radius
    * `GrenadeComponent` - damages all enemies in a small radius after a short delay
    * `NukeComponent` - destroys all entities on screen
* `ItemFactory`- Creates item entities with the correct components (above)

## Design
The following placeholder textures are currently being used:

<img width="470" height="76" alt="image" src="https://github.com/user-attachments/assets/59b09843-9181-4111-a261-2bb7350dfc56" />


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
    return createBaseItem()
        .addComponent(new TextureRenderComponent("images/item_nuke.png"))
        .addComponent(new NukeComponent());
}
```
* `Item` - Contains uninitialised fields `name` (UI display name), `eventName` (name of event triggered by use), `cost` (coin value) & `desc` (tooltip/shop description), each with a respective 'getter' (these fields are instantialised with relevant values by each item subclass). When any component belonging to the superclass `Item` is created (which happens on instantialisation of an item entity, as shown above), the entity of which it is added to begins listening for the event "dropped" (which is to be called when it is deployed on the game screen):
```java
@Override
public void create() {
    entity.getEvents().addListener("dropped", this::onDropped);
}
```
When the event "dropped" is triggered, the following method triggers `eventName` to all target entities (explained in `Usage`):
```java
protected void onDropped(Entity[] entities) {
    String event = getEventName();

    for (Entity e : entities) {
        e.getEvents().trigger(event);
    }
    entity.dispose();
}
```

## Usage
* Create items via `ItemFactory`:
```java
Entity coffee = ItemFactory.createCoffee();
Entity buff = ItemFactory.createNuke();
```
* Access item properties:
```java
CoffeeComponent coffeeComp = coffee.getComponent(CoffeeComponent.class);
float duration = coffeeComp.getDuration();
```
* Use an item:
```java
// Use window query / grid logic with relevant item range to determine affected entities.
Entity[] targets = { enemyOne, enemyEtc };
grenade.getEvents().trigger("dropped", targets);
```
* Implement custom behavior in receiving entities by listening for the item’s event:
```java
entity.getEvents().addListener("coffee_start", this::applyAttackSpeedBuff);
```

## Testing
The following code was added to `ForestGameArea`, with the gif demonstrating the result. This was also tested with the other items, to ensure each item de-rendered after the appropriate time.
```java
Entity entity = ItemFactory.createNuke();
spawnEntityAt(entity, PLAYER_SPAWN, true, true);
player.getEvents().addListener("nuke", () -> {
    System.out.println("\n player has received nuke event \n");
});
Entity.getEvents().trigger("dropped", new Entity[]{player});
```
![Recording 2025-09-04 124527](https://github.com/user-attachments/assets/5ebb57a4-e780-424e-b64f-df155e460fe4)

*Note: couldn't get the recording to work, but the items were rendered and de-rendered correctly.*

## UML Diagrams
```mermaid
classDiagram
    class Item {
        - String name
        - String eventName
        - float cost
        - String desc
        + create() void
        + onDropped(Entity[] entities) void
        + getName() String
        + getEventName() String
        + getCost() float
        + getDesc() String
    }

    class BuffComponent {
        - BuffComponent()
    }

    class CoffeeComponent {
        - CoffeeComponent()
    }

    class EmpComponent {
        - EmpComponent()
        + onDropped(Entity[] entities) void
    }

    class GrenadeComponent {
        + GrenadeComponent()
        + onDropped(Entity[] entities) void
    }

    class NukeComponent {
        - NukeComponent()
        + onDropped(Entity[] entities) void
    }

    Item <|-- BuffComponent
    Item <|-- CoffeeComponent
    Item <|-- EmpComponent
    Item <|-- GrenadeComponent
    Item <|-- NukeComponent

class ItemFactory {
        - ItemFactory()
        + createGrenade() Entity
        + createCoffee() Entity
        + createBuff() Entity
        + createEmp() Entity
        + createNuke() Entity
        + createBaseItem() Entity
    }
```