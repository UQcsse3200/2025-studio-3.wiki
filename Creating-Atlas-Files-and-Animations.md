This is a step-by-step guide to using the Texture Packer GUI to create atlas files and spritesheets. There are also some code examples of using those atlas files and spritesheets to create animations in-game.

**Disclaimer: I don't know what I'm doing. This guide will get you up to my level, but that is not very high. If you know what you're doing, please add to this page.**

## 1. Downloading Texture Packer GUI
Go to the releases page for the Texture Packer GUI: [Link here](https://github.com/crashinvaders/gdx-texture-packer-gui/releases)
Alternatively, you can go to the [main github page](https://github.com/crashinvaders/gdx-texture-packer-gui) and scroll down to find a link

Download the installer for your platform and follow the instructions to install.

<img width="1117" height="360" alt="image" src="https://github.com/user-attachments/assets/a8ee4d48-d567-424a-a4b7-36c50bd6f53a" />

Once you've installed, run the .jar file in your program files. You should see this:

<img width="1225" height="713" alt="image" src="https://github.com/user-attachments/assets/d5451bdc-7279-46a4-992f-3122ceae9c39" />


## 2. Creating Images for the Animation
Now that we've downloaded the Texture Packer, we need some textures to pack. Open your image editor of choice and start drawing.
We'll need to create several images for each frame of each animation in each animation loop. As an example, here are some frames I made as placeholder sprites for the robot enemies:

<img width="1117" height="441" alt="image" src="https://github.com/user-attachments/assets/cc3384ec-1f39-48b5-86cb-59cf4a23d750" />

These sprites are spread across two animations, an 'angry' and 'chill' state. However, as they are now, the Texture Packer GUI won't know which of these images are part of which animation. To fix this, we have to rename the files before putting them into the Texture Packer. Each image in the same animation should be named animation_name_x, where x is the frame number (starting from 0). For example, my placeholder robot sprites changed to this:

<img width="1107" height="366" alt="image" src="https://github.com/user-attachments/assets/f7e4282b-450e-4b44-878e-b5c1325b3d21" />

Make sure you also include a 'default' sprite as shown. I'm not sure how necessary this is but I got an error complaining about not having one at one point so it can't hurt.

## 3. Creating Atlas Files and Sprite Sheet

Once you have your images, drag them into the texture packer window. They should appear in the source files area:

<img width="307" height="496" alt="image" src="https://github.com/user-attachments/assets/414add78-6322-4dbc-8594-2ad87f400a7d" />

Next, set your output directory and rename the atlas file (In the image below it's the 'unnamed' part)

<img width="312" height="332" alt="image" src="https://github.com/user-attachments/assets/696144ea-b86b-4ede-ab2d-2ed141e61fa9" />

Finally, double click on the atlas file to pack it. This should show the sections on the right side of the screen:

<img width="659" height="659" alt="image" src="https://github.com/user-attachments/assets/bfc80d5e-ac84-4561-981d-89c4400a19b7" />

Don't worry if the images aren't in order. If hovering over the images shows the animation and index like an array (As seen in the image above), it has correctly identified those images as part of the same animation. If they just show the name of the image like in the image below, it has not linked them together.

<img width="677" height="554" alt="image" src="https://github.com/user-attachments/assets/6070548f-0962-4b62-9502-44c521f21e9f" />


Note: If your images are too large to all fit in a single spritesheet, it will create multiple sheets to contain them all. You can change the size of each spritesheet in the settings, reduce the size of your files and remake the atlas file, or just use the multiple spritesheets. I haven't tried this much myself, so you'll have to experiment with it yourself. If you do, please add to this guide.

## 4. Using the Atlas Files in the Project
Once you pack the atlas file, you should find it and your spritesheets wherever you selected as the output directory. Take them and copy them over to source/core/assets/images.

**From here, my knowledge is very limited. Please update this part if anything is incorrect or needs more info.**

From here, we can follow the [Animations](https://github.com/UQcsse3200/2025-studio-3/wiki/Animations) guide on this wiki. 
Here is some example code for creating an `AnimationRenderComponent` and registering each animation.

```java
// This code is called whenever a robot is spawned. There might be a more efficient way to do this.

// Initialises the AnimationRenderComponent and each of the animations created.
AnimationRenderComponent animator =
              new AnimationRenderComponent(
                      ServiceLocator.getResourceService().getAsset("images/robot_placeholder.atlas", TextureAtlas.class));
      animator.addAnimation("angry", 0.1f, Animation.PlayMode.LOOP);
      animator.addAnimation("chill", 0.2f, Animation.PlayMode.LOOP);

// Adds the animator to the robot being created. In the actual code, the other components are also added here.
robot.addComponent(animator)
```

Then, to actually use the animations, you call ```animator.startAnimation("animation_name")```. Here is an example of an AnimationController that uses event listeners to change the animation when a specific event is called.

```java
public class RobotAnimationController extends Component {
  AnimationRenderComponent animator;

  @Override
  public void create() {
    super.create();
    animator = this.entity.getComponent(AnimationRenderComponent.class);
    entity.getEvents().addListener("wanderStart", this::animateWander);
    entity.getEvents().addListener("chaseStart", this::animateChase);
  }

  void animateWander() {
    animator.startAnimation("chill");
  }

  void animateChase() {
    animator.startAnimation("angry");
  }
}
```

## Useful links

* [libGDX documentation](https://libgdx.com/wiki/)
* Specifically, this page on [2D Animation](https://libgdx.com/wiki/graphics/2d/2d-animation) explains more about animating with libGDX
* The main wiki page for [Animations](Animations)