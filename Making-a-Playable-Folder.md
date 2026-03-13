**Written by George Maciver and edited by Klona**

Putting together a playable folder is simple and recommended. It means anyone can download your game and simply unzip it, click and play. This is how you do it.

# Automated TombIDE Method
TombIDE, which comes with the Tomb Editor set of tools, organizes your level folders and can create a complete archive with all necessary files to play the level.

After opening your project, click on the TombIDE icon on the top-left corner.

<img width="376" height="223" alt="image" src="https://github.com/user-attachments/assets/9af01bc7-9db6-4994-902a-fa5b1dedf2d8" />

Select the option to create the archive.

<img width="392" height="210" alt="image" src="https://github.com/user-attachments/assets/34abc4d7-981d-4d5e-bab9-a70acbca7fc0" />

You will get an option to add a readme text to it.

<img width="784" height="589" alt="image" src="https://github.com/user-attachments/assets/d23aef2d-6775-471d-832c-8e129aea8b62" />

When done, click on the Generate Archive button and select where to save it.

# Manual OG TRLE Method
First make a new folder on your desktop and call it whatever you like. Inside create two new folders named data and audio. These two folders must be named exactly the same as the data and audio folders in your TRLE folder. It has been known for audio folders renamed as Audio to cause problems as the game engine couldn't find the audio tracks to play in game.

Place all your game audio music files into the audio folder in your new folder. Put your TR4 level files into the data folder along with your logopak file and title.TR4 file. Without the logopak and title TR4 your game will not work.

In the main root folder you need the two DAT files, English and Script, the load.bmp, the tomb4 exe and the tomb_NextGeneration.dll, all of which can be copied from your TRLE folder. You can also put your Readme text or doc file in here as well.

Note: use the tomb_NextGeneration.dll you used to build and test your level. Do not use any other version even if there is an update available. If your game is working and it has been tested and it is all working, there is no point whatsoever in changing or updating this file. If you do change this file you must retest your entire game again to ensure there are no new bugs.

![image](https://github.com/user-attachments/assets/cf4002b7-5180-4ec5-95d0-66af74fdded8)

When first playing a new game, the Editor will create files, such as bass.dll, LastExtraction.lst and Slot_Flags_0x32. These files should not be included in your release package as they are created by your machine for playing on your machine and may not be compatible with other machines and other operating systems.
Now we need to create a Setup exe for your players. Right mouse click on the Tomb4 exe and select Create Shortcut.

![image](https://github.com/user-attachments/assets/7c14df05-2a19-4eb5-8622-06665fc6172d)

This places a shortcut to the Tomb4 exe in the same folder.

![image](https://github.com/user-attachments/assets/b6639814-5aa6-4835-bc0e-d539c0da6cf2)

Now rename this Shortcut to Tomb4 file to Setup. Then right mouse click on it and select Properties.

![image](https://github.com/user-attachments/assets/cac04892-cc18-4861-a90f-94adf5fb8599)

Go to the Shortcut Tab if you're not already there and you should see Target highlighted.

![image](https://github.com/user-attachments/assets/f715713e-238d-4c17-8744-3de2ee87e16b)

After the inverted commas at the end of the line after Tomb4.exe" first type a SPACE and then
-setup as in the illustration below. You must have a space and then the minus sign and then setup or it won't work. Once that's done, click Apply and OK.

![image](https://github.com/user-attachments/assets/b05267c5-4933-40f3-afb5-2d829d44d95f)

Now you can test your game by clicking the setup exe to set your screen resolution and other in game requirements, then the Tomb4 exe to start your game and ensure it all works.

Afterwards, you will notice that the LastExtraction.lst, bass.dll, and possibly other files will have appeared. These files are not necessary in the download and should be deleted as they will be automatically created by players' machines when the game is first started. The important files are your audio folder, your data folder (including the title.tr4 and uklogo.pak), your english and script dat files, the load bmp image, setup, tomb4.exe, and the Tomb_NextGeneration.dll you used to build your adventure. Before releasing, download your own final game package and test it.

![image](https://github.com/user-attachments/assets/92398dfc-e0ef-43ba-960f-a51ae761b2f5)