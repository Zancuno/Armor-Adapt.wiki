# Welcome to the Advanced Compatibility page of Armor Adapt wiki
If you haven't read the Basic Compatibility Info wiki page, then I suggest doing so before you continue here.

[Basic Compatibility Information](https://github.com/Zancuno/Armor-Adapt/wiki/Basic-Compatibility-Information)

***

## What would be considered advanced?
Armor Adapt does more than simply change the images of outfits to fit species and [body type](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F). There is additional utility in the mod which allows `Status Effects` to alter what images are being used in the conversion.

***

# Body Type Altering Status Effects
Armor Adapt allows status effects to be made to alter the [body type](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F) used when converting an item. This would mostly be used for armors that have alternate forms or modes. You can imagine this being used for armors that have powered up states. That or armors that have different forms depending on conditions.

![A lucario using an item to temporarily change the appearance of their armor.](https://cdn.discordapp.com/attachments/429479574938845186/877061133582868491/armoradapt_status_outfit_switch2.gif)
***
**How they function:**

Body Type Altering Status effects alter the `bodyType` recognized in the scripts by putting the name of the status effect onto the end of the [body type](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F) name. This allows an altered folder path which allows an item to pull alternate images for this status effect being active.

So the normal image path for say humans would go like this

> `/items/armor/armorAdapt/standard/<itemName>/Default/images`

Although when the effect is applied it would change the path to

> `/items/armor/armorAdapt/standard/<itemName>/DefaulteffectName/images`

> As you can see, it changes the folder path for the images and thus can actually call different images for the item.

As well for default images it would change the folder paths to

> `/items/armor/armorAdapt/default/standard/DefaulteffectName/images`

> This allows different default [body type](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F) images if something fails, although you will notice the lack of a change of species default images.

#  Body Type Effects Setup

**The script:**

The status effect script requires you to follow this template
[Transformative Status Effect Template](https://github.com/Zancuno/Armor-Adapt/blob/main/transformationStatusScript_Template.txt)

The template provides you a way to activate the trigger in init and uninit.

This will trigger the main Armor Adapt Handler scripts to run again (they turn off when not needed) and also detect that status effect is currently active. Upon finding the effect active, the script will modify the `bodyType` to the new name with the status effect added to the end. So as long as the effect is active, Armor Adapt will keep the `bodyType` altered.
***
**Patching the config:**

First you need to decide what parts of an outfit your want to patch. These status effects can be set up to only change one outfit piece, multiple, or all at the same time. If you want to replace the entire outfit, there is a place to patch to make it replace the full thing. Although if you want to patch just one piece of an outfit or multiple, there are 4 other places to patch.

Armor Adapt Effects
> Changes the entire outfit and cannot be combo-ed with other patches
[Armor Adapt Effects Patch Tenplate](https://github.com/Zancuno/Armor-Adapt/blob/main/bodyTypeStatusPatch_Template.txt)

Armor Adapt Head Effects
> Changes only head items when applied, can be combo-ed with other patches
[Armor Adapt Head Effects Patch Template](https://github.com/Zancuno/Armor-Adapt/blob/main/bodyTypeHeadStatusPatch_Template.txt)

Armor Adapt Chest Effects
> Changes only chest items when applied, can be combo-ed with other patches
[Armor Adapt Chest Effects Patch Template](https://github.com/Zancuno/Armor-Adapt/blob/main/bodyTypeChestStatusPatch_Template.txt)

Armor Adapt Leg Effects
> Changes only leg items when applied, can be combo-ed with other patches
[Armor Adapt Leg Effects Patch Template](https://github.com/Zancuno/Armor-Adapt/blob/main/bodyTypeLegStatusPatch_Template.txt)

Armor Adapt Back Effects
> Changes only back items when applied, can be combo-ed with other patches
[Armor Adapt Back Effects Patch Template](https://github.com/Zancuno/Armor-Adapt/blob/main/bodyTypeBackStatusPatch_Template.txt)

After which, just make the alternate folder paths and fill them with images
***
**Pros:**
* Allows alternate images for modified [body types](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F)
* Still uses the base species default images if things fail 

***
**Cons:**
* Restricted to only using alternate [body type](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F) default folders
* Cannot make their own species default images

***

# Species Altering Status Effects
Species altering status effects alter what species the script recognizes your player as in the Armor Adapt conversions. This can be useful for forcing a specified outfit onto a player or npc that still fits their [body type](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F). This would be commonly used for forcing a particular outfit.

![A lucario using an item to temporarily change the appearance of their armor.](https://cdn.discordapp.com/attachments/429479574938845186/877061133582868491/armoradapt_status_outfit_switch2.gif)
***
**How they function**

Body Type Altering Status effects alter the `species` recognized in the scripts by putting the name of the status effect onto the end of the species name. This allows an altered folder path which allows an item to pull alternate images for this status effect being active.

So the normal image path for say humans would go like this

> `/items/armor/armorAdapt/standard/<itemName>/Default/images`

Although when the effect is applied it would change the path to

> `/items/armor/armorAdapt/standardeffectName/<itemName>/Default/images`

As well for default images it would change the folder paths to

> `/items/armor/armorAdapt/default/standardeffectName/Default/images`

> This allows a change in default images for the species and [body type](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F) folders.
***
# Species Effects Setup

The status effect script requires you to follow this template
[Transformative Status Effect Template](https://github.com/Zancuno/Armor-Adapt/blob/main/transformationStatusScript_Template.txt)

The template provides you a way to activate the trigger in init and uninit.

This will trigger the main Armor Adapt Handler scripts to run again (they turn off when not needed) and also detect that status effect is currently active. Upon finding the effect active, the script will modify the `species` to the new name with the status effect added to the end. So as long as the effect is active, Armor Adapt will keep the `species` altered.

***
**The script:**

The same steps apply as the other status effect type above.
***
**Patching the config:**

First you need to decide what parts of an outfit your want to patch. These status effects can be set up to only change one outfit piece, multiple, or all at the same time. If you want to replace the entire outfit, there is a place to patch to make it replace the full thing. Although if you want to patch just one piece of an outfit or multiple, there are 4 other places to patch.

Armor Adapt Species Effects
> Changes the entire outfit when applied, cannot be combo-ed with other patches

Armor Adapt Head Species Effects
> Changes only head items when applied, can be combo-ed with other patches

Armor Adapt Chest Species Effects
> Changes only chest items when applied, can be combo-ed with other patches

Armor Adapt Leg Species Effects
> Changes only leg items when applied, can be combo-ed with other patches

Armor Adapt Back Species Effects
> Changes only back items when applied, can be combo-ed with other patches

After which, just make the alternate folder paths and fill them with images
***
**Pros:**
* Allows alternate images for a fake species name
* Uses own species default images if things fail
* Uses own [body type](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F) images if things fail
* Can be used to force a specific outfit on an item by purposefully causing default fallbacks

***
**Cons:**
* Mostly used to purposely cause default fallbacks as a new species, even if pseudo, would require a lot of work to cover the tons of different items.
* Purposeful fallback will cause missing images errors to appear in log in the process of choosing the next fallback image.

***

# Override Effects
These effects override parts of detection in Armor Adapt entirely and even render the player invisible if they are wearing a compatible pants item. These are mostly used in disguise or costume images where hiding the player is necessary for the appearance.

![A lucario drinking a potion and turning into a dog.](https://media.discordapp.net/attachments/429485533375365130/877758451156152410/armoradapt_status_dog3.gif)
***
**How they function**

Override effects completely override both `species` and `bodyType` to the name of the effect and `Default`. override effects do not care at all about species and [body type](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F) and force a set of images set by the status effect regardless of these. If override effects are used, they also hide the player character.

So the normal image path for say humans would go like this

> `/items/armor/armorAdapt/standard/<itemName>/Default/images`

Although when the effect is applied it would change the path to

> `/items/armor/armorAdapt/effectName/<itemName>/Default/images`

As well for default images it would change the folder paths to

> `/items/armor/armorAdapt/default/effectName/Default/images`
***
# Override Effects Setup

The status effect script requires you to follow this template
[Transformative Status Effect Template](https://github.com/Zancuno/Armor-Adapt/blob/main/transformationStatusScript_Template.txt)

The template provides you a way to activate the trigger in init and uninit.

This will trigger the main Armor Adapt Handler scripts to run again (they turn off when not needed) and also detect that status effect is currently active. Upon finding the effect active, the script will override the `species` to the status effect name and override `bodyType` to "Default". So as long as the effect is active, Armor Adapt will keep these altered.
***
**The script:**

> The same steps apply as the other status effect type in part 1.
***
**Patching the config:**

You will need to patch the Armor Adapt config to add the status effect to the end of the list under `armorAdaptOverrideEffects`. The patch templates provided will help you patch this correctly. The template for this being Armor Adapt Override Effects Patch Template

> After which, just make the alternate folder paths and fill them with images
***
**Pros:**
* Forces a hard list of specific images with no wiggle room for the purpose of disguises or costumes, ensuring the look is the same every time.
* Can be used to create costumes or disguises that hide the player.
*  Can be used to trick other people into thinking the player or npc has become something they usually can't

***
**Cons:**
* Does not consider species at all
* Does not consider [body type](https://github.com/Zancuno/Armor-Adapt/wiki/What-are-body-types-and-why-are-they-used%3F) at all
* Relies entirely on default fallbacks, causing missing image errors to appear in the log (even if those errors are harmless)

***