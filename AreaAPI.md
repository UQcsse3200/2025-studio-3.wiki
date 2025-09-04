# Introduction

The AreaAPI interface was created to provide a way to safely inject a GameArea that implements it into Components where there is a need to access elements managed/owned by the GameArea.

# Usage

To utilise the AreaAPI, pass it to your component on construction like in the below example.

``` java
  private final AreaAPI area;
  
  public InventoryUnitInputComponent(AreaAPI area) {
        super(5);
        this.area = area;
        tileSize = area.getTileSize();
    }
```
Then you can call the methods provided by the interface.

``` java
  area.setSelectedUnit(entity);
```

# Future Changes

There are no planned changes to the AreaAPI, however it can be easily extended by doing the following.

``` java
  // Add a method stub to the interface
  public LevelGameGrid getGrid();

  // Override that method in the implementing GameArea
  @Override
    public LevelGameGrid getGrid() {
        return grid;
    }

  // Call the method in your component as required
  LevelGameGrid grid = area.getGrid()
```

# Testing

As the interface does not implement the method it provides, testing was done within the implementing clases.