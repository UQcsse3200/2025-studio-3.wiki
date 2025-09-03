# Overview
This document described the unit tests implemented for a damage indicator on the entities. These test ensures that the component is loosely coupled, and that the sprite flashes in the correct colour and for the flash time set.

# Method
To test `HitMarkerComponent` functionality, unit testing was implemented under `HitMarkerComponentTest`. Before tests are ran, the `Texture` is mocked, and the PhysicsService and RenderService are registered.

- test: NoFlashTime()
  - purpose: Ensures that the flash time is zero when hitmarker event is not triggered.

- test: FlashTimeOnHit()
  - purpose: Ensures that the flash time is greater than zero when hitmarker event is triggered.

- test: NoFlashColour()
  - purpose: Ensures that the sprite is rendered normally without the flash effect.

- test: FlashColourOnHit()
  - purpose: Ensures that the sprite is rendered differently when the hitmarker event is triggered, the render colour will be different.

- test: FlashColourReset()
  - purpose: Ensures that the flash is working correctly, where sprite is normal, then event is triggered, then sprite has flash effect, then after a few milliseconds the sprite is normal again.


Visual testing was also conducted to determine whether the hit flash effect was easy on the eyes while also providing clear damage feedback.
1. As the player character, run into a robot entity
2. Observe that the flash effect on the robot.
3. Run into the robot again and observe effect happens again.