## What block variants will be in the mod?

To see a full list of which block types and material types we cover, see [this page.](https://github.com/ConsistencyPlus/ConsistencyPlus/wiki/Supported-Block-and-Material-Types)

## Will you be making a Forge/Bedrock/Older version (1.12/1.8) port?

We have looked into making ports of the mod, but it remains uncertain if we will.  We would prefer to stay on Fabric (and move to Quilt once it provides benefits that would help our mod), but may look into porting to other modloaders, older versions, or other versions of Minecraft. Our license would allow for anyone to make such a port, although we would prefer you ask us/get in touch first if you plan on doing so.  

Right now the main problem with porting is the amount of content and files, paired up with the libraries we use.  The sheer amount of files in the mod is already well over 10,000, and hit 20k at one point before we optimized it using [Jay's Stonecutter Recipe Tag library](https://github.com/TropheusJ/stonecutter-recipe-tags).  

## Does Consistency+ support other mods?

Not yet, although it does work with [Refabricated Slabs](https://www.curseforge.com/minecraft/mc-mods/refabricated-slabs), a mod that allows you to stack two different slabs into one block!

Our plan is for our addon system (coming sometime around 1.0) to allow mod developers to add support for Consistency+ block types/recipes through modules that can be dropped in with the base mod.

## How do you guys add so much?

One of our team members has developed a program that can generate blockstate files, block models, loot tables, recipes, and more at the press of a button. This substantially speeds up development of the mod, allowing us to have added nearly 2000 blocks in just 9 months of on-and-off development from a small team and many other contributors.

To access the generator, visit [here](https://github.com/Deviouslrd/json-generator). This is a public program, and as such, use it as much as you want.

## What else will we be adding/Have you added?

More Dyeable things, such as:

* Dyed Ice*
* Dyed glowstone*
* Dyed Tinted Glass*
* Dyed redstone lamps

Random one-off blocks and items, such as:

* Soul Jack'O'Lanterns*
* Storage blocks for things like charcoal, gunpowder, flint, etc
* More random blocks we feel like adding as development continues
* Copper Nuggets*
* Turtle Armor to go with the turtle helmet*

*: Implemented as of 0.4.1

## How many blocks are you going to add?

Too many.  We currently do not have a final count due to constant roadmap changes regarding how far we want to take the concept (Spoiler alert, we like to go overkill), so the final block count will almost certainly fluctuate often.  It will likely be upwards of 6000.

If you want to see a more in-depth list of what we have planned, check out [our project boards](https://github.com/orgs/ConsistencyPlus/projects) and the other pages in this wiki.

## How do I contribute?

The best way to get in contact with us is through [our discord](https://discord.gg/VeNX7h8bAK).  This is how our team first gathered, and where we announce stuff/talk about the mod the most.  If you want to contribute, you can talk to us there, as we are always looking for people willing to help out, as this is a very ambitious project.

Also read [Contributing.md](https://github.com/ConsistencyPlus/ConsistencyPlus/blob/master/CONTRIBUTING.md) for more information about the different ways you can contribute.

## Will the blocks have CTM (Connected Texture Mapping) support?

We have teamed up with Xokz, the creator of CTM Overhaul to create an addon that support Consistency+ blocks.  You can find the pack on Curseforge [here](https://www.curseforge.com/minecraft/texture-packs/ctm-overhaul-consistency-edition)

We will likely look into supporting more CTM formats, as currently the Optifine format is the only one supported.
