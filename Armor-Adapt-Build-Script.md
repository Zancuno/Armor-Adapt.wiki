# What is the Armor Adapt Build Script?
This is the script that has to be added to an item for it to convert it's images with Armor Adapt. This script is stored within the `/armorAdapt` folder that is requested to be added to any mod that makes compatibility.

***

# What does the build script do?
The build script first checks to see if Armor Adapt is installed in the first place by checking a vanilla file to see if it has been altered. If it finds Armor Adapt is not installed, it'll either
> Generate the item per normal

> Re-generate the item in a state before Armor Adapt touched it if it did in the past

If Armor Adapt is installed, it'll read the instructions added to the item by Armor Adapt as instructions on how to construct the item with different images.

# Image Fallback Measure
The build script has been written in a way to do some emergency measures if alternate images are not found for the item that is being detected. The thought process of this fallback measure goes as follows:

**Do the intended alternate images exist?:**
> Yes: Use the alternate images

> No: Use species default images for Body Type

**Do the species default images for Body Type exist?:**
> Yes: Use the species default images for Body Type

> No: Use species default images

**Do the species default images exist?:**
> Yes: Use the species default images

> No: All measures have failed, use original item images.

***

# Build Script or Not?
While the build script is necessary for the item to convert with Armor Adapt, it may not be entirely necessary to add a build script to an outfit item. Usually this depends on what type of outfit item it is.

**Should use build script:**
> Clothing

> Armors

**Should not use build script:**
> Story NPC outfits

> Invisible outfits

> Costume outfits (like the barrel costume, hides a large portion of the player)

> Disguise outfits (turns the player invisible with `"hideBody" " true,` and uses that invisibility to either wear a costume or disguise that wouldn't normally fit the player)

> Developer Vanities (entirely optional)

***

# Setting up the build script
To add the build script to your items, first make sure you have the `armorAdaptBuilder.lua` in your files under `/armorAdapt/armorAdaptBuilder.lua` in your mod files.
![armor adapt folder location](https://cdn.discordapp.com/attachments/759560093192290304/889087184894849115/armor_adapt_folder_location.PNG)

Now open the item files for your outfits and add this line to the item's config (do not place at very bottom) `"builder" : "/armorAdapt/armorAdaptBuilder.lua",` and now you are set.
![putting the builder inside an item](https://cdn.discordapp.com/attachments/759560093192290304/889087218935791636/armor_adapt_build_script_inclusion.PNG)

This builder is made to not mess with your files at all and be safe to include in your mod, no items will break upon include this builder, and it'll also act as a reset button if Armor Adapt is uninstalled.

***