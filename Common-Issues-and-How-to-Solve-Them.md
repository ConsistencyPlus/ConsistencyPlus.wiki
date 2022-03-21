# This list contains common issues and their solutions.  This list will be updated as we release more updates and as we solve issues.

## Issue: I can't break any Consistency+ Blocks/Block breaking takes a long time and drops nothing
Solution: 0.3.1 has this issue due to the lack of our blocks in the pickaxe.json tag introduced in 1.17.  Updating to 0.3.3 or higher solves this issue.

More Information: 1.17 added tags that include all blocks mineable with certain tools.  When we updated to 1.17, we forgot to add our blocks to this tag, meaning that you couldn't easily break them in survival.

## Issue: Crafting Quartz blocks doesn't work/Polished Quartz shares the same recipe as regular Quartz blocks/Purpur blocks smelt into themselves and not smooth purpur
Solution: This was an issue present in the 0.3.x versions.  Updating to 0.4.x fixes this issue, as some of our recipes created by the generator were broken in 0.3, and we accidentally let a few of the broken ones slip into the update

More Information: Because we generate nearly all of our models, blockstates, and recipes using a program, it is more likely for something like this to slip through without us noticing. If you find a broken recipe, please let us know!

## Issue: My performance is extremely low/There's lots of lag spikes and TPS Drops
Solution: This is an issue with 0.4.0.  Make sure you are using at least 0.4.1, as this version has a solution to the performance issue.  Always try to be on the latest version, as we tend to drop support for older updates fairly quickly once a new one has entered development.

More Information: 0.4.1-rc.1 introduces a library made by one of our team members called Stonecutter Recipe Tags.  This allows us to take the ~7000 stonecutter recipe files present in 0.4.0 and bring the number down to about 100 files.

## Issue: Stonecutters are acting weird on servers, but work fine in singleplayer
Solution: 0.4.1-rc.1 has an issue with stonecutter tags not working server-side, so make sure you are using 0.4.1-rc.2 or onward.

More Information: We still have no idea what caused this issue, but with some help we were able to create a workaround to fix the issue for versions after 0.4.1-rc.1.

## Issue: Turtle Armor renders as invisible/missing when using Optifine
Solution: This is another 0.4.0 issue that was fixed in 0.4.1-rc.1 onward.  Generally you should always make sure that you are using the latest full release OR release candidate.

More Information: Another bug where we don't really know why it was broken, but we were able to fix it by looking at the errors in the log.  Despite a lot of developers being pretty Anti-Optifine, we're pretty chill about it because our team formed due to connections in the Optifine Discord.

## Issue: What are the "deprecated" blocks, and why do I have some in my inventory now?
Solution: Sometimes, we'll refactor or remove some of our older blocks to use item IDs that were more consistent to our current naming scheme/the vanilla names.  By doing so, we had to deprecate a lot of blocks with the old IDs.

More Information: Don't worry - your blocks are not lost!  By placing the deprecated blocks, you can convert them to the new versions.  Deprecated blocks that have already been placed may still need to be converted, however this should not be an issue if you are playing a version released after 0.3.  We will be completely removing all of the deprecated blocks at some point, so make sure you've used them by then.  We'll let users know well in advance before we remove them, though.

## Issue: Why aren't Consistency+ blocks craftable in the stonecutter anymore?
Solution: If you're using Forge, you likely forgot to install Stonecutter Recipe Tags.  On Fabric, SCRT is included by default, but needs to be installed manually on Forge.

More Information: 0.4.2 now uses Architectury to support Forge and Fabric using shared code and assets, but they are both different enough to cause problems.  One of these is not being able to include SCRT in the mod by default on Forge, meaning that Forge users have to manually download and add it to their mods folder.

## Issue: Why isn't copper oxidizing/wax-able/scrape-able? 
Solution: This was an issue with 0.5.0-rc.2 on Fabric.  If you're using this version, it is highly recommended to downgrade to rc.1 or upgrade to rc.3 once it releases.

More Information: 0.5.0-rc.2 has a number of issues, with that being one of the larger ones.

## Issue: I can't load into a world on Forge/Forge crashes when I load a world
Solution: This is another problem with 0.5.0-rc.2.  If a minecart is placed in a loaded chunk, the game crashes.  

More Information: This was another rc.2 bug that slipped into a release that is patched out in future versions.  Again, it is recommended to upgrade (or downgrade) to a version besides rc.2 if possible to avoid this and other issues.

## Issue: I just fell through a build/I can walk through some blocks
Solution: Yet another 0.5.0-rc.2 oddity causes 5 types of blocks (Carved Quartz, Carved Bone, Chiseled Bone, Bone Pillars, and Bone Corner Pillars) to lose their hitboxes.

More Information: We still aren't really sure how this happened or why only these specific blocks were affected, but like the other 0.5.0-rc.2 issues, these are fixed in future versions and it is highly recommended to upgrade.