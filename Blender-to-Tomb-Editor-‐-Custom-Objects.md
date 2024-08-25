![image](https://github.com/user-attachments/assets/7bd206ed-70bb-4755-8f34-0c6f10a3e46f)

Hello and welcome! This is a beginner friendly tutorial on how to create models with Blender that are optimized for level building with Tomb Editor.

Things seem to be moving quickly at the moment as tools get further developed and new features get added - I will try to keep this thread up to date if there are any major changes to what can be considered a good workflow.

UPDATE: The glorious TombEngine (TEN) has finally been released and while this tutorial will mainly focus on creating objects for TEN I will also try to point out where the workflow for TEN and TRNG (TombRaiderNextGeneration) differs, so you will finds part of the tutorial marked with TEN only or TRNG only.


If you are a complete beginner at modeling and Blender, then the developer team's own [Introduction to Blender 2.8](https://www.youtube.com/watch?v=MF1qEhBSfq4&list=PLa1F2ddGya_-UvuAqHAksYnB0qL9yWDO6) tutorial series on YouTube is a fantastic place to start. It briefly introduces you to all of Blender's tools and functions and gives you a general idea of what is possible with Blender.


# What you need

- Blender 4.0.1 for Win 8, 10 & 11 [Installer](https://www.blender.org/download/) /// [Portable ZIP](https://download.blender.org/release/Blender4.0/blender-4.0.1-windows-x64.zip)

- Blender 2.92 for Win 7 [Installer](https://download.blender.org/release/Blender2.92/blender-2.92.0-windows64.msi) /// [Portable ZIP](https://download.blender.org/release/Blender2.92/blender-2.92.0-windows64.zip)

Blender conveniently offers for each release both an installer and a portable version. The portable ZIP versions come in especially handy if you want to use different versions of Blender on the same computer. You can find all versions of Blender for download at [Blender's index of releases](https://download.blender.org/release/).

- [The WadBlender Addon](https://github.com/veeti512/wadblender/tree/experimental)

This addon allows you to open classic .wad files directly in Blender, which is exactly as convenient as it sounds.
See [this video by Bergus](https://www.youtube.com/watch?v=8LP4uLe9Onw), the author of the addon, how to download from GitHub and install.

Update: The plugin does not work with the current version of Blender, it requires [Blender v. 3.1.2](https://download.blender.org/release/Blender3.1/blender-3.1.2-windows-x64.zip). The link leads to the portable version. You just need it for importing the Wad. After you have imported the WAD you can simply save and open the file with the latest version of Blender to make you edits.

- [PixStr](https://www.tombraiderforums.com/showpost.php?p=4437814&postcount=1) - only relevant for TRNG

TRNG and the original Tomb Raider engines have a strict texture limit, especially for WAD objects - this limit is known as texture-info count. UV-mapped objects can blow up this count very quickly and PixStr is a good tool to check how much texture information each of your UV-mapped objects adds.
PixStr can load levels compiled with Tomb Editor. It does not render UV mapped models correctly, but you can inspect the texture pages of your level in detail. It's immensely useful for checking what happens to your UV mapped models upon level compilation, so you can try different ways of unwrapping to see which method adds the least amount of texture infos.

## Other links and resources
[Blender Manual](https://docs.blender.org/manual/en/latest/)

The Blender online manual. Note that you can also download the manual as either PDF file or HTML pages.

# Recommended Blender User Preferences and Add-ons
## User Preferences
You can access the User Preference Settings from the menu bar on top under Edit > Preferences

![image](https://github.com/user-attachments/assets/49968711-a61c-4f24-92a1-73ccd2f0c7a7)

Under Navigation enable Orbit Around Selected. This will make Blender always rotate view around the actively selected object.

Blender should by default save your preferences automatically. If it doesn't, you can click the small menu icon in the bottom right corner and enable Auto Save Preferences, or save your changes manually.

## Blender Add-ons
The Blender download comes with many optional addons that you can enable. There are a few often recommended must-haves that will expand and improve Blender's default tools greatly.

We'll enable only those that are directly useful for modeling and texturing, but there's a lot of other magnificent addons helping with all kinds of tasks; from texture painting, to animations, to video editing, so it is definitely worth taking a closer look at all the addons yourself and see what else suits your needs. You can usually find tons of info and tutorials about each of them on YouTube.

While still in User Preferences navigate to the Add-ons. In the drop down on top of the window you can choose the category:

![image](https://github.com/user-attachments/assets/4d95a192-06c1-42c9-be17-45df30f7c970)

We will enable Add-ons of the following categories:

### Interface:
- Copy Attributes - this allows you to copy rotation, location, scale, etc from one object to another.

### Mesh:
- Auto Mirror - cuts your model in half and mirrors it; great way to symmetrize a model quickly.
- Edit Mesh Tools - expands Blender's mesh editing toolset with essential functions like Edge Offset, Multi Extrude, and many more. [Here's a video](https://www.youtube.com/watch?v=-AuhTsKW68Q) showcasing what the addon can do. The Scottish (?) accent is probably a challenge for non native speakers, but I think even if you don't understand half of what he's saying you still get a good idea of what the addon is capable of. hopefully 
- F2 - expands Blender's face creation toolset.
- Loop Tools - a powerhouse of an addon. [YouTube vid](https://www.youtube.com/watch?v=W2MjvKy1yCo) for a quick overview.

See the screenshot below where you can access all of the above mesh tools:

![image](https://github.com/user-attachments/assets/77d48451-e9b7-48c0-8cc1-d899a2a5c7ce)

### Object:
- Bool Tools - [YouTube vid](https://www.youtube.com/watch?v=3ZQpO9HMhjQ). You can find the Bool Tools in the same location as the above mesh tools, but you need to be in Object Mode to use them.

### UV:
Magic UV - expands Blender's UV-mapping tool set.

# Importing Wad objects into Blender
