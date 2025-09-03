# Shop

Shop allows players to purchase items. These are stored in an inventory once purchased. This interfaces with the wallet to confirm the cost is within the number of coins the player has.

## Visuals

<img width="625" height="390" alt="Screenshot 2025-09-02 at 7 25 30 pm" src="https://github.com/user-attachments/assets/57f1736e-120c-486f-913b-6e1cb0d4a30f" />

<img width="625" height="390" alt="Screenshot 2025-09-02 at 10 02 41 pm" src="https://github.com/user-attachments/assets/0a9d1333-4655-4878-a005-ea014dc49802" />

## Core Classes

### `Inventory` Class

The `Inventory` class is a simple container that manages a list of `Item` objects owned by the player.

#### Methods
| Method | Return Type | Description |
| :--- | :--- | :--- |
| `Inventory()` | - | Constructor. Initialises an empty list of items. |
| `addItem(Item item)` | `void` | Adds the specified `Item` to the inventory. |
| `removeItem(Item item)` | `void` | Removes the specified `Item` from the inventory. |
| `get()` | `List<Item>` | **Getter.** Returns the entire list of items in the inventory. |
| `getItem(String itemName)` | `Item` | Searches for and returns an item by its exact name. Returns `null` if no item is found. |

#### Usage Example
```java
// Getting the player's inventory from their profile
Inventory playerInventory = Persistence.profile().inventory();

// Adding a new coffee item (assuming you have a reference to it)
playerInventory.addItem(coffeeItem);

// Getting a specific item
Item grenade = playerInventory.getItem("grenade");
if (grenade != null) {
    // Use the grenade
    playerInventory.removeItem(grenade);
}
```

### `ItemRegistry` Class

The `ItemRegistry` is a **singleton-like** utility class that acts as a central catalog for all items available in the game. It uses a public static array to define each item's key, object instance, and associated image asset path.

#### Inner Class: `ItemEntry`
A record holding the data for a single item type.
| Field | Type | Description |
| :--- | :--- | :--- |
| `key` | `String` | A unique identifier for the item (e.g., `"nuke"`). |
| `item` | `Item` | An instance of the item's component (e.g., `NukeComponent`). |
| `assetPath` | `String` | The file path to the item's texture/image. |

#### Usage Example
The registry is primarily used by other systems (like the Shop) to load textures and get item references.
```java
// Loop through all items to load their textures
for (ItemRegistry.ItemEntry entry : ItemRegistry.ITEMS) {
    String path = entry.assetPath();
    // ... load the texture from 'path'
}

// Get a random item for the shop
Random random = new Random();
ItemRegistry.ItemEntry randomEntry = ItemRegistry.ITEMS[random.nextInt(ItemRegistry.ITEMS.length)];
Item randomItem = randomEntry.item();
```

#### Test Plan

The Shop was tested by visual testing given much of the underlying functionality is through other aspects such as Wallet and Shop Items which were separately tested. Visual testing was conducted by checking the Shop display and screen looks as expected, as well as opens on the button press from the profile screen. Further, that the coins display decreases upon clicking on an item to purchase it, and that the coins remain at the correct value even when exiting and re-entering the Shop screen, as well as that the purchased item then appears in the Inventory screen.