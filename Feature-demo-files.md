**Written by Paolone**

# Sample Collection
In this page you can find all demos created to show new next generation features.

I suggest not only to play these mini-levels, but also to study carefully the source files, like script.txt and the project file of level ( . PRJ).
This is the easiest way to understand some complicated features of TRNG engine.

Remark: All demos have been developed only in source format (.prj and script.txt), for this reason you have to build script.txt copying script.txt and english.txt in SCRIPT folder, and then start NG_Center and click [Built] button.
Same speech for .prj files. Load the prokect in NGLE program and click on [Exit & Play] button.
If the demo contain two or more projects it's better using ngle only to perform an Output Wad, and when you created the .tom files for all projects, you can use NG_Tom2Pc.exe to load and built all .tom files of demo in same moment.

Please read always the Read_Me.txt file you find in all demos, some demos can work only from a given TRNG version.

## Animations with TRNG

Download: [AnimationTutorial.zip](https://github.com/user-attachments/files/16734453/animationtutorial.zip)

This file joins together a little level project with an html tutorial about creation of custom animations with the TRNG engine.

You find the tutorial in another zip file named "Help_Animation_Command.zip", within the (above) AnimationTutorial.zip file.

![image](https://github.com/user-attachments/assets/9cd28d74-86e1-4562-bdcc-bb89d4a19f6d)

A) In the tutorial there are many techinical informations about how tomb4 handles the 3d world and the animations.
In picture A you can see the relative 3d axis used in tomb4.
In this tutorial you find also a full list of State ids values used in tomb4, other to many suggestions about troubleshooting with Animation command and TestPosition command.

B) Most of example are only a tehorical descriptions of Animation or TestPosition command, anyway you can find in this demo also a working example of fighting skills for lara.
Using the (non very fine) animation you see in Picture B, in this level you can kill a baddy only with fists.

C) Many examples show how use the new TestPosition command, useful to detect when lara is in front of some moveable, to interact with it.
For example in Picture C you can see how to use the diagnostic messages of TRNG, to discover the critical values to type in TestPosition command to discover when lara is in the (from you) wished position.

D) A lot of example try to describe the usage of Animation command, and in particular way, how to set the correct ENV_ (ENVironment) constants to detect if the situation in game is valid to start your custom animation.
In picture D you can see when the ENV condition ENV_HOLE_IN_FRONT_CEILING_CLIMB is active.
Since, there are dozen of ENV conditions, I tried to concentrate my attemption only on more complicated conditions, trying to explain them with correct script command and images.

## Boats

Download: [Boats_new.zip](https://github.com/user-attachments/files/16734485/boats_new.zip)

In this demo you find rubber boat and motorboat in same level.
The motorboat has the light only because in its OCB has been set the value "1", but also with rubber-boat you can do the same, if you wish.

![image](https://github.com/user-attachments/assets/fe548daf-62be-41f2-a37e-2f2a363010f6)

Remarks:

1) This project has been changed respect that of 2008. Now there is no AssignSlot command in script.txt, and the wad has four new slots to host rubberboat and motorboat with respective lara's animations slot.

2) The bug about bad sound when lara swim underwater has been fixed but you need to use version 1.2.0.1 or higher to compile the script.txt of this demo.

## Cameras
Download: [Cameras.zip](https://github.com/user-attachments/files/16734495/cameras.zip)

This sample shows different ways supplied by TRNG to change camera modes in game.
You can look lara or enemies from different positions.

You should use default tga and objects (.wad) of Karnak level for this sample.

Remember to build script.txt: copy script.txt and english.txt in SCRIPT folder and then start NG_Center (or click on [Reload] button if it was already opened) and build the script.

All triggers for camera effects are placed on sectors with a texture showing a cat face.

Remark: This sample has been changed respect old version of 2008.
Now, at start, there are some new examples about usage of new flipeffect trigger: "Camera. Change camera mode with <&>Parameters for (E)time"
This method is more easy to build but it has the disvantage to don't allow to use it for enemys but only for Lara.

![image](https://github.com/user-attachments/assets/00c5358a-f24c-4efa-b1af-321554be2af8) 
![image](https://github.com/user-attachments/assets/a821edf4-fe06-45a9-87af-9767cbfe3b66)

A) First examples are about new SET_CAMERA feature.
With this method you can change the normal camera that follows always Lara, setting a different position and angle for it, so to look lara from a different position.
In picture A you can see lara looked from front/down.

B) In picture B there is another SET_CAMERA setting: lara will be looked from up/front position

C) In picture C it has been used the other method to change the framing of lara. From this example it will be used the method to force a real fixed camera you placed in the level, to follow lara, framing her from a given position.
In picture C you can see the fixed camera following lara from upstairs

D) In picture D you can see the effect named "Lara's Portrait", it has the same layout of Picture B but it has been get with old flipeffect Lara portrait and an external camera, while in B picture has been used a SET_CAMERA.
When you want frame lara it's better using the SET_CAMERA mode because it's more easy and because this method is more able to avoid obstacles (walls, ceiling, statics) than "Lara's portrait" effect.
We could say that the "Lara's portarait" effect is by then an obsolete method to look lara, since the new flipeffect "Change camera mode" + set_camera is more effective.

E) In picture E you can see the Enemy Portrait effect
This effect look the wished enemy in front and follow its movment from this position.
The camera could have troubles in very short spaces, for this reason I suggest to study very well when and where place this kind of effect.

F) In picture F you can see a "Matrix effect", the name borns from famous "Matrix" movie.
The camera turns fastly arond lara while she reamins still.
It could be a good way to show the skin of lara and in same moment the level scene.
I suggest to use the Matrix effect togheter with keyboard disabling to force lara to reamin still, because if lara is moving the resulting effect is not good but only a bit chaotic

G) In picture G you can see the "Follow-me camera effect" for enemies.
This camera works like the follow camera for lara but in this case it will an enemy to watched.
Remark: all effects have as target an enemy should be used only for few seconds, because until they are working, the player will have no chance to understand the position of Lara.

## Chronicles Objects

Download: [Chronicles.zip](https://github.com/user-attachments/files/16734504/chronicles.zip)

This project requires a dll with version 1.2.1.7 or higher.

From version has been added some objects of TR Chronicles adventure.

![image](https://github.com/user-attachments/assets/9272566f-d71d-46c0-b6e2-d005e5ffb43a) ![image](https://github.com/user-attachments/assets/1e1abc9c-2bc6-4c1d-bad9-7536bd532756)

In picture A you can see the tight-rope.
Setting the correct OCB values you can set the grade of ability required to pass over it: -1 for kids (lara cann't fall), 0 = standard like in TR Chronicles, 1 = Hard Mode, 2 = Very hard mode, 3 = impossible mode.

In picture B you can see the Guardian, named in some unofficial tools like Laser Head.
Placing the Guardian require some care, see the readme.txt file.
The Guardian shots green laser ray from his eyes: the laser kill lara immediatly.

In Picture C there is the Hydra.
She shots different energize balls (settable via OCB) and heart lara with her beak.

In Picture D there is the enemy sub-marine.
It moves in the water and tries to hit lara with a torpedo missile.

In zip file you find a playable level with all these new objects with all new sounds used by them.

## Collisions under TRNG
Download: [Collisions.zip](https://github.com/user-attachments/files/16734515/collisions.zip)

From version 1.2.1.5 there are new collision feature in trng.

Remark: if you are interested to the collisions, look also for the Miscellanous 2 demo in this page, where you can find the new bridge collisions.

![image](https://github.com/user-attachments/assets/26caa7bd-7d5e-4245-8aae-7195d6e4e8ca)

Now you can create invisible collisions in your level and, using this trick, you can permit to Lara to walk (Picture A) or climb (Picture B) on static and moveable objects.

Thanks to this chance we can also create a cabin like that in Picture C, where lara can enter, finding correct collision on all walls in spite it is hanged in the space and it has been made only with static objects and invisible collisions.

In the collis.wad file you find also a set of new objects: the collision panels.
They are a set of invisible panels (picture D) to integrate the room collisions created with the new "Collision. ..." flipeffects.

The new collision panels have own slot name in the wad: PANEL_BORDER, PANEL_MIDDLE, PANEL_CORNER, PANEL_DIAGONAL, PANEL_STRIP, PANEL_HALF_BORDER1, PANEL_HALF_BORDER2, PANEL_MIDDLE_CORNER.

With above panels you can create easily diagonal collisions and other detailed shapes.

For example in the cabin I used the invisible panels only to round the collision of the balcon, while the other collision have been created using the "collision" flipeffect triggers.

In this zip file you fin also an html tutorial about the new collision feature.