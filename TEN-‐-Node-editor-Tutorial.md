# Node Editor tutorial

Hi!

This thread will focus on everything about node editor! This includes: getting familiar with node editor interface, understand action/conditional nodes and how to use them, and any other tutorials created by either me or other users 

If you have suggestions or questions you can ask them on Discord (TRCustoms Discord server or TEN Discord server)

Table of Contents
- Chapter 1 - What is node editor?
- Chapter 2 - Understanding Volume Trigger window
- Chapter 3 - Understanding nodes
- Chapter 4 - Understanding nodes: advanced

Update log
- Added extra info in chapter 4 about conditional nodes and action nodes. (17.12.2022)

## What is node editor?

We will start of with an explanation of what is node editor.

Node Editor is a scripting graphical user interface which is supposed to be aimed for beginners with little to no programming knowledge. Kind of similar to Unreal Engine's blueprints or Unity's visual scripting interface.

Another benefit of Node editor is it was constructed similarly to TRNG's trigger window since each of the node is like a TRNG flipeffect trigger but the main difference is that **many nodes can be spawned in the same event set and connected to eachother** (more on that later) which can do a lot of stuff at the same time, pretty cool right?

All in all, an EventSet and the nodes you put in it are equivalent to TRNG's TriggerGroups and the triggers you put in it.

Node editor was released in Tomb Editor 1.6 and works for TEN version 1.0.2 and Tomb Editor 1.6 and up. If you use Tomb editor 1.5.9 and TEN 1.0.1 or below, you will need to update, the latest version can be found here: https://www.tombraiderforums.com/sho...=223846&page=4

There are several advantages and disadvantages to using node editor:

**Advantages:**

- It's quick to implement something very easy without written lua.
- very little programming needed.
- everyone can implement nodes (link to guide in the initial post) but you need lua knowledge.
- at the time of writing, there are a lot of action/conditional nodes provided.

**Disadvantages**

- You can't use it to program complex gameplay and complex effects (written lua will be required).
- can get messy if you have a lot of action nodes and don't "simplify".

However, despite the disadvantages, the beginner-friendliness and easy-to-use node editor still allows for making cool events and such!

next tutorials will focus on the interface and using the nodes. 

## Understanding Volume Trigger Window
This next chapter of the tutorial will focus on the Volume trigger window which is used for node editor (but also for lua function scripts)

The general layout of the volume trigger window looks like this (open the image on a new browser if you want to zoom in):

![user59950_pic16270_1686501783](https://github.com/user-attachments/assets/74b8a10a-8ba8-4d84-87a9-17f2846896b3)

There are a lot of buttons so let's break down the window bit by bit and explain what they mean.

We shall start with the **Event set** column:

![user59950_pic16272_1686501797](https://github.com/user-attachments/assets/591bf74b-ac8b-46fc-a2e2-417abd2f0260)

Event sets column is where all of your grouped events (or if you would like to call them: Trigger groups from TRNG) will reside, different sets will do something different depending on what you put.

**1 - this button will add a new event set**
**2 - this button will copy the event set**
**3 - this button will delete the event set**
**4 - this button will let you search for an event set if you have many event sets already added**
**5 - this button will unassign the event set so you can have the volume trigger be inactive**

**The top bar of the trigger volume window:**

![user59950_pic16282_1686501841](https://github.com/user-attachments/assets/06afdcaa-1855-4bfe-b6c4-72c0064b1876)

1 - Textbox to allow you to name your event set
2 - Tabs to trigger volume trigger in different situations:
- When entering = when Lara/moveable or any volume activator enters
the volume trigger
- When inside = when Lara/moveable or any volume activator is inside
the volume trigger (this will trigger every game frame and stop when
Volume activator is not in the volume anymore)
- When Leaving = when Lara/moveable or any volume activator is
leaving

3 - Switch between the modes, for now we will use node editor as this is the point of the tutorial. Level Script Functions are for functions written in lua in a file ( LevelFuncs.YourFuncName = function() )
4 - unassign lua functions.
5 - Searches for nodes in your window.

**The bottom bar of the window:**

![user59950_pic16279_1686501826](https://github.com/user-attachments/assets/976a65e7-b4ec-48a5-bac3-eba8bfbdf272)

1 - adds an action node to the scene
2 - adds a conditional node to the scene
3 - Connects the nodes if they haven't been already
4 - renames the node
5 - change the colour of the node
6 - Deletes the selected node
7 - deletes all of the nodes
8 - copy the lua function to clipboard to be pasted to the file (more on that later)
9 - activators (checkboxes, multiple selection), who can activate the volume trigger
- Lara - Wonderful Lara Croft herself
- NPC - Enemies
- Other objects - moveables such as animatings, pushables, traps etc
(but not enemies). You can specify which moveable can trigger
the volume trigger only - more on that later
- Statics - static objects
- Flyby cameras - Flybys (must have "Activate heavy" turned on in flyby
properties!)

10 - Call count - how many times should the event set be called (triggered) since it is a property of the event set. If the call count is 0 then it will called (triggered) infinitely.

**And last but not least! The scene itself:**

![user59950_pic16276_1686501813](https://github.com/user-attachments/assets/e2e9729d-9847-49c8-9845-91d28520fd20)
