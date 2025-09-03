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

A user also has the option to create a non-draggable character at a fixed location by doing:
```Java
private void testChar_2() {
        Entity uiEntity = new Entity();
        NonDraggableCharacter character = new NonDraggableCharacter();

        character.setTexture("images/box_boy_leaf.png");
        character.setOffsets(200f, 400f);
        character.setScale(0.08f);

        uiEntity.addComponent(character);
        spawnEntity(uiEntity);
    }
```
# Future Changes

- Grid-based placement: Characters should snap to the underlying tile grid rather than free placement.
- Highlighting drop zones: While dragging, valid placement areas could be highlighted for feedback.
- Improved removal system: Instead of relying solely on the R key, right-click removal could be supported.
- Better Dragging Control: Have the cursor be in the middle of the image not too the side of the image, this will give the user a better understanding of where the character will be placed.

# Testing

core/src/test/com/csse3200/game/ui/terminal/DraggableCharacterTest and core/src/test/com/csse3200/game/ui/terminal/NonDraggableCharacterTest

### Current Tests Cover
- Setting and retrieving texture paths.
- Setting and retrieving offsets (X and Y positions).
- Setting and retrieving scale factors.
- Verifying characters can be created

### Visual Functionality Testing
- Verifying that a NonDraggableCharacter is spawned when a DraggableCharacter is released.
- Ensuring the R key removes characters only when the cursor is inside the image bounds.
- Verifying that an image follows a cursor when being dragged.
- Verifying that a character is only dragged when a cursor is placed on it.