This page describes the initial process for using Glowmask Helper. This is where you should start if you plan on using it.

If you are already experienced with using library mods, this page may not be very useful for you.  
The process described in this page is also described in the [tModLoader wiki](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content#strong-references-aka-modreferences-expert).

# Before you begin

Before you start using a library mod, you should already be familiar with the basics of tModLoader modding and have a functioning mod.  

You should be using an IDE that you can easily work with and have decent C# programming knowledge, otherwise this process will be unnecessarily difficult.

# Setting up the mod reference

First of all, make sure Glowmask Helper is downloaded and enabled. If you haven't downloaded it yet, you can get it from the Steam Workshop.

Open your mod's `build.txt` and add a line with this text: `modReferences = GlowmaskHelper`. If you already have a `modReferences` line present, add Glowmask Helper to it by separating it from the other mod(s) with a comma, like so: `modReferences = OtherMod, GlowmaskHelper`  
This made your mod have a strong reference, or dependency, to Glowmask Helper, meaning it will be automatically downloaded along with your mod, and your mod requires Glowmask Helper to be enabled to load correctly.

This is all tModLoader needs to make the dependency work, but your IDE still has no idea what Glowmask Helper is and will give you errors and fail to build the mod if you were to start implementing the cross-mod content now. The rest of this guide is dedicated to that.

# Getting the DLL file

Your mod's C# project has a list of dependencies that facilitate coding with them, allowing your IDE to autocomplete your expressions and warn you if there's an issue with the dependencies.  
These dependencies are accessed in the form of a `.dll` file, so let's get one for Glowmask Helper.

Open tModLoader and navigate to Glowmask Helper's More Info page, under Workshop > Manage Mods and the question mark icon on the mod. On that page, press the Extract button.

![Glowmask Helper's More Info page, with the Extract button highlighted](https://github.com/user-attachments/assets/045b8e7e-3214-4960-8ebb-3d8d84242d54)

You now have, besides a decompiled copy of Glowmask Helper, the DLL we're looking for. By default, it's stored in `Terraria\tModLoader\ModSources\ModAssemblies`. (If you're using the preview version of tModLoader, replace `tModLoader` with `tModLoader-preview`)  
The file should be named `GlowmaskHelper_v[version].dll`, with "[version]" being the version of Glowmask Helper you have enabled. (e.g `1.0.0`)

# Adding the reference to the project

Some IDEs, such as Visual Studio, have a special interface for adding dependencies that can make the process easier, but there's also a way to add them manually that you can use if you're using a different IDE or if that's your preference.

## Adding the reference through Visual Studio

1. On the Solution Explorer, right-click the project file or the Dependencies item and select "Add Project Reference..."
    ![](https://github.com/user-attachments/assets/a46887b7-a024-474f-818b-98654affd297)
2. Go to the Browse tab and press the "Browse..." button at the bottom
    ![](https://github.com/user-attachments/assets/ffacc4b7-ee71-4be4-9911-e7d2f29d109d)
3. Navigate to the `.dll` file we obtained previously, select it, and press "Add"
    ![](https://github.com/user-attachments/assets/ebe29098-c754-43a9-8245-b5c11d91a3e7)
4. Check the box next to it and press "OK"
    ![](https://github.com/user-attachments/assets/a2c83260-bc90-4833-8709-8837171307e7)
5. Save the changes to your project, through Save All, for example

## Adding the reference to the project file directly

Visual Studio Code is used for this example, but the process should be very similar in other IDEs.

1. In the Solution Explorer, open the `.csproj` project file 
    ![](https://github.com/user-attachments/assets/eae7f3f2-2cfa-4366-9439-0bc0b161970f)
2. There should be an `ItemGroup` section in the file, but if there isn't, you can add it manually
    ![](https://github.com/user-attachments/assets/1dff7cbb-348f-4170-9165-f4753a8282e6)
3. Add the reference to the `.dll` file we extracted by writing the following in the `ItemGroup` (with correct filename):
    ```csproj
    <ItemGroup>
        <Reference Include="GlowmaskHelper">
            <HintPath>..\ModAssemblies\GlowmaskHelper_v0.1.dll</HintPath>
        </Reference>
    </ItemGroup>
    ```
4. This is how it should look now. Expand the Dependencies > Assemblies section and look for GlowmaskHelper in the list to confirm that it worked.
    ![](https://github.com/user-attachments/assets/e5da2f4c-6f7e-4865-88f0-cca7a66ae824)

# Finishing up

You should now have the mod dependency working correctly. Test it in-game to verify that's the case by enabling your mod while having Glowmask Helper disabled. tModLoader also lets you see the list of dependencies and dependents of each mod, so you can refer to that to check if everything is alright.

Now you are ready to use the features provided by Glowmask Helper in your mod!  
The next guide teaches you how to do so, so let's jump right into it: **PLACE LINK HERE WHEN IT'S DONE**