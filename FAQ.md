## What block variants will be in the mod?

To see a full list of which block types and material types we cover, see [this page.](https://github.com/ConsistencyPlus/ConsistencyPlus/wiki/Supported-Block-and-Material-Types)

## What versions are supported? Will you be making a Forge/Bedrock/Older version (1.12/1.8) port?

As of version 0.4.1, only Fabric 1.17 and 1.18 snapshots are supported. However, with 0.4.2, we are planning to support Fabric and Forge for 1.16.x, 1.17.x, and 1.18.x snapshots simultaneously.

As for other ports, the main issue lies in the sheer number of blocks that we add. Chances are that older Forge support is possible, but we aren't sure if it's worth doing so. Legacy Fabric would be easier, but whether or not the port is worth the effort is questionable. As for Bedrock, that would require so many changes that it's likely not happening.  Ports to other modloaders are not planned, and as just as unlikely

## Does Consistency+ support other mods?

Not yet, although it does work with some versions of [Refabricated Slabs](https://www.curseforge.com/minecraft/mc-mods/refabricated-slabs), a mod that allows you to stack two different slabs into one block!  

Our plan is for our addon system (coming sometime around 1.0) to allow mod developers to add support for Consistency+ block types/recipes through modules that can be dropped in with the base mod.

## How do you guys add so much?

One of our team members has developed a program that can generate blockstate files, block/item models, loot tables, recipes, and more at the press of a button. This substantially speeds up development of the mod, allowing us to have added nearly 2000 blocks since the start of the project in December 2020.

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

Too many.  We currently do not have a final count due to constant roadmap changes regarding how far we want to take the concept (Spoiler alert, we like to go overkill), so the final block count will almost certainly fluctuate often.  It will likely be upwards of 10000 including slabs, stairs, walls, and gates.

If you want to see a more in-depth list of what we have planned, check out [our project boards](https://github.com/orgs/ConsistencyPlus/projects) and the other pages in this wiki.

## How do I contribute?

The best way to get in contact with us is through [our discord](https://discord.gg/VeNX7h8bAK).  This is how our team first gathered, and where we announce stuff/talk about the mod the most.  If you want to contribute, you can talk to us there, as we are always looking for people willing to help out, as this is a very ambitious project.  We mainly are looking for developers, translators, and people interested in testing our beta builds!

Also read [Contributing.md](https://github.com/ConsistencyPlus/ConsistencyPlus/blob/master/CONTRIBUTING.md) for more information about the different ways you can contribute.

## Will the blocks have CTM (Connected Texture Mapping) support?

We have teamed up with Xokz, the creator of CTM Overhaul to create an addon that support Consistency+ blocks.  You can find the pack on Curseforge [here](https://www.curseforge.com/minecraft/texture-packs/ctm-overhaul-consistency-edition)

We will look into supporting more CTM formats in the future, but it is not a high priority. Currently the Optifine/McPatcher format is the only one supported, so it should work with any mod that uses that format.
