# Introduction
This component is aimed to improve map artwork and incorporating a visual element around the player plant inventory to the game area.
For initial stage, there is a 5 x 1 size of inventory bar on the top middle of the main game screen.


<p align="center">
<img width="498" height="334" alt="Inventory_Bar" src="https://github.com/user-attachments/assets/1fe1fa7b-3c02-49eb-b7c9-fe21949ab337" />
</p>




# Usage

## Add inventory bar

``` Java
public class InventoryDisplay extends UIComponent {
    private Table table;
    private static final String[] inventoryTextures = {
        "images/inventory.png",
    };

    @Override
    public void create() {
        super.create();
        addActors();
    }

    private void addActors() {
        table = new Table();
        table.top();
        table.setFillParent(true);

        for (String texturePath : inventoryTextures) {
            Texture texture = ServiceLocator.getResourceService().getAsset(texturePath, Texture.class);
            Image slotImage = new Image(new TextureRegionDrawable(texture));

```
# Future Changes
Implement more features onto the inventory bar including resizing, especially growing.