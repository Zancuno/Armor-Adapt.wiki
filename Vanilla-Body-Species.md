# What are Vanilla Body Species?

Put simply, they are species that follow the strict vanilla body shape commonly seen in the species in the base game of Starbound.

These species goes as follows:
> Apex

> Avian

> Fenerox

> Floran

> Glitch

> Human

> Hylotl

> Novakid

> Shadow

As you can see one species is missing, that being of `penguin`, this is due to it not following the strict vanilla body shape and thus counting as a [Custom Body Species](https://github.com/Zancuno/Armor-Adapt/wiki/Custom-Body-Species).

***
![An image showing what is acceptable to be considered vanilla body shape](https://cdn.discordapp.com/attachments/759560093192290304/894506992817799189/custom_none.PNG)
# Head restrictions

The first part to look at if a species is vanilla body shape is to look at the head. This is usually the deal breaker for many modded races.

[awaiting image]

The head without any hair or head accessories applied (being facial masks or hair images) has to fit roughly the vanilla head shape. If the head is shorter, taller, or breaks the shape too much to where the head clips outside or is misplaced with a vanilla head item on would make it not vanilla body shape.

The most common reason for heads breaking this standard would be the addition of head accessories like:
> Animal Ears on top of the head

> Horns on Top of the head

> Overly extended muzzle or snout

If your species of your race mod breaks these standards, it has to qualify as [Custom Body Species](https://github.com/Zancuno/Armor-Adapt/wiki/Custom-Body-Species). Although if the body keeps the vanilla body shape, then you can simply copy over the chest, legs, and back files in /items/armor/armorAdapt/standard into your species folder and edit the contents as needed to cover all of the vanilla chest, legs, and back items for your species.

***

# Body Restrictions

This refers to the male and female body sheets for your species, and just like the head, there is a specific shape that must be kept to be considered vanilla body shape. If any alterations to the body results in the breaking of the normal vanilla outline, it has to be considered [Custom Body Species](https://github.com/Zancuno/Armor-Adapt/wiki/Custom-Body-Species).

[awaiting image]

The most common reasons for the body not being classified as vanilla body shape would be:
> Additions to body that don't fit inside vanilla clothing

> Differently shaped legs (that result in them clipping outside of vanilla leg items)

> Taller body

> Shorter body

> Chest areas where they are larger than the general vanilla size (accessories like wings, tentacles, or anything that isn't directly part of the torso doesn't count.)

If your species breaks any of these standards, they do not count as vanilla body shape but [Custom Body Species](https://github.com/Zancuno/Armor-Adapt/wiki/Custom-Body-Species).

***

# Arm Restrictions

This may seem unnecessary for most species but does happen at some times. The most notable exception being the Ningen who would fit vanilla body shape if it wasn't for their arm changes. To be considered vanilla body shape, your arm frames most follow the vanilla shape of the arms. If on any of the frames, you have changed the arm animations, then they do not count as vanilla body shape but [Custom Body Species](https://github.com/Zancuno/Armor-Adapt/wiki/Custom-Body-Species).

[image pending]

If everything about your race matches the vanilla body shape but the arm animations according to all points above, they will still have to count as [Custom Body Species](https://github.com/Zancuno/Armor-Adapt/wiki/Custom-Body-Species).

Copy over all head, pants, and back items from /items/armors/armorAdapt/standard/ into your species folder to help easily set up the alternate images for vanilla items. In this case, you might be able to copy over the chestf and chestm images with associated item folders if you so happened to make default arm outfit images for your race to fill in till you either make the artwork to replace those vanilla arm images or not.

***

# Setting up Vanilla Body Species

If your species matches all of the criteria above then you want to patch your species name into /scripts/armorAdapt/armorAdapt.config.

Your template for doing so will be `standardSpeciesPatch_Template.txt`

You do not have to set up default images for your species, as it is already done.

You do not need to make copies of the `standard` folder or make a folder for your species name. They will count as `standard`

If your species adds any new outfit items, make folders named after all of the internal item names (Ex: "itemName" : "itemname",) and in each of them make a folder named `Default` (best to make a template folder with a folder named Default to make this easier) and place your images for the items inside.

![Adding new items to the standard folder](https://cdn.discordapp.com/attachments/759560093192290304/889092751294078986/armor_adapt_guide_4.gif)

The names and organization of these images should follow: [Image Requirements](https://github.com/Zancuno/Armor-Adapt/wiki/Image-Requirements)

To set up the ability for these items to be converted with Armor Adapt, follow [Armor Adapt Build Script](https://github.com/Zancuno/Armor-Adapt/wiki/Armor-Adapt-Build-Script)


***
