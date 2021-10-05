# Armor Adapt recommends other mods make in-house compatibility for them to work with Armor Adapt.

**What is "In-House" compatibility**
***
In-house refers to the files being located in the questioned mods without the need of a third mod to bridge the two together. In regards to Armor Adapt, this means you add nothing to the Armor Adapt library but instead inside your own mod.

***

**Why in-house?**
***
Armor Adapt is made to be safely installed and uninstalled at any time, although if compatibility was entirely inside Armor Adapt, it may conflict with some mods that patch the items of other mods. To prevent this, it is required to make in-house compatibility so it can play nice with other mods. Armor Adapt and its compatibility files are designed to be able to be included in the mod making compatibility without any negative impact to Armor Adapt being uninstalled. The files are made to be harmless and also reverses any changes Armor Adapt may make to the items if uninstalled, this way Armor Adapt can remain optional for use and other mods won't need to strictly require it.

***

# Find Your Species Type
Armor Adapt has several body type categories for you to choose from. Which one matches your species will determine how your set-up will happen. Some categories are easier to set up than others. A lot of them allow vanilla images to show on certain parts of their body, saving you a ton of work.

These are the categories as follows:
***
![Orange Snugget](https://cdn.discordapp.com/attachments/759560093192290304/894466533139574885/orangeSnugget.png)
[Animal Species](https://github.com/Zancuno/Armor-Adapt/wiki/Animal-Species)
***
![A Trink from Elithian Races](https://cdn.discordapp.com/attachments/759560093192290304/894477938068697108/starbound_Trink.png)
[Custom Body Species](https://github.com/Zancuno/Armor-Adapt/wiki/Custom-Body-Species)
***
![A Lucario](https://cdn.discordapp.com/attachments/759560093192290304/894465547985620992/LGspiked_large.PNG)
[Custom Head Chest and Legs Species](https://github.com/Zancuno/Armor-Adapt/wiki/Custom-Head-Chest-and-Legs-Species)
***
![A Taurikin full fur reskin](https://cdn.discordapp.com/attachments/759560093192290304/894490905095073842/starbound_taurikin.png)
[Custom Head and Legs Species](https://github.com/Zancuno/Armor-Adapt/wiki/Custom-Head-and-Legs-Species)
***
![A Male Starbound Arachne](https://cdn.discordapp.com/attachments/759560093192290304/894476483089801286/starbound_arachne.png)
[Custom Chest and Legs Species](https://github.com/Zancuno/Armor-Adapt/wiki/Custom-Chest-and-Legs-Species)
***
![A Lamia from Starbound](https://cdn.discordapp.com/attachments/759560093192290304/894479204358443068/starbound_lamia.png)
[Custom Legs Species](https://github.com/Zancuno/Armor-Adapt/wiki/Custom-Legs-Species)
***
![A Notix from Elithian Races](https://cdn.discordapp.com/attachments/759560093192290304/894485398401716234/starbound_notix.png)
[Custom Chest Species](https://github.com/Zancuno/Armor-Adapt/wiki/Custom-Chest-Species)
***
![Starbound Anvil Race](https://cdn.discordapp.com/attachments/759560093192290304/894495171348140062/Starbound_Anvil_race.png)
[Custom Head Species](https://github.com/Zancuno/Armor-Adapt/wiki/Custom-Head-Species)
***
![Vanilla Starbound Human](https://cdn.discordapp.com/attachments/759560093192290304/894467980166049812/femalestarboundhuman.png)
[Vanilla Body Species](https://github.com/Zancuno/Armor-Adapt/wiki/Vanilla-Body-Species)
***

Each of those should link to a wiki of their own to supply information on what they are and how to set them up.

***

# Using the Build Script

To make the Armor Adapt function, it requires a [build script](https://github.com/Zancuno/Armor-Adapt/wiki/Armor-Adapt-Build-Script) be added to your items. Said [build script](https://github.com/Zancuno/Armor-Adapt/wiki/Armor-Adapt-Build-Script) has been designed to not cause any issues for other mods if Armor Adapt is uninstalled. In fact, if Armor Adapt is uninstalled, it acts like a reset button and reverses any changes that Armor Adapt did.

The [build script](https://github.com/Zancuno/Armor-Adapt/wiki/Armor-Adapt-Build-Script) functions by taking the instructions added to an item by Armor Adapt and modifying the image path to use alternate images.
The image path goes as follows

`/items/armor/armorAdapt/<species>/<itemName>/<bodytype>/(images)`

`<species>` is the internal name of the species defined in the .species file

`<itemname>` is the internal spawn ID of an item defined in it's item file. (Ex: `"itemName" : "itemName",`)

`<bodyType>` is the name of the one or several [body types](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F) defined for the species, further explained here: [What are body types and why are they used?](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F)

![An animated .gif showing the folder layout of armor adapt](https://cdn.discordapp.com/attachments/759560093192290304/889085825860649000/armor_adapt_guide_1.gif)

For more information on the build script and how to set it up, how it functions, etc; visit here: [Armor Adapt Build Script](https://github.com/Zancuno/Armor-Adapt/wiki/Armor-Adapt-Build-Script)

***

For further mod compatibility and using some additional features that Armor Adapt supplies, see this wiki page: 
[Advanced Compatibility](https://github.com/Zancuno/Armor-Adapt/wiki/Advanced-Compatibility)