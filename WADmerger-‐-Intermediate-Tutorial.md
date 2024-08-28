**Written by EssGee and Jesse**

This tutorial is based on a translation of a German tutorial written by Daniel at Lara's Levelbase. Bedazzled (Tomb Builder) provided the English translation of the original document. We have revised the document and updated it with a substantial amount of additional information. The document should be read in addition to reading the documentation provided by Michiel (TRWad) - the author of the program.

![image](https://github.com/user-attachments/assets/aee6df33-8506-4bba-886f-a6590dd311ef)

# Chapter 1: Installation and Introduction to Wadmerger

Before we begin, the general question 'what actually is Wadmerger?' should be answered. Wadmerger is an efficient tool for creating and working on your own Wads - the "object pack" of each TR level. With it, you can copy objects from one Wad into another, delete objects, and add textures to objects. But Wadmerger contains much more - among other things a complete animation studio; with which one can change object movements. In the course of this first chapter, we will concern ourselves with this and all other features, but this should be sufficient for an introduction. This guide relates to the newest Wadmerger version 1,9 revision 7 A2 unless indicated differently, which is available for download from TRSearch Engine (current beta 1.98 beta 3). You also need to download the required VB Runtimes.

NOTE: During the evolution of Wadmerger, there have been several released versions that perform certain functions better than others.

- V 1.97.0.1002 and V1.98.0.103 handle extra statics slots.
- V 1.97.0.102 handles collision problems properly.
- V 1.96.0.1002 handles custom sound samples properly.

Nevertheless all lessons should be useable in previous versions starting from version 1.9 revision 5. Mostly they are updates with bugs fixed (programming errors removed). Also you need to download the example Snake Wad, and extract it to any folder, we'll use this wad later. Now let's get started.

First unzip the VB Runtime files to a temporary directory, and run the install program. Now create a directory named Wadmerger on your C: drive (or wherever you choose to place it), and extract the zipped Wadmerger files into it. Now run Wadmerger by opening this folder, and double clicking on the Wadmerger icon. When you start Wadmerger for the first time, the settings window will show. This only shows the first time, but you can access it by selecting Options (The spanner icon) in the main window.

## Settings - Folders

You can set the default locations of your WAD folders. Use the browse buttons to point to the desired location.

Wad Folder: The default Save path

Original Wad Folder: The default Load path

Wadmerger can export objects from earlier TR Games. Here you can select the default location. There are 3 paths highlighted in red. These need to be set in order to make Wadmerger work properly if you are extracting moveables from TR1, 2,3, 5 wads:

### Samples folder
When saving objects from other TR games, the samples must be saved too. This must point to TRLE\sound\samples (where TRLE is the place where you installed the level editor). The TR2 and TR3 sound file must point to the main.sfx file location. If you want to use TR3 wads a lot, you must set this. If you load levels from the CD, you can point it to the CD too. When you click 'browse' a dialog will show that needs to load main.sfx. It will be opened when saving TR2/3 levels. This file can be found in the data folder on the game disc.

### Example
If you have the CD-ROM drive as D and you run TR2/3 from CD, insert the CD and choose the browse button after the filename. Go to the cd and open data\main.sfx. When you load a level, make sure the CD is in the drive so it can be loaded. After loading you can remove the CD safely.
Now we can take a look at the Wadmerger user interface more closely. One can divide the interface essentially into three areas: The red and at the same time most important part is probably the Wad preparation area. The function of all Buttons for this part are described below.

![image](https://github.com/user-attachments/assets/36ea7b9f-3900-44ff-a323-c2946a71c411)

## WAD Edit Section

### Load WAD

Click this Button under the left window to load an existing WAD that you want to work on. Click the Load Button under the right window to load a WAD, from which you can copy objects.

### Save WAD

With this Button you can save your edited WAD.

### New WAD

Click on this Button, so that you can build a completely new WAD.

### Load TR

With this Button one can load a TR level, (TR1-5). From which you can copy objects. NOTE: this function does not always work with custom TR4 Levels.

### Delete

Deletes the selected moveable or static object in the WAD you are editing.

### Copy

Copy the moveable, static or sprite you selected on the right to the left list. Should you already have the object in your WAD then you will be asked whether you want to overwrite it. Choose 'Yes' if you want to replace the object with the new one. Shift + Copy: With this Keystroke an object can be copied into another Slot. A dialog will ask you for the new slot name. Choose a new slot from the Drop-down list. Note: You cannot copy a static object into a Moveable slot using this function.

### Rename

Use this button to rename an existing object into another Slot. A dialog will ask you for the new slot name. Choose a new slot from the Drop-down list. Note: You can only rename a Static object as another Static slot, or a Moveable into another Moveable slot using this function.

### Import

Will show a dialog to load a moveable and add it. Theoretically the recognised file extensions are *.trwad, and *.mqo. but this function is not currently implemented.

### Export

Will show a dialog to save the selected moveable to a file. Theoretically the recognised file extensions are *.trwad, and *.mqo. but this function is not currently implemented.

### Add Texture

Will show a dialog to load an image file and add it to the texture data. You can use it in your own objects (with Strpix). Image size limit is 256x256 pixels.
Note: you can only add textures to a moveable object mesh in Wadmerger. If you want to add textures to a static object create a temporary wad with your static object and a dummy moveable item. Use the dummy item to add a texture and apply the texture(s) anywhere on the moveable. Save the wad, open it in Strpix, and then apply the new textures to your static object. Now save the wad in Strpix and transfer the static to your working wad.

### Empty

Will make this moveable or static empty. It will be invisible in the game. You must use this on SKIN_JOINTS when using TR1-3 outfits else TR will crash.

### Create new

Create a totally new Moveable object. You will be asked to select a new Object ID. Choose a suitable Object slot for your new object from the Drop-down list. After creating it, the object will be empty. In the animation editor you can add meshes to it (meshes can be created using Metasequoia and StrPix).

### Make Shatter

Use this button to create a new shatter item. This function creates flat shatter walls and windows. Using the Shatter Wizard - select a suitable height for your object. Load a suitable texture to cover the chosen area. Click Build, and a new Shatter Item slot will be created in your Wad.
We will turn now to the Object Edit Section.

### Object Edit Section

This consists of only a few Buttons. In the dark grey Preview window the selected object is displayed. You can rotate the object by holding click over the preview window. Use the Left and Right Arrow keys to rotate manually, and the Up and Down Arrow keys to zoom in and out. The following is an explanation of the four buttons in this section:

### Disable Collision

This Button deactivates the collision of an object, so that Lara can travel through it.

### Enable Collision

This Button activates the collision of a moveable object, so that Lara cannot travel through it. Hold Shift while pressing this button to recalculate collision on a static object.
Create Normals (Button not in current version)
This Button is deactivated and has no function; it may be used in one of the future versions.
Clear (Button not in current version)
With this Button an empty Mesh replaces a Mesh from the list.
We come now to the last part of the user interface, the included editors. The following is a short explanation of them:

## Included Editors

### Sound Manager

With this editor it is possible to add missing sounds to a WAD. Save your wad before AND after using the sound manager. In the latest beta version you can use this editor to simply delete sounds simply by unchecking them. This function was not available in earlier versions.

Note: If you add sound banks to your wad with Sound Manager, some sounds have a default chance value other than 0 that is entered. This means the sound will not be played every time it is cued from the animation. For advanced sound editing to correct these and other types of sound problems you can use Pcwadsfx, Screamer, or SFX Manager.

### AI editor

The AI editor makes it possible to work on the intelligence of opponents from other TR games so that they function in TR4. It is however somewhat complicated to use. This editor is rarely used and you can perform similar functions using the main Animation Editor. So it will not be discussed for now.

### Switch Manager

With this editor one can use switches from other TR games, such as the small pushbutton from TR3, which was not in TR4.

So for example, if you are using the Small Push Button in your wad, open the Switch Manager, select Small Push Switch from the OCB 2 drop-down menu, and click Save. Then save your wad. Whenever you place a push button in your map assign an OCB value of 2 to it. In game, Lara will now perform the correct 'push button' animation. You must also check that your Lara animations include the necessary animations for these special switches.

### Sprite editor

Flames, ropes, smoke and frames are created using sprites. Most of these are stored in the DEFAULT_SPRITES object. However, there are also 2 other sprite objects 'MISC_SPRITES' and 'SKY_GRAPHICS'. These objects are a list of textures. If you select a sprite, you see them in the 3D window. You can edit them by double clicking the 3D window or clicking 'Sprite Editor'. You must select a sprite before you can do this. A new window will show. It has a list of all textures available. You can use the Add and Remove buttons to add/delete textures to this sprite. But remember that removing textures from the default sprites or sky graphics can look strange in game (for example, the rope looks like steam). Until a way is found to use the remove and add functions they are disabled. To edit a sprite, select a texture number. The sprite will show up in the window. You can load and save it to a bitmap. If you import a bitmap it doesn't have to be the same size, but the maximum size is 256x256. Many sprites are stored in DEFAULT_SPRITES. For example, the rope textures are texture 16. Also flames and steam are stored here, but they will look different because the colour and shape is created by the engine and can't be edited in the Sprite Editor.

Here is a list of known sprites:

0- Flame Emitter/ Underwater blood/ smoke
1- Flame Emitter / Underwater blood/ smoke
2- Flame Emitter / Underwater blood/ smoke
3- Flame Emitter / Underwater blood/ smoke
4
5
6
7
8 - when lara jumps from a high point in the water, this sprite appears as water
9 - when lara walks in the water this sprite appears around her feet
10
11- Shiny, glow of electricty arc
12
13- Underwater bubbles
14- Underwater Dust
15
16- Rope
17- Jeep 'R' for Reverse
18- Jeep 'D' for Drive
19- Unused, can be used for the Shadow Sprite in conjunction with TREP
20- Unused, can be used for the Shadow Sprite in conjunction with TREP
21- Unused, can be used for the Shadow Sprite in conjunction with TREP
22- Unused, can be used for the Shadow Sprite in conjunction with TREP
23- Unused, can be used for the Shadow Sprite in conjunction with TREP
24- Unused, can be used for the Shadow Sprite in conjunction with TREP
25- Unused, can be used for the Shadow Sprite in conjunction with TREP
26- Unused, can be used for the Shadow Sprite in conjunction with TREP
27- Unused, can be used for the Shadow Sprite in conjunction with TREP
28- Flame_Emitter 3/Lightning Conductor Sprite. The colour of the bolt depends on the amount of white in the sprite ie: very light-very light blue...very dark, darker blue.
29
30
31- Lensflare
32
33

## Top Toolbar Section (listed in order from left to right)

### Options

Displays Options screen. You can set-up the folders from TRLE and change skins in it.

### Use Smartcopy

If it's checked SmartCopy is used. If it's unchecked, SmartCopy is ignored. SmartCopy will help you when you copy objects that can use more then 1 slot (like DOOR_TYPE1, DOOR_TYPE2). With smartcopy enabled, doors, switches, animatings, trapdoors, pushables and quest items are not copied to the edit wad with the same ObjectID. SmartCopy looks in the edit wad if there are any DOOR_TYPEx slots free. It will copy the object to the first free slot. If no slots are free, a message will warn you that you have reached the limit of available slots for that type of object. This makes it easier to build a WAD with doors and switches from many other wads since mostly DOOR_TYPE1 is the first one and you will always get messages if you want to replace it.

Turning off SmartCopy can be useful if you are adding static objects and wish to replace a current static slot with a new object.

### Moveable

Displays the moveables in the list

### Static

Displays the static meshes in the list

### Sprites

Display the sprites in the list.

'A' button: Add Anim Button (unmarked but present in V1.97A2)(visible as 'A' button in Version 1.98.beta3)

Used in conjunction with wads that are created for exporting specific object animations. Displays the list of object animations that have been added for export from the wad. (see animation section for more detail)

### About

Display the about dialog. It contains the names of the people working on Wadmerger (including the skins and documentation).

## Exercise for you to try

We will now try editing a Wad in practice using the standard supplied editor wads.

Click the load wad button under the left hand window - a new window opens displaying a list of your wads (Program Files\Core Design\TRLE\Graphics\Wads). Click on the tut1.was listing. Now click load wad under the right hand window but select the city.was file. Expand the list by clicking on the small square with a + sign next to the city.was name Scroll down the city.was list and click on the SAS now click the <<COPY button you have copied the SAS object into the tut1 wad. Now click on the Teeth Spikes in the tut1.wad and click on "< < DELETE" and confirm if necessary. The Teeth Spikes should now be deleted from the Tut1 WAD. You see WAD editing is not so difficult after all. This should be sufficient as an introductory chapter, but you should practice copying, renaming, deleting and overwriting objects in a WAD, ready for the next chapter.

![image](https://github.com/user-attachments/assets/d8c5a7a9-4f2d-43dd-84f3-e5e94bb48789)


