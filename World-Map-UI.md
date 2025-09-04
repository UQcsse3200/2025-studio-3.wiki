Overview

This page documents the World Map UI feature implemented in feat/world-map-ui.
The feature introduces a fully functional map screen that connects gameplay progression with a clear, visual interface.

Features Added

✅ WorldMapScreen

Displays the world map background.

Handles player movement using WASD.

Manages interactions with level nodes.

✅ Node class

Represents level nodes with properties (level, unlocked, completed).

Reads from nodes.json for positioning and state.

✅ Nodes.json

Defines the placement and status of nodes.

Easily configurable for future levels.

✅ UI Assets

Character sprite → Player representation on the map.

Nodes → Images for locked, unlocked, and completed states.

Back button → Top-left corner, returns to Main Menu.

Design Choices

Resized assets for clarity (player + back button are larger for visibility).


Back button is placed prominently to improve navigation UX.

Controls

Back Button → Return to Main Menu.

Testing

Launched map without crashes.

Verified WASD movement.

Checked alignment of all nodes.

Confirmed back button works.

Ensured scaling of all assets matches expected UX.

Next Steps / Improvements

Add hover messages for locked nodes (e.g., "Checkpoint locked").

Add visual effects for progression (highlight when level unlocked).

Connect nodes directly to gameplay scenes once levels are implemented.

Author: Janvhi Sharma (JS-0911)
