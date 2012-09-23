***This page is about the BO2 objects in the development builds. Both the BO2s and this page are work-in-progress. The old page about the BO2s in the stable builds can be found [[here|BO2 objects in 2.2]].***

BO2 objects (also called BO2 plugins or BOBs) are one of the most powerful features of Terrain Control. They are custom objects that can be added to your world. That could be anything (if it is not too large), like custom trees, bushes, buildings, ruins, ponds, etc.

## Getting BO2s
You can create BO2 objects using one of the following tools:

* [Better BOB](http://faskerstudio.com/minecraft/BBOB/) - an application that builds 3D objects for minecraft in 2D layer by layer. Can also import schematic files. Windows-only.
* [s2b](https://github.com/MassiveCraft/s2b) - schematic to bo2 converter. Can convert a lot of schematic files at once. Requires Ruby.

Alternatively, you can download hundreds of premade BO2 objects here:

* [BO2 objects at MassiveCraft](http://massivecraft.com/plugins/terraincontrol)
* [BO2 objects by mysource](http://www.kartwork.de/bukkit/)

## Placing the BO2s in your world
Place all BO2s in the CustomObjects folder. On multiplayer this folder can be found in plugins/TerrainControl/CustomObjects. ***TODO: singleplayer***

After all the objects are placed in that folder, you can now add them to your world. There are several ways to do this:

* Add them to the list in the [[WorldConfig]] ***TODO: what list?***. Use the `SpawnInBiome` setting in the BO2 file to set in what biome they can spawn. 
* Add them to the `CustomObjects` function in the [[Resources queue]].
* For trees: add them to the `Tree` function in the [[Resources queue]]. They will spawn along with the other trees at the world generation.
* Also for trees: add them to the `SaplingSettings` in the [[BiomeConfigs]]. They will now grow from saplings

## The settings in the BO2 files
In each BO2 file you can find some settings to customize how the BO2 object will spawn.

***TODO: Check for outdated settings/descriptions!***

`[META]`

`version=2.0`

> The version of the BOB object. Currently we are at version 2.0, that's why the file extension is .bo2. Don't change this!

`spawnOnBlockType=2`

> The block ids for the object to spawn on. Seperate multiple values using a '**,**', so spawnOnBlockType:2,3 enables the BO2 spawn on both grass and dirt. See the [Minecraft Wiki](http://www.minecraftwiki.net/wiki/Data_values) for block ids.

`spawnSunlight=True`

> A flag if this object can spawn on sunlit ground.

`spawnDarkness=True`

> A flag if this object can spawn in total darkness. This includes skylight, so if you set this to false, this BO2 won't spawn if an area is generated at night. ([source](http://dev.bukkit.org/server-mods/terrain-control/forum/41851-entire-regions-no-bo2-generation/#p2))

`spawnWater=False`

> A flag if this object can spawn under water. Note if the object is tall enough, it might portrude from the water.

`spawnLava=False`

> A flag if this object can spawn under lava.

`underFill=False`

> A flag to determin if the object should have its base filled underneath of any gaps after placing. The gaps will be filled with the block specified in spawnOnBlockType.

`randomRotation=True`

> A flag to determin if the object can be rotated randomly 0, 90, 180 or 270 degrees on placing. A branch block will be oriented based on the branch direction, however with this flag set, it can appear in any direction.

`dig=True`

> A flag to determin if the object should dig out the sides of its area. This will reduce the frequency bailout chance drasticly.

`tree=False`

> A flag to determin if this object should grow from saplings.

`needsFoundation=True`

> A flag to determin if the object requires a preexisting foundation. If this is false, the object MIGHT spawn floating.

`rarity=100`

> A 1 to 100 chance the object will spawn in any given chunk. However, each whole 100 value represents a spawn attempt, then the remaining is a precentage again: rarity=320 means that there will be 3 spawn attempts plus a 20% chance of a 4th.

`collisionPercentage=30`

> A 1 to 100 percent of the total object that is allowed to collide with the terrain. With the dig flag set to false, collsion blocks are removed, with the dig flag of true, collsion blocks from the object will override terrain.

`spawnElevationMin=0`

> An integer indicating the minimum elevation the base of the object can spawn at.

`spawnElevationMax=200`

> An integer indicating the maximum elevation the base of the object can spawn at.

`spawnInBiome=All`

> A list of strings of possible biomes the object can spawn in. The possibilities are "All" or a name of a biome, such as "Taiga" or "Desert". Names need to **exactly** match the biome names. You can add multiple biomes with a comma like this: `spawnInBiome:Taiga,Desert`. Don't type spaces between the comma and the biome name!

`groupId=`

> A string containing the group id this object belongs to. Objects with the same groupId can spawn near each other. (If group ID is absent, or "", no other group information needs to be loaded, or saved to file)

`branch=false`

> A flag to determin if this object should spawn from branch blocks.

`diggingBranch=false`

> A flag to determin if the branch block is allowed to override existing blocks in the object. If false if the branch would overlap the existing object, it fails to be added, and the branch fails completely.

`branchLimit=6`

> The maximum number of branches a single object can have before the branch engine stops adding branches.

`groupFrequencyMin=1`

> The minimum number of objects from a group that are attempted to be placed near each other.

`groupFrequencyMax=5`

> The maximum number of objects from a group that are attempted to be placed near each other. (groupFrequency is calculated for each normal frequency attempt(!), so be careful about setting your numbers too high)

`groupSeperationMin=0`

> The minimum distance between group objects when spawning.

`groupSeperationMax=5`

> The maximum distance between group objects when spawning.

`[DATA]`
> Here follows a list of all blocks in the BO2. Should automatically be created by the BO2 application.

