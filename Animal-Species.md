# What is this Category?
This refers to any race mod that is not humanoid at all. Sometimes they have arms to hold weapons, sometimes they don't. That is the two classes, armors or not. Usually these races are of different sizes and may sometimes use a different humanoid config.
***
![A chart showing what can be considered vanilla shape.](https://cdn.discordapp.com/attachments/759560093192290304/894506971967942697/custom_all.PNG)![Orange Snugget](https://cdn.discordapp.com/attachments/759560093192290304/894466533139574885/orangeSnugget.png) 

Snugget Species is a perfect example of this, you can find the mod here [Snugget Race Steam Page](https://steamcommunity.com/sharedfiles/filedetails/?id=2410311754&searchtext=snugget)
***
These species cannot use any vanilla images at all, and their only outfit items with images are leg items. As of Such, Armor Adapt forces head, chest, and back items to have invisible sprite sheets for these races.

***

# Image Setup
***
**First**, you'll need to make this folder path `/items/armors/armorAdapt/<species>`, `<species>` being a folder named after your species internal name.

![Creating Species Folder](https://cdn.discordapp.com/attachments/759560093192290304/894706422183493732/armor_adapt_guide_species_folder.gif)
***
**Second**, If you have any outfit items included in your mod, add folders named after the item's internal name (ex: "itemName" : "itemName",).

![Creating item folder](https://cdn.discordapp.com/attachments/759560093192290304/894706498926690334/armor_adapt_guide_item_folder.gif)
***
**Third**, inside the folders for your items or items you have images for, make folders for your different [body types](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F) if not a folder named `Default` if you don't have multiple body types.

![Creating body type folders](https://cdn.discordapp.com/attachments/759560093192290304/894706557227524107/armor_adapt_guide_body_folder.gif)
***
**Fourth**, fill your body type folders with your images, if you have a custom frames file for your species images, be sure to include it.

Follow the [Image Requirements](https://github.com/Zancuno/Armor-Adapt/wiki/Image-Requirements) for the images in these folders.

![Creating file path for items](https://cdn.discordapp.com/attachments/759560093192290304/894706595253076018/armor_adapt_guide_image_folder.gif)
***
`This can be made easier by making a template folder with empty body type folders inside it to copy and past then fill in. You then renaming the duplicate template folder to the item name. It saves a lot of time.`
***

# Body Types?
Body types are alternate looks for your species either created from changing the shape of the body by color swaps or installing a mod that changes the sprites of the species to a different body shape that doesn't follow the [Override Body Type Rules](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F#override-body-type-rules).

You can learn more about body types here [What are Body Types and Why are They Used?](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F)
***

# Species Default Setup

***
Make a new folder path for `/items/armors/armorAdapt/default/<species>`

![Creating default species folder](https://cdn.discordapp.com/attachments/759560093192290304/894717174709641226/armor_adapt_guide_default_species.gif)
***
Then inside the `<species>` folder, make a folder named after each of your [body types](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F).

![Creating default body type folders](https://cdn.discordapp.com/attachments/759560093192290304/894717236663705620/armor_adapt_guide_default_body.gif)
***
You now have two choices:
* Have invisible pantsm.png and pantsf.png to make your default outfit images invisible
* Place a pantsm.png and pantsf.png of your choosing to be a default outfit

These images will be used in the case that alternate images of an item do not exist for your race yet.

![Placing images in default body type folder](https://cdn.discordapp.com/attachments/759560093192290304/894717253277323364/armor_adapt_guide_default_images_1.gif)
***
Once you fill in your [body type](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F) folders, go back into your `<species>` folder and place a set of defaults there. This will be used in case a new body type for the species is added but the folders for the new body type don't exist yet.

Follow the [Image Requirements](https://github.com/Zancuno/Armor-Adapt/wiki/Image-Requirements) for the images in these folders.

![Placing images in default species folder](https://cdn.discordapp.com/attachments/759560093192290304/894717269668683836/armor_adapt_guide_default_images_2.gif)
***

# Item Setup
If your species adds any new items to the game, you will need to add the build script to your items.

For more info on the build script and how to add it, refer to here [Armor Adapt Build Script](https://github.com/Zancuno/Armor-Adapt/wiki/Armor-Adapt-Build-Script)

***

# Patching Setup
To make Armor Adapt recognize your species, you will have to patch armorAdapt.config to add your species in.

This category requires you to patch your species into the supported species list and into the animal species category.

A template is available to you to make this easy, see here [Animal Species Patch Template](https://github.com/Zancuno/Armor-Adapt/blob/main/animalSpeciesPatch_Template.txt)(will take you to the file outside this wiki)

***