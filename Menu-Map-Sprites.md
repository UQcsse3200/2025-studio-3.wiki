# INCOMPLETE

# Introduction

The Menu/Map sprites will show up after the player hits "play" on the main menu on an interactive map. When a player gets close and presses an interaction key, they'll "move" to that menu.

# Quickstart

## Static or Dynamic registration?

There are two ways to make a `Screen` show up on the map, and they depend on how the screen functions. 

For screens which only want **one** sprite to show up, use the [Static Registration](#static-registration). 

For screens where **multiple** sprites show up for the same one but mean different states of the screen (for example, game levels where only minor changes happen), use the [Dynamic Registration](#dynamic-registration).


# Adding Your Screen to the Map

## Static Registration

A `Screen` should be statically registered when only one sprite on the map will lead to that screen.

To turn a default screen into a static one it needs to implement `MenuSpriteScreen`.

```java
// Before
class MyScreen extends ScreenAdapter { /* ... */ }

// After
class MyScreen extends ScreenAdapter implements MenuSpriteScreen { /* ... */ }
```

This interface requires a new `register(MenuSpriteData)` method to be added inside the `MyScreen`.

A full example of the register function is below

```java
class MyScreen extends ScreenAdapter implements MenuSpriteScreen {

    /* ... */

    public void register(MenuSpriteData menuSpriteData) {
        menuSpriteData.edit(this)
                .position(10, 10)
                .name("Level 1")
                .description("Description")
                .sprite("path/to/sprite.png")
                .locked(false)
                .apply();
    }
}
```

Although every additional option (e.g. `.name("Level 1")`) most of them are pretty essential, and they all have defaults.

**Defaults**
| Param | Default Value | Recommended |
| ----- | ------------- | ----------- |
| Position | x = 0, y = 0 | :heavy_check_mark: |
| Name | "" | :heavy_check_mark: |
| Description | "" |
| Sprite | "images/ghost.atlas" | :heavy_check_mark: |
| Locked | False |




## Dynamic Registration

A `Screen` should be dynamicall registered when there are multiple spots on the map which will lead to it.

An example use case of this is a level which has two difficulties, both difficulties point to the same screen because other than some simple settings it's the same.

Before changing the interface, a public enum needs to be created with fields for the options. In this example an easy, medium, and hard variant.

```java
public enum MenuIDs {EASY, MEDIUM, HARD};
```

To turn a default screen into a dynamic one, the `DynamicMenuSpriteScreen` interface needs to be implemented.

This interface requires the enum to be passed to it

```java
// Before
class MyScreen extends ScreenAdapter {
    public enum MenuIDs {EASY, HARD};

    /* ... */
}

// After
class MyScreen extends ScreenAdapter implements DynamicMenuSpriteScreen<MyScreen.MenuIDs> {
    public enum MenuIDs {EASY, HARD};

    /* ... */
}
```

The `DynamicMenuSpriteScreen` requires two functions to be implemented, the first of which is the registration.

A filled out example can be seen below:
```java
class MyScreen extends ScreenAdapter implements DynamicMenuSpriteScreen<MyScreen.MenuIDs> {
    public enum MenuIDs {EASY, MEDIUM, HARD};

    /* ... */

    public void register(GdxGame.ScreenType screenType) {
        MenuSpriteData easy = MenuSpriteData.builder(this, MenuIDs.EASY)
                .position(5, 20)
                .name("Easy level")
                .description("Not too hard")
                .sprite("path/to/sprite.png")
                .locked(false)
                .build();

        // Register easy MenuSpriteData with the MenuSpriteService
        ServiceLocator.getMenuSpriteService().register(screenType, easy);

        MenuSpriteData hard = MenuSpriteData.builder(this, MenuIDs.HARD)
                .position(20, 20)
                .name("Hard level")
                .description("Lots more enemies")
                .sprite("path/to/sprite.png")
                .locked(true)
                .build();

        // Register hard MenuSpriteData with the MenuSpriteService
        ServiceLocator.getMenuSpriteService().register(screenType, hard);
    }
}
```

Now that the different options have been registered in the MenuSpriteService, there needs to be a function (`onMenuEnter`) to determine what to do depending on which registered option was "entered".

```java
class MyScreen extends ScreenAdapter implements DynamicMenuSpriteScreen<MyScreen.MenuIDs> {
    public enum MenuIDs {EASY, MEDIUM, HARD};

    public void onMenuEnter(MenuIDs menuID) {
        switch (menuID) {
            case EASY -> difficulty = 1;
            case HARD -> difficulty = 2;
            case default -> logger.info("oh no");
        }
    }

    /* ... */
}
```





# Accessing Menu Sprite Data

## MenuSpriteService

There are many methods in the `MenuSpriteService` to get the `MenuSpriteData` elements.

| Method | Returns | Static | Dynamic |
| ------ | ------- | ------ | ------- |
| [`getMenuSprites()`](#getmenusprites) | `List<MenuSpriteData>` | :heavy_check_mark: | :heavy_check_mark: |
| [`getMenuSprite(Screen screen)`](#getmenusprite-screen) | `MenuSpriteData` | :heavy_check_mark: | :x: |
| [`getMenuSprite(GdxGame.ScreenType screenType)`](#getmenusprite-screentype) | `MenuSpriteData` | :heavy_check_mark: | :x: |
| [`getMenuSprite(Screen screen, Enum<?> id)`](#getmenusprite-screen-id) | `MenuSpriteData` | :x: | :heavy_check_mark: |
| [`getMenuSprite(GdxGame.ScreenType screenType, Enum<?> id)`](#getmenusprite-screentype-id) | `MenuSpriteData` | :x: | :heavy_check_mark: |



<h3 id="getmenusprites">getMenuSprites()</h3>

| Property | Details |
| -------- | ------- |
| Static | :heavy_check_mark: |
| Dynamic | :heavy_check_mark: |
| Description | Returns a list of all the `MenuSpriteData` objects that have been stored. |


<h3 id="getmenusprite-screen">getMenuSprite(Screen screen)</h3>

| Property | Details |
| -------- | ------- |
| Static | :heavy_check_mark: |
| Dynamic | :x: |
| Throws | `MenuSpriteNotFoundException` if no menu can be found fitting the requirements. |


<h3 id="getmenusprite-screentype">getMenuSprite(GdxGame.ScreenType screenType)</h3>

| Property | Details |
| -------- | ------- |
| Static | :heavy_check_mark: |
| Dynamic | :x: |
| Throws | `MenuSpriteNotFoundException` if no menu can be found fitting the requirements. |


<h3 id="getmenusprite-screen-id">getMenuSprite(Screen screen, Enum\<?> id)</h3>

| Property | Details |
| -------- | ------- |
| Static | :x: |
| Dynamic | :heavy_check_mark: |
| Throws | `MenuSpriteNotFoundException` if no menu can be found fitting the requirements. |


<h3 id="getmenusprite-screentype-id">getMenuSprite(GdxGame.ScreenType screenType, Enum\<?> id)</h3>

| Property | Details |
| -------- | ------- |
| Static | :x: |
| Dynamic | :heavy_check_mark: |
| Throws | `MenuSpriteNotFoundException` if no menu can be found fitting the requirements. |



## MenuSpriteData

There are getters and setters for the data stored inside a `MenuSpriteData` object. Their support is below.

| Variable | Getter | Setter |
| -------- | ------ | ------ |
| GdxGame.ScreenType `screenType` | :heavy_check_mark: | :x: |
| Class<?> `screenClass`          | :heavy_check_mark: | :x: |
| Enum<?> `id`                    | :heavy_check_mark: | :x: |
| int `x`                         | :heavy_check_mark: | :heavy_check_mark: |
| int `y`                         | :heavy_check_mark: | :heavy_check_mark: |
| String `name`                   | :heavy_check_mark: | :heavy_check_mark: |
| String `description`            | :heavy_check_mark: | :heavy_check_mark: |
| String `spriteResourcePath`     | :heavy_check_mark: | :heavy_check_mark: |
| boolean `locked`                | :heavy_check_mark: | :heavy_check_mark: |

### Enter Method

The enter method is used to change the current game screen to the game screen specified/stored in that `MenuSpriteData` object.

The method is `enter(GdxGame game)`

Example:
```java
public class MainGameScreen extends ScreenAdapter {
    public MainGameScreen(GdxGame game) {
        /* ... */

        someMenuSpriteData.enter(game);
    }
}
```

#### Exceptions
- **NoSuchMethodException**
- **InvocationTargetException**
- **InstantiationException**
- **IllegalAccessException**