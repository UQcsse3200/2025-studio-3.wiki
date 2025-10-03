# Item Trigger System

## Overview

The Item Trigger System is a flexible mechanism that allows items in the game to activate specific effects on Defence units (placed characters) when used. The system uses a trigger-based architecture where items can specify a trigger type in their configuration, which then activates corresponding behaviours on all Defence entities currently on the grid.

## How It Works

### Architecture

The trigger system operates through three main components:

1. **Item Configuration** (`items.json`) - Defines the trigger type for each item
2. **Item Component** (`ItemComponent`) - Reads and stores the trigger from configuration
3. **Level Game Area** (`LevelGameArea.spawnItem()`) - Orchestrates the trigger activation across Defences

### Trigger Flow

When an item with a trigger is used:

1. Player places/uses an `Item` on the game grid.
2. `LevelGameArea.spawnItem()` is called within `spawnUnit()` with the item type (Item Component) and position.
3. The system checks if the item has a trigger defined.
4. If a trigger exists and is not empty:
   - The system sends a "start" event to all Defence entities: `{trigger}`.
   - After a duration of 30 seconds, the system sends a "stop" event to all Defence entities: `{trigger}Stop`.
5. Defence entities with appropriate listeners respond to these events.
6. The Item is 'used' (removed from inventory and tile cleared).

## Configuration

### Defining Item Triggers

Items are configured in `items.json`. Each item can include a `trigger` field (eg Buff has "doubleDamage" and Coffee has "doubleFireRate").

### Trigger Field

- **Purpose**: Specifies the event name for the trigger.
- **Format**: String (camelCase).
- **Optional**: Items without triggers or with empty trigger strings won't activate the trigger system.
- **Events Generated**: 
  - Start event: `{trigger}`
  - Stop event: `{trigger}Stop`

## Creating New Items that Affect Defences

1. Add Item Configuration - add new Item to `items.json` with a trigger field.

2. Add animations in [ItemEffectsService](Item-Effects-Service) and sounds (see Sounds and Music).

3. Implement Defence Listeners - in Defence classes, add event listeners to respond to the trigger (see also [Defense Entities](Defense-Entities)):
    ```java
    entity.getEvents().addListener("newEffectNameStart", this::activateEffect);
    entity.getEvents().addListener("newEffectNameStop", this::deactivateEffect);
    ```
4. Implement Effect Logic - create the methods to handle the effect (see [Defense Entities](Defense-Entities), [Attacking System](Attacking-System) and related pages).

## Current Trigger Types

Current triggers being utilised are "doubleFireRate"/"doubleFireRateStop" for Item Coffee and "doubleDamage"/"doubleDamageStop" for Item Buff. Other current Items inflict damage directly on Enemies.

## Testing Plan

Tests were implemented in LevelGameArea with the purpose of verifying that triggers correctly send start and stop events to all Defence entities, and not to non-Defence entities. Manual testing was conducted by giving player Coffee and Buff Items and adding additional loggers, then playing out different scenarios in-game and reviewing the logs. For example, the following scenarios were some of the manual tests conducted:
1. **Multiple Defences**: Placing several Defences and verifying all receive the start and stop triggers.
2. **Effect Duration**: Confirm the stop trigger occurs after the intended duration (30s).
3. **Effect Stacking**: Test using multiple different Items at the same time.
4. **Edge Cases**: Test with no Defences and Defences destroyed during effect.