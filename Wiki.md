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
Shaking the camera is a great way of giving the player feedback. The `CameraShaker` node applies random noise to a `Camera2D` offset and rotation. Simply call its `add_trauma` method every time an even is triggered that requires camera shake. The trauma amount will then be accumulated and decayed over time. This node does not affect the camera position and can be used in conjunction with `CameraTargeter`.

## Camera Areas
Sometime, we want cameras to stay within certain limits in one place, and within other limits in another. That's where `CameraArea` come in, this node will confine the camera to only show the contents of an area (when possible) once the player enters that area. You can set this up quite easily by:
1. Adding a `res://scenes/common/camera/camera_area.tscn` to your scene.
2. Adding a collision shape to that area. The shape should be a `RectangleShape2D` named `CollisionShape2D`.

![image](https://user-images.githubusercontent.com/13313321/235437751-29a0315f-c508-4f07-b521-3c963b2a6509.png)

This should automatically confine the current camera once the player enter the area. Note that game events are assigned to the `Area Enter` and `Area Exit` fields. You can use these to add custom behavior when a player enters/leaves an area (such as updating the minimap)


## Minimap
There are several ways to implement a minimap. This one uses a subviewport to render specific culling layers of the game world onto a texture. Here is how the setup on `res://scenes/samples/platformer_sample.tscn` works:
- The minimap subviewport contains a camera that renders the "Minimap" culling layer only. This camera has a script to always be centered on the current `CameraArea`. You can implement you own behavior to move this camera (like using a `CameraTargeter` instead), just keep in mind that the minimap will only display what this camera can see.

![image](https://user-images.githubusercontent.com/13313321/235439721-6a00b0d4-908a-419a-9f2e-2a493bc9e34a.png)

- Once that is setup, you can easily get the contents of your minimap viewport by using a `ViewportTexture`. Here that can be found on the `minimap` control node:

![image](https://user-images.githubusercontent.com/13313321/235439038-389b151b-bbee-45da-984c-82e0cc294ed5.png)
![image](https://user-images.githubusercontent.com/13313321/235439059-8e9054f3-3d5c-4c5f-a286-5b002ad750fb.png)

- Since we only want to show the tilemap on the minimap, we add it to the "Minimap" culling layer. If you want anything else to show up on the minimap just add it to this layer as well!

![image](https://user-images.githubusercontent.com/13313321/235439224-a1119c28-aea3-4b9a-a006-973547bcd99f.png)

- This alone already give you a minimap that shows exactly what is rendered on screen. However we often want stylized and low detail renders on our minimap. In this case the `minimap_texture` node is also using a simple shader that draws the background as a color and the tileset as another.

![image](https://user-images.githubusercontent.com/13313321/235439562-98bcbfb2-b479-438b-9218-db548d01d206.png)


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
 
# Game Systems

## Save Manager
⚠️ This system is still being improved!

## Scene Transition Manager
TODO

### Scene Transitions
TODO

## Audio Manager
TODO

# Gameplay & Game Feel

## Movement
TODO

## Interactions
TODO

## Hit/Hurt boxes
TODO

## Effect

# Game Events
TODO