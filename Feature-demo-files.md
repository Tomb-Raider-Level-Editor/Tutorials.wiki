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

## Diary and Images

Download: [Diary_Images.zip](https://github.com/user-attachments/files/16734529/diary_images.zip)

![image](https://github.com/user-attachments/assets/a4a53797-c420-4e57-8f70-4053867e5061)

This sample shows how using Diary object (Picture A and B) and how showing images in game (Picture C and D).

With Lara's diary you can show texts and images formatted in different ways.
You can also add new pages using some flipeffect triggers, to keep the diary updated with the progress of the adventure.

To enable and customize diary you have to use the new script command named Diary=.
You can choose windows fonts to use, colors and layout about position of text frames and image frame.

About images, there are two different kinds of image: the pop-up images (picture C), where the image covers only a little side of screen while the game goes on, and the overlapped images (picture D).
The overlapped images usually will cover whole screen and (always) the game will be frozen until the image remain on the screen.

In this sample it's important read the "read_me.txt" file because there are some news about installation of .bmp images.
The .bmp images used by trng have to be copied in PIX subfolder of TRLE folder and they must be in bitmap RGB format with names like "image1.bmp", "image5.bmp" ect.

Remark: some images in this sample are in jpg format to reduce the size of zip file. You can translate them in correct bmp format simply extracting the converter.exe utility in same PIX folder of images and the launch this converter.exe utilty.
Also in your level you are free to add this utilty to develope images in jpg format but giving an easy way to final players to reconvert them in bmp format.

If you have TRLM 2009 you can play this demo simply adding this zip file in trlm with Add New Level command in usual way.

Don't consider the "install_level.txt" file you find in the zip file. It used only from Tr Level Manager 2009 to install correctly this level.

## Drones Plugin

Download: [SetupFiles.zip](https://github.com/user-attachments/files/16734536/plugin.setupsFiles.zip)
To import in Plugin panel of NG_Center, to use drones features in your levels.

Download: [Drone_Demo_ngle_project.zip](https://github.com/user-attachments/files/16734537/Drone_Demo_ngle_project.zip)
Source files (.wad, .prj, .tga, script.txt) to build drone demo level.

Download: [Installer of Demo Level](https://mega.nz/file/zsJGUBSa#HYAGQ186bWPj0xIwWv6VVBEepckzfDB2NLPzgHoagW0) 
To play immediately the demo. The setup will create a little trle folder with all needed files

Read now: [Drone Help + Tutorial for Demo Level](https://github.com/user-attachments/files/16734550/Drones.pdf)
It describes how drone works, its features and there is a description also about the building of puzzles of demo level.
(Note this help is also present in SetupFiles.zip and it will be available in Plugin panel of NG_Center program.)

![image](https://github.com/user-attachments/assets/e258c3e3-8311-4870-90ed-dede915596a8)

With a drone lara could explore some part of a level but the drone is also able to interact with many items.
It could pick-up keys or other little item (if you enable the magnet).

With some coding via script, the drone could engage triggers and switches, kill enemies and many other stuff.

There are three different views, (se left picures)

A view to see what drone is looking at (VIEW_CAM_DRONE), usually called FULL FPV (FPV = First Person View)

A view where you see also the drone and what it is looking at (VIEW_CAM_CHASE_DRONE)

A view where it is Lara to look at drone (VIEW_CAM_LARA)
This view should be engaged only in take off phase, when the drone is very close to Lara, of course.

In any moment it's possible swap between above three view modes with space bar (draw weapon) command.

Some features of this Drone
- The drone is foldable and Lara could pickup up it and brings with herself, in her bodybag.
- The drone use little batteries that, technically they are pickup items, so Lara could (and she should) pickup up and collect them, to have many flights.
- The drone is able to float over water and, for this reason, it could be picked also while it's floating on water surface.

## Elevators and Detectors

Download: [Elevator_Detectors.zip](https://github.com/user-attachments/files/16734554/elevator_detectors.zip)

![image](https://github.com/user-attachments/assets/205ab2cf-8fe7-4287-8be9-5d60541e3bb8)

This demo contains four projects to illustrate the usage of:

A) Stop and Go Elevator.
This elevator has no keypad, it runs endless up and down, stopping for some second for each floor, opening and closing the door byself.

B) KeyPad Elevator.
This elevator is more traditional. Lara enters and choose with keypad the wished floor, the door will be closed and the elevator will move to reach the wished floor.

C) Pointer Detector.
The detector is a fully new object for all tomb raider saga.
This work like an avanced radar to discover the position (north/south/east/west), height (up/down respect to lara) and distance in meter of some target.
In script you can set the target and working mode.
The pointer detector allows to monitor only a single target for time, but when first target has been picked up or killed, the detector can start to monitor another object of the list you typed in script.txt file.

D) Radar Detector
The main difference of Radar Detector respect that Pointer Detector, is that, with Radar detector you can monitor many targets in same time, if they enter in the range of distance you set in script.txt file

Remarks about Detectors:

1) The detector object is always in slot Quest1, usually used by Amulet of Horus.

2) If you want move Radar detector in your wad remember to copy also the MISC_SPRITES slot, because it contains some little sprites used to show the found items on the detector (those little blinking lights)

Read description of Detector script command for more infos.

Remarks about Elevators:

1) The "Stop and go" elevator, has invisble collision panels placed around it to avoid that lara may falls out.

There are two kind of invisible panels: the Animating1 and Animating1_Mip.

The difference is their size, the first has size 1x2 sector (2 is the height in vertical), while the other has a size of 1x1 sextor.


2) The "Keypad Elevator" has no moving door, while the "Stop and go" elevator has a fake (simulated) door using the animating2.

Read description of Elevator script command for more infos.

## Fish and Pirahnas

Download: [Fish_and_Pirahnas.zip](https://github.com/user-attachments/files/16734563/fish_and_pirahnas.zip)

The fish object is an emitter, like the locust emitter or little beetles emitters.
You place it in the project, set via OCB the number of fish you wish and then trigger it in game to emit the wished number and type of fish.

Plase, note this fish emitter is not really the same you saw in tomb raider 3 but it is a new object created by me (paolone) to reproduce behaviors alike that in tomb raider 3.
There are some difference between the trng fish and tr3 fish: with trng fish you can choose between four different kind of fish: pirahnas, clown fish, butterfly fish and angel fish.
You can set if the fish will work within a shoal or like single individuals.
You can choose also other behavior of fish: if they will be able to jump (temporary) out of the water, it they will attack lara or less ect.
Study the OCB for FISH_EMITTER object in the Reference panel of NG_Center program, in the "OCB List" section to know all available OCB values for fish.

![image](https://github.com/user-attachments/assets/c1f92244-a1ac-4235-b2cc-682f313a046c)

In this project you can find three demonstration about usage of fish: the first sample is for tropical unoffensive fish: butterfly, angel and clown fish will swim close to lara without injuring her.

The second sample show the pirahnas and they will injre lara, of course.
The pirahnas have beet set to work in a shoal.
The third example show some tropical fish in an aquarium. In this case you see also a way to build a litle water room (the aquarium) rounded by other dry rooms.
For aquarium fish I used the ocb value SLOW to get the fish compatible with a so reduced water space.

Try to find and walk on azure texture to enable the three different samples in this demo level.

Remark: in this demo you can find an example also about usage of graphical ammo counter, the swapping of horizont item and about the new still collisions.

## FMVs: Video Cutscenes

Download: [video_fmv_cutscenes.zip](https://github.com/user-attachments/files/16734573/video_fmv_cutscenes.zip)

Remark: follow the installation infos in Read_me.txt file you find in above zip file.

This demo has a big size (22 Mb) because it contains three FMV videos of about 1 minute for each.

Since the common usage of FMVs in game is easy, I tried to use this sample project to explain some little tricks to reach common targets about fmv management.

1) Starting a video at begin of Level

Remark: see Room0 for this example.

If you want have a video introducing the begin of a level, i.e. a video starting before of the level, you can see the example of first fmv. This fmv will be played before the level was visible.

2) Perform a change in game when a fmv has been completed

Remark: see Room0 for this example.

In most cases we use a video to illustrate some important facts happened in game, for this reason at end of the fmv we should set some change in game to give a sense to our fmv.

3) Play a video at end of current level and first of loading another level.

When you mean have a final fmv for your level and having the loading of next level immediatly at end of the fmv, you can follow the example in room 54.

## Fog Distance tutorial

Download: [Fog_Distance_Tutorial.zip](https://github.com/user-attachments/files/16734581/fog_distance_tutorial.zip)

From version 1.2.1.0 some bugs about fog distances have been fixed.
In this tutorial you can find many example and suggestions about correct settings for distance fog.

![image](https://github.com/user-attachments/assets/5d9a1464-caaa-4d9c-9812-4c3e91cbd0a7)

In the html file there are images with different settings (See pictures A and B).
There is an introduction also about new flipeffect triggers to create dynamic fog effects to simulate desert storm.

You can find also the info about how fixing the bug about excessive saturation of transparent texture with fog color (see picture C)
Using the new fixing you can remove that bug and so you can use freely the fog distance also in ambients with water (see picture D).

## Harpoon and Frog-Man

Download: [Harpoon.zip](https://github.com/user-attachments/files/16734616/harpoon.zip)
UPDATE! Download New [Frogman](https://github.com/user-attachments/files/16734620/frogman_new.zip) (with new fixed collision boxes)

![image](https://github.com/user-attachments/assets/23ecfd56-febd-4298-a032-a813cff33165)

From version 1.2.1.8 it's available the Harpoon gun of Tomb Raider 3 for Lara (picture A).
You can set the ammo number and type for harpoon with the Customize=CUST_HARPOON script command.
See also the script.txt of current demo.

In this demo there is also another news of 1.2.1.8 dll: the Frog-man enemy (picture B).

From 1.2.1.8 version you can also enable the beams of the Jeep (Picture C) or disable the beam of the sidecar. In both cases you can set these changes typing the OCB 1 in the jeep or the sidecar, while letting "0" as ocb these vehicles will work in common way.