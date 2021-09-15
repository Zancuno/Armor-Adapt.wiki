# Armor Adapt requires other mods make in-house compatibility for them to work with Armor Adapt.

# What is "In-House" compatibility?
In-house refers to the files being located in the questioned mods without the need of a third mod to bridge the two together. In regards to Armor Adapt, this means you add nothing to the Armor Adapt library but instead inside your own mod.

***


## Why in-house?
Armor Adapt is made to be safely installed and uninstalled at any time, although if compatibility was entirely inside Armor Adapt, it may conflict with some mods that patch the items of other mods. To prevent this, it is required to make in-house compatibility so it can play nice with other mods. Armor Adapt and its compatibility files are designed to be able to be included in the mod making compatibility without any negative impact to Armor Adapt being uninstalled. The files are made to be harmless and also reverses any changes Armor Adapt may make to the items if uninstalled, this way Armor Adapt can remain optional for use and other mods won't need to strictly require it.

***

# Step 1: The basics for a race mod
First you need to patch `armorAdapt.config` located in `/scripts/armorAdapt/` to add in your species. Templates are provided in the Armor Adapt files to make this easier. Which templates are used depends on what Body Type your species of the race mod falls under.

## Vanilla Body Type
This refers to any race mod that has the vanilla humanoid (plantigrade) body shape. These races must have almost the exact body shape of vanilla races and lack any head or body accessories that break the vanilla shape. If you have to modify hats to show horns, ears, or other head features, then they are not a vanilla body type. Only if a race mod has their species stay exact to the vanilla body shape, do they count for this (this means Penguins do not, and are the only vanilla species that breaks this rule.)

For Vanilla Body Type species, you patch your species into `vanillaBodySpecies` to add them to that list.

## Custom Body Type
This refers to any race mod species that does not follow the vanilla body shape. They usually have to modify hats or even have to do completely different artwork to have outfits match their body shape. This can include races that mainly stick to vanilla body shape but have things like ears, horns, or other head ornaments that break the vanilla outline. This also includes any races where their body size differs, have different legs shapes, or anatomy in general is overall different from vanilla.

For Custom Body Type species, you patch you species into both `customBodySpecies` and `supportedSpecies` to add them to the list.

***

# Step 2: File Organization for your species
Armor Adapt has a set standard due to vanilla and other mods to use images that represent both genders at all times with the exception of back items. Even if your race mod has no differences or the item has no differences between genders, you have to split your images into the two genders. `You do not need to make these changes to your base items, only the special folders for Armor Adapt needs this setup.`

Head items:
> Armor Adapt uses `headm.png` for male frames and `headf.png` for female frames, in most cases you need to simply take head.png and duplicate it to rename, although this does allow different gender images to be used with the exception that the mask.png image should work the same for both.
> Paste your `mask.png` file in with no changes

Chest items:
> Armor Adapt uses `fsleeve.png` for male arm frames and `fsleevef.png` for female arm frames. In most cases you just copy and duplicate but in some cases, like the novakid fancy outfit, there might be gender differences.

> `bsleeve.png` and `bsleevef.png` are the back arm counterparts that follow the same rules as fsleeve.

> `chestm.png` is used for male frames and `chestf.png` is used for female frames, this is pretty standard but if an outfit only uses "chest.png" because of no differences between gender, you will have to copy and duplicate for the Armor Adapt compatibility files.

Leg items:
> Armor Adapt uses `pantsm.png` for male frames and `pantsf.png` for female frames. If just "pants.png" is used due to no differences, you will have to duplicate and rename for the compatibility files.

Back items:
> Back items have no gender distinction regardless of any mod so `back.png` is used every time, no alteration needed.

***

Armor Adapt uses a special folder layout to function and it goes as follows:
`/items/armors/armorAdapt/<species>/<itemName>/<bodyType>/images`

`<species>` 
> is the name of your species internally (listed inside the .species file for the species) it has to be exact as the script uses the internal species name for the path.

`<itemName>` 
> is the item ID of the item in question, this using the internal name of the item (listed in the item file under `"itemName" : "itemName"`) and is used to determine the correct item for the images.

`<bodyType>` 
> is the alternate body type if any for the species. If the species does not have any alternate body types, you should put `Default`. If your species has several body types, you use this to have alternate images for the different body types in each folder, named appropriately. 

For more information on Body Types, see:
[What are Body Types and Why are They Used?](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F)

## Vanilla Body Type
For vanilla body shape species you need to simply add the folders with your item names under the "standard" folder. The body Type of your species will be "Default". Your species will also use the vanilla images pre-installed into Armor Adapt so no need to make the folders and work to copy vanilla assets.

## Custom Body Type
For custom body shape species, you need to add the folders with your item images under the species folder name matching the internal name of your species. Inside the species folder, you need to name the folders inside it after all of the outfit items your mod adds. If you made vanilla conversion items in your mod already then you need to copy the vanilla item folders into yours and replace the contents inside to match your species images. This will make it so vanilla items convert to your species' look. The same has to be done for the vanilla body species by making a species folder named "standard" and putting folders with your item names in it with the vanilla versions of the items' images inside their "Default" folders. The body type folders for your species will be "Default" if there are no other body types for your species (see above mention for link to that wiki entry) or multiple folders named after the different body type folders for your species. You then place the images for the item for all the different body types in the folders accordingly.

`If you so happen to have alternate armor images for your species to match the outfits of another mod, go ahead and get those folder paths set up in case the mod for those other outfits makes compatibility.`

***

# Step 3: Making species default images
`You do not have to have alternate images for every item in existence ready at once!!!` You can take your time to fill out your roster of artwork or leave the lack of alternate images for this step here.

### Setting up Defaults for Vanilla body species
You are already done, no need to do anything

### Setting up Defaults for Custom body species
You will need to make a new folder path in your files to set up the default images for your species in the scenario if alternate artwork doesn't exist for an item.
`If, in the case, you don't want items with no alternate artwork for your race mod's species to use the item's original images instead of default outfit images for your species, make the new folder path but do not put any images inside.`

The folder path goes as follows

`/items/armors/armorAdapt/default/<species>/<bodyType>/images`

`<species>` 
> is the internal name of your species stated before

`<bodyType> `
> is the folders for your different body types or "Default" if no extra body types exist.

`If you want the default images to be the item's original images instead of images you decided to be default for your race, skip the including of image files stated in these next steps.`

Inside the `<species>` folder you will put images that would either fit all body shapes or be a noticeable fallback measure if something goes wrong for your species. You will need in this folder (not inside the body type folders): `headm.png`, `headf.png`, `mask.png`, `fsleeve.png`, `fsleevef.png`, `bsleeve.png`, `bsleevef.png`, `chestm.png`, `chestf.png`, `pantsf.png`, `pantsm.png`, and `optionally a back.png`

`back.png` is a special case because for humanoid shaped mods, it is not needed because it would override the look of a backpack item if this image is added. This image is only mostly added if you are playing a quadruped or animal like race where the backpack wouldn't suit the appearance, in this case you can put a completely blank back.png to make all back items turn invisible when worn. Otherwise, there is no need for a back.png in your files.

All of these default images should be something you wouldn't mind seeing on a constant basis as they will trigger when you do not have the alternate images for an item ready yet.

### Inside the Body Type Folders

The body type folders follow the same method as above except the images you place in them are for the different body types your species may have or for the "Default" body type if no alternate body types are in that species. For species with different body types, this allows the default mages to still match their body shape. Although for species with only "Default", you may be asking why you are putting images in that folder, just seems like duplicates; there is a reason for this and it will be discussed in the Advanced Compatibility wiki page(see bottom of this page).

***

# Step 4: Adding the build script to your items.

To make the Armor Adapt function, it requires a build script be added to your items. Said build script has been designed to not cause any issues for other mods if Armor Adapt is uninstalled. In fact, if Armor Adapt is uninstalled, it acts like a reset button and reverses any changes that Armor Adapt did.

The build script will be need to be added to your mod for compatibility. Simply copy the `armorAdapt` folder above the `cinematics` folder in the Armor Adapt mod files and place it into your mod. That'll add the build script to your files. After which you need to decide what items need the build script.

## Items that need the build script
These are the items that can be adapted to fit other species. This usually is any type of outfit that is regularly worn by the players.
> Vanity outfits

> Armor

## Items that shouldn't have the build script
These are items usually locked away from the general public or serve a particular purpose. This can include:
> NPC outfits

> Invisible Clothing

> Costume Outfits (cosplay)

> Costume Outfits (turns the player invisible)

> Developer Vanities (pretty sure you don't want people touching those anyways)

This may also include any outfits you just don't want touched.

## Adding the build script

Go to the files for your items and add this line to the config for the item
`"builder" : "/armorAdapt/armorAdaptBuilder.lua",`

This will make your items work with Armor Adapt, but if a build script already exists for your item you can either: combine the build scripts, or just skip adding the Armor Adapt build script since it's an item that you probably don't want to be modified anyways.

# For further mod compatibility and using some additional features that Armor Adapt supplies, see this wiki page:
[Advanced Compatibility](https://github.com/Zancuno/Armor-Adapt/wiki/Advanced-Compatibility)