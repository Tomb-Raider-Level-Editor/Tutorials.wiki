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