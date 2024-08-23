**Written by AkyV**

Made using Tomb Editor 1.7.1. pack (including Tomb Engine 1.4.)
Last update to TE/TEN: -

The short version of the tutorial (for a beginner, like you, I suggest accepting all the default values where available):
1) Download and install Tomb Editor program pack.
2) Create a new Tomb Engine project (i.e. game) with TombIDE program of the pack.
(The place of the project has nothing to do with the place of Tomb Editor program pack.)
3) Open this project in TombIDE, remaining on the Level Manager page after that. Create a new level map (PRJ2) file here, for this project.
This will also do these for the level automatically:

- create the basic script (see in TombIDE),
- do the main settings (the route to the playable level file etc.) properly (see in Tomb Editor),
- attach a basic WAD2 file for some useable Moveable objects and sprites (see in Tomb Editor),
- add a huge useable sound set (see in Tomb Editor).

4) In Tomb Editor program of the pack, add a texture set on Texturing panel. (For example, a classic good old TRLE one, like the one for Playable Tutorial Level, will work nicely for a test.)
5)Still in Tomb Editor program, texture the only one initial, big boxy room, also placing Lara object there. - That will be enough to try the level in the game.
Don't forget to save the changes.
6) Still in Tomb Editor program, hit F5 shortcut key.
This will convert this PRJ2 into a playable level (with TEN extension), also launching that level in the game - so you can test what you have just edited.
For more details, please keep reading. 


----------

Notes:
- As the title says, it is “only” a Tomb Engine (TEN) tutorial. Many aspects you need to know for this tutorial are specific Tomb Editor (TE), TombIDE etc. features.
So non-TEN features are only referred now, if it is necessary. And as much as I found it necessary. You need to also meet these features in other tutorials, for further details about them.

- Some related TEN features are only mentioned, but not discussed in this tutorial, because they belong better to (an)other tutorial(s).
Find another info source or be patient till those other tutorials are made.

- This tutorial helps you start building your very first level in your very first Tomb Engine project. I mean, we will make a hardly-edited very first room for this level now, so you will be able to start it in the game. – That should be enough to you to understand that how you can start building in Tomb Engine.
So now you won’t learn eg. how to edit room geometry, how to set the secret maximum number, how to add a name to an inventory item etc. Those are discussed in other tutorials, because they all happen AFTER starting the building.

-Some options or commands can be executed in several ways. I may not introduce all of the ways in the tutorial. (Using default keys are presumed.)

-Perhaps you understand this better in a form of [another tutorial](https://www.tombraiderforums.com/showthread.php?t=228100).

## Installing Tomb Editor

If you want to create levels for your Tomb Raider game with Tomb Engine, then you can’t use editors like DXTre3d, TRLE (winroomedit) or NGLE.
The one and only useable editor is Tomb Editor, the original (and currently: the only one) home of Tomb Engine.

So, first of all, you need to download and install the Tomb Editor pack on your computer.
It is available eg. [here](https://tombengine.com/) – but eg. [here](https://www.tombraiderforums.com/showthread.php?t=223846) you can find even older versions.

The default route of Tomb Editor installed is C:\Tomb Editor.
The contents of this main folder are:

- Tomb Editor program.
- Side programs dedicated to Tomb Editor: SoundTool, TombIDE, WadTool.
- Most of the files which are necessary to start a basic project and level for Tomb Engine. (But texture files for room faces must be find somewhere else. But this is still not necessary now, when you start reading this tutorial.)
- Other important files for Tomb Editor pack.

So when you have the Tomb Editor pack installed on your computer, then you are just ready to start building levels for Tomb Engine.

----------

Note:
After the installation, don’t forget to check sometimes if there is a fresher version of Tomb Editor pack.
If there is, then download it and install it on the same route where the pack was originally installed.

## Starting a new project

After the installation of Tomb Editor pack, you are ready to make your very first Tomb Engine project. (Level map file extensions are well-known as “PRJ” files, but do not misunderstand: what we call “project” now is not a level, but a whole level set – i.e. your current Tomb Engine game itself, which will be released when you fully made it.)

But where do you need to place your projects?
Well, NOT in Tomb Editor main folder – that is a place you usually never modify while editing.
I suggest placing all of your projects nicely collected in a so-called general project folder. This could be called eg. “My_Tomb_Raider_projects”, created manually. (I created it in Documents folder.)
Each project you make will be placed in its own main folder. Does it mean now you should also create manually a project main folder in the general folder? No, there is a TombIDE wizard which will do the whole project-creating procedure for you.

Projects are handled in TombIDE (TIDE) program, that is why the whole project-creating procedure is also being done there.
So start TombIDE.exe, and the panel of TIDE Start page opens up.
Click on “Create a new project” button now.
The first page of a new panel opens up (General Information):

- Let’s suppose the project you start now has the name of “Lara’s Newest Adventures”. So type it now here.
- Click on “Browse” button, find and select the general project folder.

After that, the little window in the middle of this first page shows that a subfolder in the general project folder will be created as the main folder of this project, having the project name.

- The engine type you choose now is naturally Tomb Engine
![1](https://github.com/user-attachments/assets/cd120358-8e87-469a-8629-d9c7109ce782)