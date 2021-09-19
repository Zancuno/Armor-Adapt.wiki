# Armor Adapt requires other mods make in-house compatibility for them to work with Armor Adapt.

# What is "In-House" compatibility?
In-house refers to the files being located in the questioned mods without the need of a third mod to bridge the two together. In regards to Armor Adapt, this means you add nothing to the Armor Adapt library but instead inside your own mod.

***


## Why in-house?
Armor Adapt is made to be safely installed and uninstalled at any time, although if compatibility was entirely inside Armor Adapt, it may conflict with some mods that patch the items of other mods. To prevent this, it is required to make in-house compatibility so it can play nice with other mods. Armor Adapt and its compatibility files are designed to be able to be included in the mod making compatibility without any negative impact to Armor Adapt being uninstalled. The files are made to be harmless and also reverses any changes Armor Adapt may make to the items if uninstalled, this way Armor Adapt can remain optional for use and other mods won't need to strictly require it.

***

# Vanilla Body Type Setup

This refers to any race mod that has the vanilla humanoid (plantigrade) body shape. These races must have almost the exact body shape of vanilla races and lack any head or body accessories that break the vanilla shape. If you have to modify hats to show horns, ears, or other head features, then they are not a vanilla body type. Only if a race mod has their species stay exact to the vanilla body shape, do they count for this (this means Penguins do not, and are the only vanilla species that breaks this rule.)

For further explanation and how to set up your vanilla body type species, visit here: [Vanilla Body Species](https://github.com/Zancuno/Armor-Adapt/wiki/Vanilla-Body-Species)

# Custom Body Type Setup
This refers to any race mod species that does not follow the vanilla body shape. They usually have to modify hats or even have to do completely different artwork to have outfits match their body shape. This can include races that mainly stick to vanilla body shape but have things like ears, horns, or other head ornaments that break the vanilla outline. This also includes any races where their body size differs, have different legs shapes, or anatomy in general is overall different from vanilla.

For further explanation and how to set up your custom body type species, visit here: [Custom Body Species](https://github.com/Zancuno/Armor-Adapt/wiki/Custom-Body-Species)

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