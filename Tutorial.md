Welcome to the Game Base 2D wiki! This will describe in more detail how each aspect of this game base works, and how you can use it and extend for your own games.

# Camera
So turns out a good camera implementation is important to make a game feel alive and fun to play, who new? A few common camera behaviors are available on this game base:

## Camera Targeting
Cameras usually follow things. You may be thinking, "how is this complicated? just parent the camera to the thing you want it to follow". This approach is usually a bad idea and brings issues down the line:
- What if I want the camera to follow two things?
- What if I decide to flip to make it face to the left, the camera gets flipped as well?

Its usually best to have the camera be simply parented to the world node, and let a script handle the following of things. The `CameraTargeter` does just that:

![image](https://user-images.githubusercontent.com/13313321/235435610-873e49e0-054d-4188-8a53-b6ebc3039ab9.png)

By giving it a reference to the camera and a list of `Node2D` to follow, the camera will move and adjust its zoom values to try to always have all of its targets in camera.

## Camera Shake
pass

## Camera Areas

## Minimap
pass

# Post-Processing
The system used here is pretty straight forward, a series of `ColorRect` nodes using `Full Rect` as anchor presets are added to the screen to create different post-processing effects. Then a material using a post-processing shader is added to that `ColorRect` node to create different types of effects.
You can find several types of canvas item shaders [here](https://godotshaders.com/shader-type/canvas_item/) to use on your own games.

## Custom Post-Processing
Here is how you can make you own post-processing effect:
1. Create a `CanvasItem` node with a `ColorRect` child with a `Full Rect` layout.
2. Assign the `ColorRect` a `ShaderMaterial`

![image](https://user-images.githubusercontent.com/13313321/235433425-73cb148b-e26f-4acd-bcab-e922b879020a.png)

3. Assign or create a new `Shader` on the shader property field.
4. Write your own shader or use one from Godot Shaders. Don't forget to credit the shader creator if you do! 

## Post-Process stacking
Post-processing effects are applied from the top to the bottom of the tree. The first post-processing effect will be drawn first on the screen:
![image](https://user-images.githubusercontent.com/13313321/235434009-3b6cf720-5512-4581-9d8f-7d08ad44e070.png)
 

# C