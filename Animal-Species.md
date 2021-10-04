# What is this Category?
This refers to any race mod that is not humanoid at all. Sometimes they have arms to hold weapons, sometimes they don't. That is the two classes, armors or not. Usually these races are of different sizes and may sometimes use a different humanoid config.

![A chart showing what can be considered vanilla shape.](https://cdn.discordapp.com/attachments/759560093192290304/894506971967942697/custom_all.PNG)

These species cannot use any vanilla images at all, and their only outfit items with images are leg items. As of Such, Armor Adapt forces head, chest, and back items to have invisible sprite sheets for these races.



First you'll need to make this folder path `/items/armors/armorAdapt/<species>`, `<species>` being a folder named after your species internal name.

![Creating file path for items](https://cdn.discordapp.com/attachments/759560093192290304/889090022500872242/armor_adapt_guide_2.gif)
**Setup**
> You will most likely only have leg items for this race, but their might be an off change to have chest items as well. If you have any outfit items included in your mod, add the folders named after the item's internal name (ex: "itemName" : "itemName",) and fill out the contents accordingly. Also add in the frames file for these images if you use an altered one for your species.

> Make a new folder path for `/items/armors/armorAdapt/default/<species>`

> Then inside the `<species>` folder, make a folder named after each of your [body types](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F).

> You most likely will have all of your head and back images be empty images. This will make any outfit item that works with Armor Adapt turn invisible when worn. If the case you don't use chest items with your species, set the chest item images as blank sheets as well. Fill in what isn't blank with a default outfit for your species. Include the frames file if you use a custom one for these images.

![Setting up defaults for species](https://cdn.discordapp.com/attachments/759560093192290304/889090075407822878/armor_adapt_guide_3.gif)