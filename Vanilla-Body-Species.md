# What are Vanilla Body Species?

Put simply, they are species that follow the strict vanilla body shape commonly seen in the species in the base game of Starbound. These species can wear all head, chest, leg, and back items in vanilla and have full access to vanilla images and the folder for vanilla body shape in Armor Adapt.

These Vanilla examples goes as follows:
* Apex
* Avian
* Fenerox
* Floran
* Glitch
* Human
* Hylotl
* Novakid
* Shadow

As you can see one species is missing, that being of `penguin`, this is due to it not following the strict vanilla body shape.

***

# Head restrictions

The first part to look at if a species is vanilla body shape is to look at the head. This is usually the deal breaker for many modded races.

![An image showing what is acceptable to be considered vanilla body shape](https://cdn.discordapp.com/attachments/759560093192290304/894506992817799189/custom_none.PNG)

The head without any hair or head accessories applied (being facial masks or hair images) has to fit roughly the vanilla head shape. If the head is shorter, taller, or breaks the shape too much to where the head clips outside or is misplaced with a vanilla head item on would make it not vanilla body shape.

The most common reason for heads breaking this standard would be the addition of head accessories like:
> Animal Ears on top of the head

> Horns on Top of the head

> Overly extended muzzle or snout

If your species of your race mod breaks these standards, it is not vanilla body shape.

***

# Chest Restrictions

This refers to the male and female body sheets for your species, and just like the head, there is a specific shape that must be kept to be considered vanilla body shape. If any alterations to the body results in the breaking of the normal vanilla outline, it has to be considered [Custom Body Species](https://github.com/Zancuno/Armor-Adapt/wiki/Custom-Body-Species).

![An image showing what is acceptable to be considered vanilla body shape](https://cdn.discordapp.com/attachments/759560093192290304/894506992817799189/custom_none.PNG)

The most common reasons for the body not being classified as vanilla body shape would be:
> Additions to body that don't fit inside vanilla clothing

> Taller body

> Shorter body

> Chest areas where they are larger than the general vanilla size (accessories like wings, tentacles, or anything that isn't directly part of the torso doesn't count.)

If your species breaks any of these standards, they do not count as vanilla body shape..

***

# Arm Restrictions

![An image showing what is acceptable to be considered vanilla body shape](https://cdn.discordapp.com/attachments/759560093192290304/894506992817799189/custom_none.PNG)

This may seem unnecessary for most species but does happen at some times. The most notable exception being the Ningen who would fit vanilla body shape if it wasn't for their arm changes. To be considered vanilla body shape, your arm frames most follow the vanilla shape of the arms. If on any of the frames, you have changed the arm animations, then they do not count as vanilla body shape.

***

#Leg Restrictions

![An image showing what is acceptable to be considered vanilla body shape](https://cdn.discordapp.com/attachments/759560093192290304/894506992817799189/custom_none.PNG)

This refers to the male and female body sprite sheets but in the leg area. While a large amount of mods follow this leg shape, there are some that don't.
The most common reasons for why they wouldn't count as vanilla shape would go as follows:
> They do not fit inside vanilla pants items

> Their leg structure is Digitigrade instead of Plantigrade

> They have modified feet that do not fit in vanilla shoes

> They have more than one set of legs

If you race is breaking the vanilla shape in any way, it doesn't count as a vanilla body species.

***

# Setting up Vanilla Body Species

If your species matches all of the criteria above then you want to patch your species name into /scripts/armorAdapt/armorAdapt.config.

A Template is avaliable to make it easier to patch in your race, see your template here [Standard Species Template](https://github.com/Zancuno/Armor-Adapt/blob/main/standardSpeciesPatch_Template.txt)(This link will pull your out of this wiki and into the Github to the file in question.)

You do not have to set up default images for your species, as it is already done.

You do not need to make a folder for your species name. They will count as `standard`

If your species adds any new outfit items, make folders named after all of the internal item names (Ex: "itemName" : "itemname",) and in each of them make a folder named `Default` (best to make a template folder with a folder named Default to make this easier) and place your images for the items inside.

![Adding new items to the standard folder](https://cdn.discordapp.com/attachments/759560093192290304/889092751294078986/armor_adapt_guide_4.gif)

The names and organization of these images should follow: [Image Requirements](https://github.com/Zancuno/Armor-Adapt/wiki/Image-Requirements)

To set up the ability for these items to be converted with Armor Adapt, follow [Armor Adapt Build Script](https://github.com/Zancuno/Armor-Adapt/wiki/Armor-Adapt-Build-Script)


***
