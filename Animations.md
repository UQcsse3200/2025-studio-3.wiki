The game engine has a pre-made `AnimationRenderComponent` [(code)](https://github.com/UQdeco2800/game-engine/blob/main/source/core/src/main/com/deco2800/game/rendering/AnimationRenderComponent.java) which can be used to show animations on entities. This is a thin wrapper around [libGDX's animation system](https://github.com/libgdx/libgdx/wiki/2D-Animation), so it is recommended to read that before using animations.

# Usage
## Creating animations
Animations have to be created in libGDX's atlas format to be compatible with the animation component. You can generate an animation atlas from a series of still images, where each image represents a frame of animation. Some recommended tools that support this:

* [libGDX Texture Packer](https://github.com/libgdx/libgdx/wiki/Texture-packer): Official command-line tool.
* [Texture Packer GUI](https://github.com/crashinvaders/gdx-texture-packer-gui) Free open-source GUI.
* [TexturePacker](https://www.codeandweb.com/texturepacker) Alternative tool, some features are payment only.

## Adding animations to the game
Add an `AnimationRenderComponent` to the entity you want to render, then register each animation that's in the texture atlas. Start and stop an animation with `startAnimation()` and `stopAnimation()`.

```java
AnimationRenderComponent animator = new AnimationRenderComponent("player.atlas");
Entity player = new Entity().addComponent(animator);

// The animation name must match the name in the atlas
animator.addAnimation("walk", 0.1f);
animator.addAnimation("attack", 0.1f);
animator.addAnimation("jump", 0.1f);

// Now, we can start/stop the animation at any time
animator.startAnimation("walk");
animator.startAnimation("jump");
animator.stopAnimation();
```