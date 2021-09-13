Armor Adapt requires other mods make in-house compatibility for them to work with Armor Adapt.

# What is "In-House" compatibility?
In-house refers to the files being located in the questioned mods without the need of a third mod to bridge the two together. In regards to Armor Adapt, this means you add nothing to the Armor Adapt library but instead inside you own mod.

## Why in-house?
Armor Adapt is made to be safely installed and uninstalled at any time, although if compatibility was entirely inside Armor Adapt, it may conflict with some mods that patch the items of other mods. To prevent this, it is required to make in-house compatibility so it can play nice with other mods. Armor Adapt and its compatibility files are designed to be able to be included in the mod making compatibility without any negative impact to Armor Adapt being uninstalled. The files are made to be harmless and also reverses any changes Armor Adapt may make to the items if uninstalled, this way Armor Adapt can remain optional for use and other mods won't need to strictly require it.

### Step 1: The basis for a race mod
First you need to patch armorAdapt.config located in /scripts/armorAdapt to add in your species to 2 required fields. Templates are provided in the Armor Adapt files to make this easier. Which templates are used depends on what Body Type your species of the race mod falls under.

##Vanilla Body Type
This refers to any race mod that has the vanilla humanoid (plantigrade) body shape. These races must have almost the exact body shape of vanilla races and lack any head or body accessories that break the vanilla shape. If you have to modify hats to show horns, ears, or other head features, then they are not a vanilla body type. Only if a race mod has their species stay exact to the vanilla body shape, do they count for this (this means Penguins do not, and are the only vanilla species that breaks this rule.)

For Vanilla Body Type species, you patch your species into "vanillaBodySpecies" to add them to that list.

## Custom Body Type
This refers to any race mod species that does not follow the vanilla body shape. They usually have to modify hats or even have to do completely different artwork to have outfits match their body shape. This can include races that mainly stick to vanilla body shape but have things like ears, horns, or other head ornaments that break the vanilla outline. This also includes any races where their body size differs, have different legs shapes, or anatomy in general is overall different from vanilla.

For Custom Body Type species, you patch you species into both "customBodySpecies" and "supportedSpecies" to add them to the list.

### Step 2: File Organization for your species
Armor Adapt has a set standard due to vanilla and other mods to use images that represent both genders at all times with the exception of back items. Even if your race mod has no differences or the item has no differences between genders, you have to split your images into the two genders. **You do not need to make these changes to your base items, only the special folders for armor adapt needs this setup.**

Head items:
Armor Adapt uses "headm.png" for male frames and "headf.png", in most cases you need to simply take head.png and duplicate it to rename, although this does allow different gender images to be used with the exception that the mask.png image should work the same for both.
Paste your mask.png file in with no changes

Chest items:
Armor Adapt uses "fsleeve.png" for male arm frames and "fsleevef.png" for female arm frames. In most cases you just copy and duplicate but in some cases, like the novakid fancy outfit, there might be gender differences.

"bsleeve.png" and "bsleevef.png" are the back arm counterparts that follow the same rules as fsleeve.

"chestm.png" is used for male frames and "chestf.png" is used for female frames, this is pretty standard but if an outfit only uses "chest.png" because of no differences between gender, you will have to copy and duplicate for the Armor Adapt compatibility files.

Leg items:
Armor Adapt uses "pantsm.png" for male frames and "pantsf.png" for female frames. If just "pants.png" is used due to no differences, you will have to duplicate and rename for the compatibility files.

Back items:
Back items have no gender distinction regardless of any mod so "back.png" is used every time, no alteration needed.

Armor Adapt uses a special folder layout to function and it goes as follows:
/items/armors/armorAdapt/<species>/<itemName>/<bodyType>/images

<species> is the name of your species internally (listed inside the .species file for the species) is has to be exact as the script uses the internal species name for the path.

<itemName> is the item ID of the item in question, this using the internal name of the item (listed in the item file under "itemName" : "itemName") and is used to determine the correct item for the images.

<bodyType> is the alternate body type if any for the species. If the species does not have any alternate body types, you should put "Default". If you species has several body types, you use this to have alternate images for the different body types in each folder, named appropriately. 

For more information on Body Types, see: <to do link>


## Vanilla Body Type
For vanilla body shape species you need to simply add the folders with your item names under the "standard" folder. The body Type of your species will be "Default". Your species will also use the vanilla images pre-installed into Armor Adapt so no need to make the folders and work to copy vanilla assets.

## Custom Body Type
