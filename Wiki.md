Welcome to the Game Base 2D wiki! This will describe in more detail how each aspect of this game base works, and how you can use it and extend for your own games.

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