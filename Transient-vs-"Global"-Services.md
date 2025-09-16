# Transient vs "Global" Services

Following on from the docs in [Service Locator](https://github.com/UQcsse3200/2025-studio-3/wiki/Service-Locator), by default most services registered with the `ServiceLocator` are transient; they are initialized and disposed of within the lifecycle of a particular screen. This makes sense for a number of services, including:

* **ResourceService**: Most assets are screen-dependent and should be disposed of after leaving the screen;
* **EntityService**: Entities almost _always_ have a lifecycle of within the particular screen
* **CurrencyService**: This is only used in levels, and is level-dependent.

However, this does not make sense for some services. Some services have functions that are needed across the entire project. To solve this, these services are instead registered in `GdxGame` and have a lifecycle of the game.
```java
public class GdxGame extends Game {
  // ...

  @Override
  public void create() {
    //...
    ServiceLocator.registerGlobalResourceService(new ResourceService());
    ServiceLocator.registerMenuSpriteService(new MenuSpriteService());
    ServiceLocator.registerDialogService(new DialogService());
    //...
  }
```
Currently, the services registered globally are:

* **GlobalResourceService**: This is an instance of the Resource Service used _sparingly_ for assets that must be loaded for the entire lifetime of the game. Things like menu assets and dialog assets are registered here.
* **DialogService**: See [Dialogs](Dialogs).
* **MenuSpriteService**: See [Menu Map Sprites](https://github.com/UQcsse3200/2025-studio-3/wiki/Menu-Map-Sprites)
* **ProfileService**: See [Profile](Profile)
* **ConfigService**: See [Config Service](https://github.com/UQcsse3200/2025-studio-3/wiki/Config-Service)

These services are registered once at game startup and persist throughout the entire game lifecycle.

### Adding New Global Services

To add a new global service:

1. Be certain it is actually necessary. Global services add to the overall constant memory usage of the game and can lead to memory leaks. Add to the global services only when your service is needed in more than two places.

2. Add a private variable, register method and a get method to the ServiceLocator.

3. Add a deregister method to the ServiceLocator. Do not add the global service to the `clear()` method.

### Important!

Any tests that rely on the ServiceLocator being null must call the deregister method for **all** global services before running.