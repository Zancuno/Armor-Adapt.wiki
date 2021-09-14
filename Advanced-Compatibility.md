# Welcome to the Advanced Compatibility page of Armor Adapt wiki
If you haven't read the Basic Compatibility Info wiki page, then I suggest doing so before you continue here.

# What would be considered advanced?
Armor Adapt does more than simply change the images of outfits to fit species and body type. There is additional utility in the mod which allows `Status Effects` to alter what images are being used in the conversion.

## Part 1: Body Type Altering Status Effects
Armor Adapt allows status effects to be made to alter the body type used when converting an item. This would mostly be used for armors that have alternate forms or modes. You can imagine this being used for armors that have powered up states. That or armors that have different forms depending on conditions.

### How they function
Body Type Altering Status effects alter the `bodyType` recognized in the scripts by putting the name of the status effect onto the end of the body type name. This allows an altered folder path which allows an item to pull alternate images for this status effect being active.

So the normal image path for say humans would go like this
`/items/armor/armorAdapt/standard/<itemName>/Default/images`

Although when the effect is applied it would change the path to
`/items/armor/armorAdapt/standard/<itemName>/DefaulteffectName/images`

As you can see, it changes the folder path for the images and thus can actually call different images for the item

As well for default images it would change the folder paths to
`/items/armor/armorAdapt/default/standard/DefaulteffectName/images`

This allows different default body type images if something fails, although you will notice the lack of a change of species default images.

### How to set up your own body type effects
There will be a template avaliable for how to make transformative effects available in the Armor Adapt files for you to use, as well as templates to help you patch these effects into the config.

Although to simplify

The script:
The status effect script requires you to follow the template to have the mod test if armor adapt exists in init and uninit and if they do, apply the trigger effect to the entity affected.

This will trigger the main Armor Adapt Handler scripts to run again (they turn off when not needed) and also detect that status effect is currently active. Upon finding the effect active, the script will modify the `bodyType` to the new name with the status effect added to the end. So as long as the effect is active, Armor Adapt will keep the `bodyType` altered.

Patching the config:
You will need to patch the Armor Adapt config (if you read the basic compatibility wiki, you know where it is) to add the status effect to the end of the list under `armorAdaptEffects`. The patch templates provided will help you patch this correctly.