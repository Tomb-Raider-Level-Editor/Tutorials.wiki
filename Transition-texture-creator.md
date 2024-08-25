**Written by teme9**

# Overview
## What is it?
Transition texture creator is a Blender file that is ready set up for creating transition textures quickly. The user needs to have Blender (2.78+) installed and supply own Diffuse(color) and Heightmap in order to be able create transition textures. The transition texture blending is controlled by vertex paints that can be re-used with different Diffuse and Heightmaps. Blender file has been put together so that the user does not need to know much of Blender - everything is optimized for speed & quality.

### Diffuse texture

![image](https://github.com/user-attachments/assets/4f589347-f381-4cc0-b78f-3fd39fbd3aab)

Diffuse texture is your image file of your choice. This texture is the one that you would ordinarily use in TRLE to texture your environment.

### Heightmap

![image](https://github.com/user-attachments/assets/56394b73-f206-48a8-a8d8-9c2cbb6ac829)

Heightmap is basically a black and white image where white areas are high points while black areas are the deep parts. Heightmap can be created from the Diffuse texture using image editing programs. Heightmap can be edited from images, painted, generated or made from 3D modelling (using depth pass etc.).

### Overview

![image](https://github.com/user-attachments/assets/df20ab0c-e19c-4320-bcef-a49779720a4a)

Here's a quick look how the scene should look like when you open it. It might feel slightly overwhelming at first but once you try it out it will be quite simple!

## 3D-view / Object mode / vertex painting

![image](https://github.com/user-attachments/assets/d6812769-fe97-4eec-944c-606dbc90ca96)

This is the basic 3D view and its components. This view will also be used for vertex painting.

### Hierarchy & Rendering

![image](https://github.com/user-attachments/assets/aca236ce-52fb-440d-9d37-3cdf07a4d9a8)

This part of the UI controls the object present in scene and how the output is rendered out from the program.

### Material setup and blending adjustment

![image](https://github.com/user-attachments/assets/bf68258a-b1e0-4704-a6fe-c75618e2cbb4)

This is the part of the UI which controls the transition blending and what textures it includes.

### Blending settings:
- Blending Softness - how soft is the blending between the two textures. Larger values are more prone to error.
- Shadow color - color of the shadow. The shadow color is multiplied on top of the textures.
- Shadow1 Strength - strength of the shadow that draws on top of the texture 1
- Shadow1 Falloff - How large is the radius of the shadow1.
- Shadow2 Strength - see Shadow1 strength but for texture 1
- Shadow2 Falloff - see Shadow1 Falloff but for texture 2
- Additional shadow Strength - additional shadow that is exactly at the middle of the blend. Blending softness affects radius of this shadow.

# Tutorials
## Installing
1. Download Blender:
https://www.blender.org/download/

2. Download necessary Blender file:
https://1drv.ms/u/s!AocaykawwDwgkSW-gjZt-LYYh5G6

3. Unzip the package from the link above to destination of your choice. Double-click to open the Blender file from the unzipped folder. That's it!

4. Continue to next tutorial.