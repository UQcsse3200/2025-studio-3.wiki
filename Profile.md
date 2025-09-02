# Profile

The Profile system acts as the persistent storage of a player’s progression data. The profile serves as the backbone for out-of-game progression by storing all relevant information about the player’s state across sessions. Basically just a registry or facility to handle things such as the player’s inventory, skills, achievements, stats, unlocked defenses, progression and wallet.

### Implementation

The Profile is a Class that is instantiated either with a default value set or with values coming from the Persistence system from a Savefile. It stores a name, a Wallet, Skills, an Inventory, Achievements and Statistics. It will later likely store an Arsenal of unlocked defenses and a Progression class to maintain track of their progression through the game. 

### Visual Interface

<img width="1253" height="781" alt="image" src="https://github.com/user-attachments/assets/288ea70d-157e-45ea-b723-354bf71a3a79" />

Accessed by pressing the profile icon from the main map screen.

### Interface

In order to access the inventory, wallet etc. you have to interface through the profile. ie:
```
Persistence.profile().wallet().getCoins()
```
### Methods
- `getName()`: Returns the name of the profile.  
- `setName(String name)`: Updates the profile’s name.  
- `wallet()`: Retrieves the profile’s wallet.  
- `inventory()`: Retrieves the profile’s inventory.  
- `skillset()`: Retrieves the profile’s skill set.  
- `achievements()`: Retrieves the profile’s achievement manager.  
- `statistics()`: Retrieves the profile’s statistics.  

### UML Diagram

<img width="1737" height="1400" alt="Profile" src="https://github.com/user-attachments/assets/45f26bb6-3a45-427d-a3f9-82a631475a8c" />

### Testing Plan



