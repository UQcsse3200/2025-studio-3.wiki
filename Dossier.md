# Introduction
The Dossier displays all the information about each [robot](enemy) and [human](Defense-Entities) entity in a user friendly page. The information is first read from their respective config files and then passed through a manager class that manipulates the data into a cleaned out format to be displayed in the UI.


# Key Components
* `DossierDisplay` class: UI component that renders all information formatted in tables. 
* `DossierManager` class: Handles and passes all the information from the config files to the UI component.
* `DossierScreen` class: [Game Screen](Game-Screens) containing the dossier page.


# Implementation
Predefined information about each robot and human entity is stored inside their respective JSON file which is passed through a config file that maps the statistics about each entity (such as attack and health) to a variable. These variables are read inside the `DossierManager` class which formats the information to be given to the `DossierDisplay` class to be shown.

### DossierManager Methods:
- `DossierManager()`: Constructs the class and reads all the information from the config files. 
- `changeMode()`: Switches the type between humans and robots.
- `getName(String entityName)`: Returns the string representation of the entity name.
- `getSprite(String entityName)`: Returns the image of the entity.
- `getInfo(String entityName)`: Returns information about the entity in a formatted string.
- `getEnemy(String entityName)`: Returns the config file for the specified enemy entity.
- `getDefence(String entityName)`: Returns the config file for the specified defence entity.


### DossierDisplay Methods:
- `DossierDisplay(GdxGame game)`: Constructor to display the dossier.
- `addActors()`: Creates a frame for all other UI components.
- `changeTypeListener()`: A listener for button presses that will change the type of entities being shown.
- `makeSwapBtn()`: Returns a table of the buttons and with the event listener for each button.
- `updateDossierInfoListener()`: A listener for button presses that will change the entity and its information.
- `makeEntitiesButtons()`: Makes a button for every entity in the type each with an event listener.
- `makeDossierTable()`: Constructs the positioning and formatting of the main UI.


# Usage
* Additional robots/humans can be added in the private getter method in the `DossierManager` class and must **ALSO** be added in the `DossierDisplay` class in the entities variable:
```java
    private EntityDataConfig getEnemy(String entityName) {
        return switch (entityName) {
            case "standardRobot" -> entityData.standardRobot;
            case "fastRobot" -> entityData.fastRobot;
            case "tankyRobot" -> entityData.tankyRobot;
            case "bungeeRobot" -> entityData.bungeeRobot;
            default -> entityData.standardRobot;
        };
    }
```

```java
entities = new String[]{"standardRobot", "fastRobot", "tankyRobot", "bungeeRobot"};
```

**_Note: Ensure that the entity exists in the `EntityConfigs` class as well as in the JSON file._**

* To display custom information about the entity either the JSON file can be modified directly or in the method:
```java
    public String getInfo(String entityName) {
        if (enemyMode) {
            EntityDataConfig config = getEnemy(entityName);
            return " " + config.description +
                    "\n Attack: " + config.attack +
                    "\n Health: " + config.health;
        }
        else {
            DefenceDataConfig config = getDefence(entityName);
            return " " + config.description +
                    "\n Range: " + config.range +
                    "\n Health: " + config.health;
        }
    }
```



# Future Changes
In the current implementation of the `DossierDisplay` class, to add a new robot/human in the page, the entities needs to be manually added in the array it selects from. So, a future implementation is to make it dynamic so adding new robots/human entities can be seamless and won't require hardcoding.


# Testing
* To ensure the event listeners are working as intended, information about the different button presses were logged to the terminal. 
* To test the Dossier display and screen functionality, visual testing was implemented.
    *  Visual testing was used to ensure all buttons worked as intended, resizing was correctly implemented and all information displayed was correct.


Checking all functionality works as intended below:

https://github.com/user-attachments/assets/30218e1a-454d-4a47-ab56-6be8251741dd


**_Note: The images for each type of robot are all currently using placeholder images which is why it doesn't change after the button presses._**


- DossierManagerTest.java


# UML Diagram
<img width="1106" height="1256" alt="image" src="https://github.com/user-attachments/assets/4fbc9d24-2cbe-4399-b9d3-abcf02ccc7a5" />
<img width="858" height="795" alt="image" src="https://github.com/user-attachments/assets/7902fb1a-b5e7-43e6-8079-14e750846e85" />
<img width="460" height="1262" alt="image" src="https://github.com/user-attachments/assets/8ed2e8f4-cf06-48a6-aea8-5349689b6c23" />
