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

- The engine type you choose now is naturally Tomb Engine.

![1](https://github.com/user-attachments/assets/cd120358-8e87-469a-8629-d9c7109ce782)

Now click on “Next” button to continue the procedure on the next page of the panel (Extra Options).
I suggest changing nothing here. Which means level map files will be handled in a folder called "Levels", which is a subfolder in the main folder of the project. (I mean, this is the default place for level map files, and you, the beginner probably should keep it like this.)

Now click on "Create" button here, then look at the increasing bar at the bottom of the panel.
When the bar is at 100 %, then you get a message that the project has been successfully created.

![2](https://github.com/user-attachments/assets/165f5023-19eb-4444-9a2f-8a35a63ddfc2)

Click on the message - which closes this panel, so you will see TIDE Start page again.

The window of this page was empty so far, but now you can identify here this freshly-created project, in its row. (Later, having more than one project in TIDE, they will be all listed here, in their own rows.)

![3](https://github.com/user-attachments/assets/c7480a35-f631-4b2c-963a-2a560481c2fe)

And this project main folder has been also created on the selected route, with the basic contents a TEN project should have. (Including Levels folder - still being empty - in that default position.)

![4](https://github.com/user-attachments/assets/c295c48b-a103-48bd-8a05-5e5373f4180e)

So that very first TEN project exists at last.
If its row is selected (highlighted) on TIDE Start page, that naturally means this is the project you are actually working on in TIDE.
Double-click on that row (or click on "Open selected button" below), so the project opens in TIDE, you will be able to work on it. Each project opened in TIDE has more pages, now you can see its Level Manager page. (See the panel header which names the current project.)
Now click on the red arrow in the upper left corner of the page, to go back to TIDE Start page, closing this project now in TIDE.

----------

Notes:
- Use spaces only in the names which could be created even (or only) by the automatism of Tomb Editor pack. (Like “Lara’s Newest Adventures”.) But you’d better ignore them in other names, which can be created only by you. (Like “My_Tomb_Raider_projects”.)
This is true for any names using Tomb Editor.

- If you are sure that you are working on only one project currently, then tick "Remember project selection on next startup" option on TIDE Start page, just before opening this project there.
After this, each time when you launch TIDE, it will open not on Start page, but on Level Manager page of this project.

- If you refreshed your Tomb Editor pack (as I said above), then the freshest Tomb Engine version will be valid only for projects which are created AFTER this update.
So TEN projects existing at this update keeps the TEN version they have. That is why you need to refresh TEN version, one by one for each single existing project, after TE update: open the project in TIDE (like this one with "TEN New Project" name), and then click on Update button at the header of Level Manager page.

![5](https://github.com/user-attachments/assets/816f7530-d083-420a-8c41-32c1dc03ad8a)

- Below that red arrow you can find the side task bar of TIDE. If a project is open in TIDE, you will always see it, whatever page is just seeable here for that project.

  - The topmost four icons here is for this project. Click on one to open the given page of the project. From above: Level Manager page, Scripting Studio, plugin page (unavailable for TEN, which is not using plugins), Miscallenous Functions&Properties.
(You can change some parameters on Miscallenous Functions&Properties page, if you want, but it is not necessary now. I mean, the routes here are we have just defined, the default game icon works properly now, the splash screen image isn't defined here yet - but the game will run nicely even without it. Etc.)

![18](https://github.com/user-attachments/assets/be650b25-3a7c-48ae-841d-f107217247cf)

   - The lower icons are to open the programs of Tomb Editor, and the project main folder.
   - Click on "+" icon to add more icons to the side bar (even for non-related things like Word or Excel), or right-click on the icon to remove it.
   - Even if you customize the bar with the "+" icon, the bar will be the same for each projects of TIDE.

- If you want to rename a project of TIDE, then it is the recommended procedure for the proper execution (to have the proper name both in TIDE and the project main folder):

1) Select the row of the project on TIDE Start page.
2) Right click on it to open a menu panel, then select "Rename project" there. "Rename Project" panel opens up.

![6](https://github.com/user-attachments/assets/4cf8b65e-c41e-4505-9c79-a0c0e8c4490c)

3) Tick "Rename project directory as well" on the panel.
4) Write the new name on the panel, then click on Apply.

- If you want to delete a project of TIDE, then it is the recommended procedure for the proper execution:

1) Select the row of the project on TIDE Start page.
2) Hit Delete key to remove that row.
3) Now you can delete the main folder of the project (as usual).

- If you want to relocate a project of TIDE, then it is the recommended procedure for the proper execution:

1) Select the row of the project on TIDE Start page.
2) Hit Delete key to remove that row.
3) Relocate (cut/paste) the main folder of the project, on a new route (as usual).
4) Click on “Open a .trproj file” button on TIDE Start Page.
5) Select the file with TRPROJ extension, in the main folder of the project.
6) The project row is restored on TIDE Start page.

Naturally it is also the way to add an existing project main folder to TIDE, if it has never been in your TIDE yet. (Eg. a friend of yours gives you this folder.)
If that TRPROJ file is missing for some reason, then click on “Import project using a .exe file” button on TIDE Start page after the relocation, and select the PLAY.exe file in the main folder of the project.

- As you can see eg. on the image about Miscallenous Functions&Properties page, routes sometimes won't be described by the folder names. Eg. you can see a ProjectDirectory tag there. But it doesn't matter, these tags are the same as if the route were described there by folder names.