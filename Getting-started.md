This page describes the initial process for using Glowmask Helper. This is where you should start if you plan on using it.

If you are already experienced with using library mods, this page may not be very useful for you.  
The process described in this page is also described in the [tModLoader wiki](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content#strong-references-aka-modreferences-expert).

# Before you begin

Before you start using a library mod, you should already be familiar with the basics of tModLoader modding and have a functioning mod.  
You should be using an IDE that you can easily work with and have decent C# programming knowledge, otherwise this process will be unnecessarily difficult.

This guide assumes you're using Visual Studio or Visual Studio Code. If you're using a different IDE, you should be able to work out how the process is done in your case, but nonetheless, let us know so we can update this page in the future to include it.

# Setting up the dependency

First of all, make sure Glowmask Helper is downloaded and enabled. If you haven't downloaded it yet, you can get it from the Steam Workshop.

Open your mod's `build.txt` and add a line with this text: `modReferences = GlowmaskHelper`. If you already have a `modReferences` line present, add Glowmask Helper to it by separating it from the other mod(s) with a comma, like so: `modReferences = OtherMod, GlowmaskHelper`  
This made your mod have a strong reference, or dependency, to Glowmask Helper, meaning it will be automatically downloaded along with your mod, and your mod requires Glowmask Helper to be enabled to load correctly.

This is all tModLoader needs to make the dependency work, but your IDE still has no idea what Glowmask Helper is and will give you errors and fail to build the mod if you were to start implementing the cross-mod content now. The rest of this guide is dedicated to that.

# Getting the dll file

TODO

Open tModLoader and navigate to Glowmask Helper's More Info page, under Workshop > Manage Mods and the question mark icon on the mod. On that page, press the Extract button.

<img width="1280" height="720" alt="Glowmask Helper's More Info page, with the Extract button highlighted" src="https://github.com/user-attachments/assets/b3e341ef-68be-49d2-8736-61718e6e16d7" />

MORE TODO
