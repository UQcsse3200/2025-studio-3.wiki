# Introduction

Draggable and NonDraggable Characters are UI components that allow characters to be placed on the game screen.

- The Draggable character can be dragged around and will spawn an entity upon release of the left mouse. The character will be spawned based of the cursor location and not the image location. The cursor is constantly tracked and based of its position on the screen will determine what tile it spawns the entity on. There are dimension variables that are used to manually configure the tile locations for now.
- The Non-Draggable character is a fixed location image and cannot be dragged. It is a class that was being used by the draggable character so that the drag and drop functionality can be implemented. It is now being kept for possible new functionality.
- The 'r' key on the keyboard can be pressed to remove a non-draggable character, it can also be used for the draggable characters but will most likely not be used.
These classes were designed so that the removal and placement of units could be made possible by a drag and drop functionality. The offsets are not as functionally important now because entities are being spawned on the tile. However, these were crucial in setting up the drag and drop functionality. The offsets are currently being used to manually configure the inventory bar however.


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

The dragStop function below is the main component in implementing the current drag and drop functionality. The dragStop function checks the cursor’s position, maps it to the tile grid and only spawns a unit if the cursor is inside valid tile bounds.
```Java
public void dragStop(InputEvent event, float x, float y, int pointer,
                                 DragAndDrop.Payload payload, DragAndDrop.Target target) {

                float stageX = event.getStageX();
                float stageY = event.getStageY();
                if (stageX < GRID_MIN_X || stageX >= GRID_MAX_X || stageY < GRID_MIN_Y || stageY >= GRID_MAX_Y) {
                    return;
                }
                int col = (int) ((stageX - GRID_MIN_X) / CELL_W);
                int row = (int) ((stageY - GRID_MIN_Y) / CELL_H);

                if (col < 0 || col >= GRID_COLS || row < 0 || row >= GRID_ROWS) {
                    return;
                }

                int tileIndex = row * GRID_COLS + col;
                area.spawnUnit(tileIndex);
            }
```

# Future Changes
- Updated tile calculation: Have a more scalable method for calculating tile locations.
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
- Verifying that a unit only spawns inside the grid when the cursor is released.
- Verifying that releasing outside the grid does nothing.