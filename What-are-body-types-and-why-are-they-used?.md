# What are Body Types Exactly?

Well to simply put, body types are alternate appearances to the species that change the general shape of the species. Granted this does not apply if the different shaped version of the species is their own mod. This includes:
***
**Features of Character Customization**

Where a race mod uses color swaps to change the shape of their species (lucario body types, alt slime feet, alt shoggoth bodies, etc)

![A lucario without color code attached and a line of alternate possibilities](https://cdn.discordapp.com/attachments/759560093192290304/894772941554860062/lucario_body_type_example.PNG)
***
**Humanoid Versions of Race Mods** 

This is in regards to mods that change the sprites out but not make a new race to change their anatomy to more vanilla shaped

![Taurikin Race](https://steamuserimages-a.akamaihd.net/ugc/1035212516424374927/5455C49AAFA961D114374FEE794F25E9A0C5D788/?imw=268&imh=268&ima=fit&impolicy=Letterbox&imcolor=%23000000&letterbox=true) ![Humanoid Taurikin](https://steamuserimages-a.akamaihd.net/ugc/983379923034164443/D3C2A08D667D96D4CD4EF108DB0F6610A3BE77C6/?imw=268&imh=268&ima=fit&impolicy=Letterbox&imcolor=%23000000&letterbox=true)

Images from The Taurikin and Taurikin Biped Steam Pages
***

**Versions of Races Mods with Different Anatomy** 

Taking vanilla body shape or other mods and changing their sprites to a different anatomy, tails slapped on don't count.

There are not many examples of this.
***

These different body types sometimes need completely different armor to fit their looks but with setup, Armor Adapt can detect these different body types to apply fitting images automatically.

***

# How are Body Types Detected?

Body types are usually detected in one of three ways, but other ways could be figured out if needed:

> Checking the colors of your current player to see if certain body changes are active or not (used mostly for those body types made by color choices in character creation)

> Checking the size of filled space in your player image (isn't always accurate but may work in some cases)

> Checking vanilla items to see if some kind of vanilla value has been patched (probably something Armor Adapt requested for a value check)

***

# Override Body Type Rules
There is actually a system in place to help make shifting body types easier in Armor Adapt. Armor Adapt allows uses to patch their species into the config for the mod, but the order of these species is actually important.

The species category order goes as follows
* Animal Species
* Custom Body Species
* Custom Head, Chest, and Legs Species
* Custom Chest and Legs Species
* Custom Head and legs Species
* Custom Leg Species
* Custom Chest Species
* Custom Head Species
* Vanilla Body Species

This allows some mods to skip setting up body type folders so as long as they are patching the same species in on a lower category. Say you have a custom body species and someone makes a humanoid mod for it. The custom body species is already patched into custom body species, but if you patch the species again into custom head species, Armor Adapt will recognize the species as custom head species instead.

Although if you have a mod modifying the images of a species to higher category, you'll have to instead make alternate folders for the body type and follow the next guide below.

***

# How to Set Up Your Body Types

Unfortunately you cannot set up the body type detection in-house in your mods. In this case, a change inside Armor Adapt has to be made. A new script will have to be added in `armorAdaptUtil.lua` to detect your body type to be used in `armorAdapt.getSpeciesBodyTable()` which itself will also have to be edited. As for how this script is made can either be provided or have to be discussed with the Armor Adapt developer(s).

What you can do though, is get your folders set up with the body type names with the images already prepared ahead of time. This will make things easier. Although do note that until detection is made for the alt body types, Armor Adapt will assume you only have the `Default` body type.

***

# Why are Body Types Important?

Body types are a part of modding that do not get enough attention in regards to clothing as in most cases duplicate items are often made to abide by these body types. By using armor adapt, the amount of crafting recipes and alternate items can be heavily reduced to just use the same items with different images. Having Armor Adapt consider alternate body types takes a lot of work off mod developers who want to use Armor Adapt.

As well, another reason as to why they are important is simply due to wanting a perfect fit on your player and NPCs.