## What is Consistency+?

Consistency+ is a mod that originally aimed to fix inconsistencies in what building blocks are offered in the vanilla game, but has expanded far beyond this original goal.  Since we started, we've added multiple thousand blocks, and continue to develop the mod into the behemoth that its become.  We've slowly migrated into a mod that adds the same sets of building block types across some of the more common materials used for building, going much further beyond we had ever thought.

## What block sets will be in the mod?

To see a full list of which block types and material types we cover, see [this page.](https://github.com/ConsistencyPlus/ConsistencyPlus/wiki/Supported-Block-and-Material-Types)  A few pages of our wiki are dedicated to listing and showing what blocks are in the mod, so if you're curious then the best way to see everything we have to offer is to give them a read!

## What versions are supported? Will you be making a Forge/Bedrock/Older version (1.12/1.8) port?

As of 0.5, Forge and Fabric/Quilt 1.18+ are supported through the use of Architectury.  Support for 1.17 and below has been dropped for the time being, however we may do backports in the future.  Our focus as of 0.5 is on 1.18 and 1.19

Ports to older versions/other loaders are unlikely, and unless someone else is willing to help with the port/maintain the version, will not happen anytime soon.  The main problem is the size of the mod. Because we add so much, porting to older versions, even just a few versions back, is a long and tedious process that takes too much time for what its worth.  

## Do I need any other mods to run Consistency+?

Depending on what loader you use, you may need a few.

For Fabric:
* [Fabric API](https://modrinth.com/mod/fabric-api/versions)

For Quilt:
* [Quilted FAPI/QSL](https://modrinth.com/mod/qsl/versions)

For Forge:
* [Stonecutter Recipe Tags](https://modrinth.com/mod/stonecutter_recipe_tags/versions)

For **All Loaders**:
* [Architectury](https://modrinth.com/mod/architectury-api/versions)

On Fabric, Stonecutter Recipe Tags is part of the mod, however with Forge you need to add it manually in order to have Consistency+ blocks accessible via the stonecutter.  All loaders will need Architectury, so make sure you download the correct version for the loader you plan on using!


## Does Consistency+ have any form of config or settings menu?

Not yet, however this is planned. When we do add a config, there are a few options we have planned.  The first of these is a way to disable stones dropping their cobbled form when mined without silk touch.  After a lot of feedback and testing, we added some new recipes in order to make this change less tedious, however we still want to give users the option to disable it without a datapack.

The second idea we've had for quite some time is to allow users to enable/disable blocks/block sets they do not want to use.  How we execute this is still being planned and discussed, however it will likely just make "disabled" blocks not show up in the creative inventory, and not be obtainable in survival.

## Does Consistency+ support other mods?

Not yet, although it does work with some mods that extend their content to modded blocks, like mixed double slab mods such as [Refabricated Slabs](https://www.curseforge.com/minecraft/mc-mods/refabricated-slabs).  

Our plan is to develop an add-on system to allow mod developers to add support for Consistency+ block types/recipes through modules that can be dropped in with the base mod. These add-ons will also be usable as standalone mods, but will be recommended for use with Consistency+.
The current plan for add-ons will be to have 3 types:
1. Content Add-ons
2. Compatibility Add-ons
3. Extension Add-ons

Content add-ons simply add more content to C+, whether that be extra sets not included in the base mod, or adding new features to fix other consistencies.

Compatibility add-ons will be for compatibility with other mods.  This has 2 big purposes - Adding Consistency Plus-styled sets to modded blocks (For example, taking a modded stone like Quark's Marble and giving it missing variants), and adding new block types to the C+ lineup (For example, taking a modded block type like the circular pattern blocks from Blockus and creating versions for the C+ block sets)

Extension add-ons are a wildcard, and cover whatever doesn't fit the two above categories.  They're more similar to content add-ons, but for things outside the vast scope of C+



## How do you guys add so much?

Our team has a few methods of cranking out content at the pace we do (usually large bursts of content spread out over a few months).
One of our members created a program during our early days that creates json files quickly and efficiently.  This substantially sped up creation of blockstates, item models, block models, loot tables, and more throughout the development of the mod.

To access the generator, visit [here](https://github.com/Deviouslrd/json-generator). This is a public program, and as such, use it as much as you want.

Recently we've been experimenting with Intellij's powerful renaming tools, plus a plugin that can batch-rename files.  Using this method, we can add entire block sets with minimal effort, and was utilized for 0.5.0 to add over 12 full new block sets in only a few weeks.


## How many blocks are you going to add?

Our final block count will be well over 10,000, assuming the game can keep up. We've had to implement many performance-saving methods along the way to cut down on file count and size, and due to constant scope and roadmap changes we don't fully know when we're gonna reach "the end" aside from maintaining C+ as Mojang continues to maintain Java.

If you want to see a more in-depth list of what we have planned (that we try and keep updated!), check out [our project boards](https://github.com/orgs/ConsistencyPlus/projects) and the other pages in this wiki.  If you want to drop in and talk to us directly about what we have planned, you can always reach us by [discord](https://discord.gg/VeNX7h8bAK).  

## How do I contribute?

The best way to get in contact with us is through [our discord](https://discord.gg/VeNX7h8bAK).  This is how our team first gathered, and where we announce stuff/talk about the mod the most.  If you want to contribute, you can talk to us there, as we are always looking for people willing to help out, as this is a very ambitious project.  We mainly are looking for developers, translators, artists, and people interested in testing our beta builds!

Also read [Contributing.md](https://github.com/ConsistencyPlus/ConsistencyPlus/blob/master/CONTRIBUTING.md) for more information about the different ways you can contribute.

## Will the blocks have CTM (Connected Texture Mapping) support?

While C+ will not have built in CTM, we have teamed up with Xokz, the creator of CTM Overhaul to create an addon that support Consistency+ blocks.  You can find the pack on Curseforge [here](https://www.curseforge.com/minecraft/texture-packs/ctm-overhaul-consistency-edition), although it is in need of updating, as many new blocks have been added, and the existing blocks have undergone many texture revisions. 

We will also look into supporting more CTM formats in the future, but it is not a high priority. Currently the Optifine/McPatcher format is the only one supported, so it should work with any mod that uses that format.  If you're a resource pack developer interested in working with us to bring C+ to other CTM formats, we'd be happy to hear from you!
