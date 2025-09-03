# Introduction

Draggable and NonDraggable Characters are UI components that allow characters to be placed on the game screen.

- The Draggable character can be dragged around and will spawn a non-draggable character upon release of the left mouse. The character will be spawned based of the cursor location and not the image location.
- The Non-Draggable character is a fixed location image and cannot be dragged. It is a class that is used by the draggable character so that the drag and drop functionality can be implemented.
- The 'r' key on the keyboard can be pressed to remove a non-draggable character, it can also be used for the draggable characters but will most likely not be used
These classes were designed so that the removal and placement of units could be made possible by a drag and drop functionality.


# Creating and Using

To create a draggable character, create a new entity and attach a 'DraggableCharacter' component:

``` Java
private void testChar_1() {
        Entity ui = new Entity();
        DraggableCharacter dragUI = new DraggableCharacter();
        dragUI.setTexture("images/ghost_1.png");
        dragUI.setOffsets(0f, 500f);
        dragUI.setScale(0.1f);
        ui.addComponent(dragUI);
        spawnEntity(ui);
    }
```
Both drag and non-drag characters have functions to set the variables. There are default values stored in the class as well. The functions are:

```Java
// Set the image texture for the character
public void setTexture(String path);

// Set the position offsets (X, Y) for placement
public void setOffsets(float x, float y);

// Set the scale factor for resizing the image
public void setScale(float scale);

Then add the terrain type to the switch statement in createTerrain() like below:
```

These functions are provided in both DraggableCharacter and NonDraggableCharacter classes, allowing developers to quickly configure characters before attaching them to entities.

A user can also get the values from a character using these functions:


``` Java
    /**
     * Gets the current texture path of the character.
     * @return The texture path as a String.
     */
    public String getTexturePath() {
        return this.texturePath;
    }

    /**
     * Gets the current X offset of the character image.
     * @return The X offset as a float.
     */
    public float getOffsetX() {
        return this.offsetX;
    }

    /**
     * Gets the current Y offset of the character image.
     * @return The Y offset as a float.
     */
    public float getOffsetY() {
        return this.offsetY;
    }

    /**
     * Gets the current scale of the character image.
     * @return The scale as a float.
     */
    public float getScale() {
        return this.scale;
    }
```

# Future Changes

 - Passing of the level map name to the area to allow loading of assets for specific levels without needing to load all at the same time. 

 - Functions to convert screen position to grid and reverse

# Testing

Unit Tests are provided for the GameArea abstract class. Initial testing of LevelGameArea has been conducted visually by running the program.