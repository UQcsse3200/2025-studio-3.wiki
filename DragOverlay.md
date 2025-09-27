# Introduction

The DragOverlay is a UI component responsible for displaying a preview image that follows the cursor. When a unit is being dragged from the hotbar it ensures players have visual feedback during the selection process.

Active Drag - When a player selects a unit (e.g., left click on a hotbar icon), the DragOverlay displays that unit’s texture as an image, which follows the cursor until the drag is completed.
Cancelled Drag - If the player deselects a unit (e.g., right click or cancelling the drag), the overlay is hidden and reset.
Cursor Tracking - The overlay automatically updates its position to remain centered on the cursor.
Scale Control - Developers can adjust the overlay image size,


## Creating and Usage

To use the Dragoverlay, add it as a component to a UI entity

``` Java
Entity overlayEntity = new Entity();
DragOverlay dragOverlay = new DragOverlay(area);
overlayEntity.addComponent(dragOverlay);
spawnEntity(overlayEntity);
```

### Starting a Drag

To begin showing an image under the cursor, use:

```Java
  public void begin(Texture texture) {
    if (texture == null) return;
    image.setDrawable(new TextureRegionDrawable(texture));
    float size = area.getTileSize() * sizeScale; // Set Scale
    image.setSize(size, size);
    image.setVisible(true); // Show the image
    active = true;
  }
```

An example would be:

```Java
area.beginDrag(temp);
```

To cancel a drag, use:

```Java
public void cancel() {
    active = false;
    image.setVisible(false);
  }
```

An example would be:

```Java
area.cancelDrag();
```

Another helpful function is the ability to set the scale of the image:

```Java
public void setImageScale(float scale) {
    this.sizeScale = scale;
    if (active) {
      float size = area.getTileSize() * scale;
      image.setSize(size, size);
    }
  }
```

## Class UML Diagrams
<img width="650" height="550" alt="image" src="https://github.com/user-attachments/assets/b7b85dac-1c4c-4734-a933-fcbb4e6e9e17" />

## Testing

### Unit Testing
Also unit tests were developed in the file `core/src/test/com/csse3200/game/ui/terminal/DragOverlayTest`, coverage is shown as pf 18 Sep.

<img width="737" height="222" alt="image" src="https://github.com/user-attachments/assets/e94d100d-0bc7-4524-a937-3e6f1dbc70be" />

### Visual Functionality Testing

Functional testing was done by playing the game and making sure all expected functionality worked. 
- Verifying that an image follows a cursor when being dragged.
- Verifying that the correct character is dragged when it is selected
- Verifying that a unit only spawns inside the tile that was selected
- Verifying that releasing outside the grid does nothing.
- Verifying that right click functionality works to remove a character and stop dragging

Overall, these tests ensure that the overlay properly shows, tracks, scales, hides, and cleans up the drag image during gameplay.




