# What are Custom Body Species?
If you haven't checked to see if your species is a [Vanilla Body Species](https://github.com/Zancuno/Armor-Adapt/wiki/Vanilla-Body-Species), go to said wiki entry.

Custom Body Species refers to any species from a race mod or penguins from vanilla that do not follow the vanilla body shape. There are multiple types of custom body type species and each of these can have different ways of setting up their folders and images.

Although something shared by all custom species is how to add them to the config for armor adapt to be recognized as that species. Go to /scripts/armorAdapt/armorAdapt.config and use this template file to create your patch: `customSpeciesPatch_Template.txt`

Although species can be more unique that just what may be present at first, custom body species can have multiple body types. If you don't know what I mean by `body types` refer to this wiki page: [What are body types and why are they used?](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F)

![A chart displaying what would be considered vanilla shape for this category](https://cdn.discordapp.com/attachments/759560093192290304/894506971967942697/custom_all.PNG)
# Almost Vanilla
This refers to any species that almost qualify as [Vanilla Body Species](https://github.com/Zancuno/Armor-Adapt/wiki/Vanilla-Body-Species) but have been deemed custom body species due to head shape, body alteration, or a change to arm animations.

[insert image]

These races can be easier to set up than others of this category.

**If only the arm animations are different:**
> Name the species folder after your species and copy over all of the head, legs, and back item folders from /items/armors/armorAdapt/standard/ and paste them into your folder for your species. If in case, your species has multiple [body types](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F), add folders inside the folder named after the item in question named after the different [body types](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F). Add images if you have them (you do need to add the folders regardless, even if they are empty to prevent "path must be absolute" errors)

> If you have any outfit items included in your mod, add the folders named after the item's internal name (ex: "itemName" : "itemName",) and fill out the contents accordingly.

**If only the heads are different:**
> Copy over all chest, pants, and back item folders from /items/armors/armorAdapt/standard/ and paste them into the folder for your species. Modify the [body type](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F) folders inside to match the number and name of your folders for all of your [body types](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F). Even if you do not have images for the other [body types](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F), keep them in to prevent errors.

> If you have any outfit items included in your mod, add the folders named after the item's internal name (ex: "itemName" : "itemName",) and fill out the contents accordingly.

**If only the bodies are different:**
> Copy over all head and back item folders from /items/armors/armorAdapt/standard/ and paste them into the folder for your species. Modify or add [body type](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F) folders as needed. Even if the other [body type](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F) folders are empty, include them to prevent errors.

> If you have any outfit items included in your mod, add the folders named after the item's internal name (ex: "itemName" : "itemName",) and fill out the contents accordingly.

![Creating file path for items](https://cdn.discordapp.com/attachments/759560093192290304/889090022500872242/armor_adapt_guide_2.gif)
***

If you have any items that fit vanilla body type, add the same folders and images to the /items/armors/armorAdapt/standard folder and name all of the [body type](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F) folders `Default` (delete any extra body type folders)

Make a new folder path for `/items/armors/armorAdapt/default/<species>`

Then inside the `<species>` folder, make a folder named after each of your [body types](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F).

You have two options going forward here. You can either put in images for a default set of clothing that fits the species for if the image conversion fails due to alternate artwork not existing yet for an item, or you can leave these folders empty to allow items to use their original images if alternate artwork has not be made for these items yet.

This is up to the choice of the race mod author whether to use a default outfit or use the original images of an item if alternate artwork doesn't exist for an item.

If you decide to make a default outfit for your race in the case of no alternate artwork for an item then fill each of the [body type](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F) folders with images of the default outfit and then in the `<species>` folder for your species, have a default outfit in there in case a [body type](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F) is added that doesn't exist yet for that species folder wise.

Although adding a default back.png image in these folders is up to whether or not it would clash with the species. If the species is still somewhat humanoid, leaving that image out of the folders will allow the original images of the item to be used. The cases where a back.png file is added is usually to make the default appearance invisible to not clash with the species.

![Setting up defaults for species](https://cdn.discordapp.com/attachments/759560093192290304/889090075407822878/armor_adapt_guide_3.gif)
***

# Humanoid Animal or Alien
This refers to any species that isn't purely in animal shape, but has some kind of humanoid aspect, even if it is only the upper body.

[insert image]

You'll need to start off by making a folder path to `/items/armors/armorAdapt/<species>`, `<species>` is the internal name of your species.

**For humanoid upper bodies:**
> Copy all of the head, chest, and back(may be excluded if it clashes with them) item folder from /items/armors/armorAdapt/standard/ and paste them into the folder for your species. Modify or add [body type](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F) folders as needed. Even if the other [body type](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F) folders are empty due to art not being made yet, have them remain there anyways to prevent errors.

> If you have any outfit items included in your mod, add the folders named after the item's internal name (ex: "itemName" : "itemName",) and fill out the contents accordingly.

**For Unique Body Shapes:**
> If you have any outfit items included in your mod, add the folders named after the item's internal name (ex: "itemName" : "itemName",) and fill out the contents accordingly.

![Creating file path for items](https://cdn.discordapp.com/attachments/759560093192290304/889090022500872242/armor_adapt_guide_2.gif)
***

Make a new folder path for `/items/armors/armorAdapt/default/<species>`

Then inside the `<species>` folder, make a folder named after each of your [body types](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F).

You have two options going forward here. You can either put in images for a default set of clothing that fits the species for if the image conversion fails due to alternate artwork not existing yet for an item, or you can leave these folders empty to allow items to use their original images if alternate artwork has not be made for these items yet.

This is up to the choice of the race mod author whether to use a default outfit or use the original images of an item if alternate artwork doesn't exist for an item.

If you decide to make a default outfit for your race in the case of no alternate artwork for an item then fill each of the [body type](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F) folders with images of the default outfit and then in the `<species>` folder for your species, have a default outfit in there in case a [body type](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F) is added that doesn't exist yet for that species folder wise.

Although adding a default back.png image in these folders is up to whether or not it would clash with the species. If the species is still somewhat humanoid, leaving that image out of the folders will allow the original images of the item to be used. The cases where a back.png file is added is usually to make the default appearance invisible to not clash with the species.

If your species has any different arm positions or is a different size, add in the frames file with the images if you change the image dimensions of the outfit items to fit them.

![Setting up defaults for species](https://cdn.discordapp.com/attachments/759560093192290304/889090075407822878/armor_adapt_guide_3.gif)
***

# Animal or Monster Bodies
This refers to any race mod that is not humanoid at all. Sometimes they have arms to hold weapons, sometimes they don't. That is the two classes, armors or not. Usually these races are of different sizes and may sometimes use a different humanoid config.

First you'll need to make this folder path `/items/armors/armorAdapt/<species>`, `<species>` being a folder named after your species internal name.

![Creating file path for items](https://cdn.discordapp.com/attachments/759560093192290304/889090022500872242/armor_adapt_guide_2.gif)
**Setup**
> You will most likely only have leg items for this race, but their might be an off change to have chest items as well. If you have any outfit items included in your mod, add the folders named after the item's internal name (ex: "itemName" : "itemName",) and fill out the contents accordingly. Also add in the frames file for these images if you use an altered one for your species.

> Make a new folder path for `/items/armors/armorAdapt/default/<species>`

> Then inside the `<species>` folder, make a folder named after each of your [body types](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F).

> You most likely will have all of your head and back images be empty images. This will make any outfit item that works with Armor Adapt turn invisible when worn. If the case you don't use chest items with your species, set the chest item images as blank sheets as well. Fill in what isn't blank with a default outfit for your species. Include the frames file if you use a custom one for these images.

![Setting up defaults for species](https://cdn.discordapp.com/attachments/759560093192290304/889090075407822878/armor_adapt_guide_3.gif)
***

To make your items be able to be converted with Armor Adapt, refer to this wiki page: [Armor Adapt Build Script](https://github.com/Zancuno/Armor-Adapt/wiki/Armor-Adapt-Build-Script)