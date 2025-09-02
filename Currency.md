The `Currency` system is designed to manage in-game currency.
It includes the functionality of generation, collection, storage, and UI display, allowing players to accumulate resources and spend them on items or upgrades.
# Key Components
* `Currency` class: functionality for storing and updating in-game currency as the game progresses, allowing players to collect resources over time and spend them to purchase `Items` or unlock `Upgrades`.
* `CurrencyService` class: provides an interface to access and modify the `Currency` object, including `get()`, `set()`, `add()`, and `spend()`.
# Implementation
* `Currency` is initialised with an initial amount and a maximum amount when the game starts.
* `CurrencyService` manages updates to the `Currency` object:
    * `amount` is updated when a player collects generated currency in-level (e.g., through a timed generation system or by clicking to collect).
    * When currency is spent, the value decreases accordingly, ensuring it cannot drop below zero.
# Usage
The `Currency` system provides a global currency balance that all teams can access via the `CurrencyService`.
Do not create your own Currency objects – always use the shared service registered in `ServiceLocator`.
The UI automatically listens to changes in `CurrencyService`, so no extra handling is required.

**Accessing the Balance**
`int current = ServiceLocator.getCurrencyService().get():`
Returns the currency sunlight balance.

**Modifying the Balance**
`ServiceLocator.getCurrencyService().set(xx):`
Sets the currency balance to a specific value.

**Increases the balance**
`ServiceLocator.getCurrencyService().add(xx);`
Increases the balance by a given amount.

**Spend currency**
`boolean success = ServiceLocator.getCurrencyService().spend(xx);`
Attempts to spend a given amount of currency, returning `true` if successful, reutrning `false` if it fails and the balance remains unchanged.

**Check affordability**
`boolean canAfford = ServiceLocator.getCurrencyService().canAfford(xx);`
Return `true` if success, return `false` if fail and the balance remains unchanged.

# Testing
## Unit Tests
* **Initialization**: verify that the initial balance and maximum capacity are correctly set.
* **Get Method**: ensure `get()` returns the correct balance.
* **Set Method**: confirm `set(int amount)` correctly updates the balance.
* **Add Method**: verify `add(int amount)` increases the balance properly.
* **Spend Method**:
    * succeeds when sufficient balance is available,
    * fails and returns false when the amount exceeds the balance,
    * balance remains unchanged in failure cases.
* **Affordability Check**: 
    * returns `true` if not exceed the maximum cap,
    * returns `false` if exceed the maximum cap, with no modification to the balance.
## Functional Tests
* **Timed Generation**: currency is automatically generated every x seconds.
* **Collection**: players can collect generated currency via clicking.
* **HUD Updates**: after collection, the HUD immediately reflects the updated balance.
* **Spending**: using currency correctly decreases the balance and updates the UI.
* **Failure Handling**: when attempting to spend more than the available balance, the operation is blocked and the HUD remains unchanged.
## Limitations
* **UI animations** (e.g., floating currency icons).
* **Player interaction visuals** (e.g., click effects).

These parts will be validated through gameplay demonstrations to the marker.
