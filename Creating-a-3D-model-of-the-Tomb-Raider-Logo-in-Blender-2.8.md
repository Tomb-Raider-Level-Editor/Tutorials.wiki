**Written by Not Again!**

![dDk2GbX](https://github.com/user-attachments/assets/172fb042-136f-4bf4-9d90-d149b4759f50)

This is a step-by-step guide showing how to make a 3D model version of the Tomb Raider 2013 logo in Blender 2.8
It requires no prior knowledge of Blender, but if you are interested in getting to know Blender better, then the developer team's own [Introduction to Blender 2.8 tutorial series on YouTube](https://www.youtube.com/watch?v=MF1qEhBSfq4&list=PLa1F2ddGya_-UvuAqHAksYnB0qL9yWDO6) is a fantastic place to start.

Things you need for this tutorial:

- Blender
- the font for the logo

**BLENDER**

Each version of Blender conveniently has a portable version alternatively to the common installer version, which is incredibly useful if you want to use different versions of Blender simultaneously on the same machine (or generally prefer to not install things whenever possible). You can find every version of Blender, portable and installer, here: [Blender's index of release](https://download.blender.org/release) (the portable versions have the file extension .zip and the installer versions have the file extension .msi)

For this tutorial we are going to use the latest version of Blender, which is currently 2.81a

Blender 2.81a - [Installer Version](https://www.blender.org/download)
Blender 2.81a - [Portable Version](https://download.blender.org/release/Blender2.81/blender-2.81a-windows64.zip)

**FONT**

The font used for the original Tomb Raider reboot logo is Gotham Ultra by Hoefler&Co. type foundry, but we are going to substitute Montserrat Black, a popular Google font by Julieta Ulanovsky, because it is very similar to Gotham and free. You can [download the font from FontSquirrel](https://www.fontsquirrel.com/fonts/montserrat).

Comparison of Gotham Ultra and Montserrat Black:

![pYdBq2Dl](https://github.com/user-attachments/assets/1da9b925-86e3-4a7f-93f6-1d0611696501)

Pretty similar, no? (just ignore the M :P )

![JNMrbGX](https://github.com/user-attachments/assets/4b1ae820-7c73-4651-88ac-a5c752157cf1)
![GwnrU1T](https://github.com/user-attachments/assets/1cfb7a7e-453f-453a-a129-f81b0548325f)

Open Blender and once you got the splash screen out of the way (by hitting ESC or simply right-clicking your mouse outside the splash screen) this is what you see:

![rApjrbYl](https://github.com/user-attachments/assets/15fb2b62-d945-4c6f-a767-b175f077629b)

We don't need any of those things, so we select everything by pressing A and then delete by pressing X.

![2xdzLjY](https://github.com/user-attachments/assets/13bfdf8b-f10e-45d7-8952-954bda8777e2)

Now switch into top-down view by either pressing the Z-Axis in the upper right corner of the window (or by pressing Numpad 7) and add a Text object:

![vyfophll](https://github.com/user-attachments/assets/44ab2831-82fb-4b52-aa73-7ced4aacd27c)

![4m08Uhp](https://github.com/user-attachments/assets/73849a43-c2c3-4edb-acfc-6d1e937988f6)

Next go into Edit Mode by hitting TAB - you'll see that the Text object now has a cursor and you can edit the text.

![eqJzEcKl](https://github.com/user-attachments/assets/02cb7743-77dc-4145-949b-2ebc3621b1ea)

When you are done, switch back to Object Mode by pressing TAB again and then select the Text Properties menu on the right. We need to adjust some values in the highlighted sub-menus.

Shape:

![eAREu0N](https://github.com/user-attachments/assets/5b5d94f9-01ab-4cdd-84ba-189669660467)

The Resolution Preview U determines the polycount and vertex density. The default value is 12, but since we are making a model for a fairly old engine where every vertex counts I suggest decreasing that value to 5.

Font:

![VMugWai](https://github.com/user-attachments/assets/1e20d0c7-4871-4c77-aa60-551021fa0df5)

Here we can select our font (click the folder icon and select Montserrat Black) and set the size (10.000)

Paragraph:

![F78UaXJ](https://github.com/user-attachments/assets/c107dd0c-2434-4157-a79d-a1365f1c3956)

Here we can position the text (Center and Bottom Base-Line), increase letter spacing slightly (1.100), and adjust line height (0.700)

Geometry:

And last but not least we are giving the text depth by adding an extrude modifier and a bevel:

![F9NRHK7](https://github.com/user-attachments/assets/0a725290-8e70-4df1-bf07-0c050036ff5c)

I've set the value for Extrude to 0.5, but suggest you adjust that value to your liking. You can rotate the view freely by pressing and holding the middle mouse-button (scroll-wheel) or selecting one of the axes in the upper right corner of the window to take a look at the model from the side.

For the Bevel I've picked the value of 0.2. You'll notice that adding a bevel increases the width of the letters. To counter that and get the letters back to their approximate original size we change the Offset value to -0.2.

Resolution controls the subdivisions the bevel has - that is, whether it is a hard chiseled edge or smoothly rounded curve. We are going with a chiseled look and set the resolution to 0

Now We're almost done with the modelling part. What remains is converting the text to an actual mesh and clean it up a bit. 

**This is a good place to save your work**and keep the file as starting point for any other logos you would like to make in the future, because at this stage nothing is finalized yet and you can freely change the font and add all kinds of modifiers - to warp the text for instance.

![JVkfiob](https://github.com/user-attachments/assets/7782bab3-b4ed-4e70-b3d9-09a80f6cac01)

![O5bQPT6l](https://github.com/user-attachments/assets/1aaa0c23-5ef5-40f8-808d-22b5d6aafa8b)

![wR0OT5p](https://github.com/user-attachments/assets/5e904d4b-849c-48f5-bb80-5980b11aaec6)

If you look at your newly created mesh in Edit Mode (TAB to toggle between Edit Mode and Object Mode) you'll see it's a bit messy.
To fix that select the Face menu and then Beautify Faces:

![8JXc0FSl](https://github.com/user-attachments/assets/0bb7e7fb-26be-4681-9046-203cda6446eb)

Next step in our clean-up is to remove double vertices:

![OT7yf5ql](https://github.com/user-attachments/assets/176214ae-38cc-45ca-9532-44443823a439)

![Jrdaxzr](https://github.com/user-attachments/assets/94c35d9e-686b-494b-8e79-de18189cae55)

Now we need to rotate the mesh by -90° or it will be lying down when you import it into Tomb Editor.
First make sure that your cursor is in the exact center of the grid like in the screenshot below, because this will be the pivot point around which the model rotates. If the cursor is off center hit Shift + C to remedy that.

![xr0xP5rl](https://github.com/user-attachments/assets/96f064f5-0be4-4ee6-b46d-1a3c38b367ef)

You need to be in Edit Mode (TAB) and also have switched to side-view (with Numpad 3).
Now either use the rotation gizmo and hold CTRL while rotating to rotate in 5° steps, or simply type R-90 on your keyboard and confirm with ENTER.

![gUOMWE9l](https://github.com/user-attachments/assets/ee456dd4-5b7b-4333-88e2-555508fcea60)

7. (optional) deleting the backside of the model

A potential final step would be to remove the backside of the model to lower the polycount, but that depends entirely on whether you want to use the logo in a flyby that shows its backside.

But if you opt to delete the backside then enable X-Ray (with ALT + Z) so you can also select those vertices that are obstructed by the ones in the front:

![7XrAVBHl](https://github.com/user-attachments/assets/5db5329f-3693-42b6-bbee-6f265f48092f)

And that's it for the modelling part!

**- Part two will cover the process how to warp and curve text**

**- Part three will describe how to best uv unwrap the logo and how to apply a texture**