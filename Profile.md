# Profile

The Profile system acts as the persistent storage of a player’s progression data. The profile serves as the backbone for out-of-game progression by storing all relevant information about the player’s state across sessions. Basically just a registry or facility to handle things such as the player’s inventory, skills, achievements, stats, unlocked defenses, progression and wallet.

### Implementation

The Profile is a Class that is instantiated either with a default value set or with values coming from the Persistence system from a Savefile. It stores a name, a Wallet, Skills, an Inventory, Achievements and Statistics. It will later likely store an Arsenal of unlocked defenses and a Progression class to maintain track of their progression through the game. 

### Interface

In order to access the inventory, wallet etc. you have to interface through the profile. ie:
```
Persistence.profile().wallet().getCoins()
```
