<a name="wiki-top"></a>Here the biome config file is explained. Each biome has it's own config file. You can find the biome config files in /plugins/TerrainControl/worlds/_worldname_/BiomeConfigs.

## Jump to

* [Biome placement and climate](#biome-placement-and-climate)
* [Terrain generator variables](#terrain-generator-variables)
* [Biome visual settings](#biome-visual-settings)
* [Sapling settings](#sapling-settings)
* [Resources queue](#resources-queue)
* [Custom objects](#custom-objects)
* [Structures](#structures)
* [Mob spawning](#mob-spawning)

##<a name="biome-placement-and-climate"></a>Biome placement and climate
*[Back to top](#top)*

`BiomeSize:4`

> Size of the biome. [[Read More|Biome Placement#wiki-biome-size]]

`BiomeRarity:100`

> Probability of the biome. [[Read More|Biome Placement#wiki-biome-rarity]]

`BiomeColor:0x999900`

> This is the internal (hexadecimal) color for this biome to be used in FromImage mode and on the biome map. [[Read More|Biome Placement#wiki-biome-color]]

`BiomeRivers:true`

> Set this to false to disable rivers flowing through this biome. [[Read More|Biome Placement#wiki-biome-rivers]]

`BiomeRivers:true`

> ***New in [[2.4.5-dev|Version history#wiki-tc-2-4-5-dev]].*** Biome used as river in this biome. Leave this empty to disable rivers flowing through this biome. [[Read More|Biome Placement#wiki-river-biome]]

`IsleInBiome:`

> Determines in which biome this biome will spawn as island. [[Read More|Biome Placement#wiki-isle-in-biome]]

`BiomeIsBorder:`

> Determines to which biome this biome will be border. [[Read More|Biome Placement#wiki-biome-is-border]]

`NotBorderNear:`

> This setting determines next to which biome a **border biome** should not spawn. [[Read More|Biome Placement#wiki-not-border-near]]

`BiomeTemperature:0.8`

> Biome temperature from 0.0 to 1.0.

`BiomeWetness:0.4`

> Biome wetness from 0.0 to 1.0.

`ReplaceToBiomeName:`

> Replace this biome to specified after the terrain has generated. [[Read More|Biome Placement#wiki-replace-to-biome-name]]

##<a name="terrain-generator-variables"></a>Terrain Generator Variables
*[Back to top](#top)*

`BiomeHeight:0.1`

> The height of the biome. 0.0 is half of map height. Doesn't work when `ModeTerrain` in the [[WorldConfig]] is set to OldGenerator. [[Read More|World Height#wiki-biomeheight]]

`BiomeVolatility:0.3`

> How hilly the biome is. Doesn't work when `ModeTerrain` in the [[WorldConfig]] is set to OldGenerator.

`MaxAverageHeight:0.0`

> If this value is greater than 0, then it will affect how much, on average, the terrain will rise before leveling off when it begins to increase in elevation.

> If the value is less than 0, then it will cause the terrain to either increase to a lower height before leveling out or decrease in height if the value is a large enough negative.

`MaxAverageDepth:0.0`

> If this value is greater than 0, then it will affect how much, on average, the terrain (usually at the bottom of the ocean) will fall before leveling off when it begins to decrease in elevation. 

> If the value is less than 0, then it will cause the terrain to either fall to a lesser depth before leveling out or increase in height if the value is a large enough negative.

`Volatility1:0.0`

`Volatility2:0.0`

> Another type of noise. This noise is independent from the place in the biome. [[Read More|World Height#wiki-volatility1]]

`VolatilityWeight1:0.5`

`VolatilityWeight2:0.45`

> Adjusts the weight of the corresponding volatility settings. This allows you to change how prevalent you want either of the volatility settings to be in the terrain.

`DisableBiomeHeight:false`

> Disables all noises except Volatility1 and Volatility2. Disables default block chance from height: normally lower areas are filled with stone and higher areas are air. If you set this to true, you will get a Nether/Skylands-like world (depending on the values used in CustomHeightControl).

`CustomHeightControl:0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0`

> List of custom height factor, 17 double entries, each entire control of about 7 blocks height from down. Positive entry - better chance of spawn blocks, negative - smaller. Used to surpress or force landmass on a certain height. You can for example make underground caves or floating islands with this. [[Read More|World Height#wiki-customheightcontrol]]

`SurfaceBlock:2`

> Surface block id of the biome. Most biomes use grass (id=2) as surface block. See the [Minecraft Wiki](http://www.minecraftwiki.net/wiki/Data_values) for the possible block ids.

`GroundBlock:3`

> Ground block of the biome. Most biomes use dirt (id=3) as ground block.

`UseWorldWaterLevel:true`

> ***New in [2.2.1](https://github.com/Wickth/TerrainControl/wiki/Version-history#wiki-tc-2-2-1-dev)*** Set this to false to use the WaterLevelMax, WaterLevelMin, WaterBlock and IceBlock of this biome (see below). Set this to true to use the WaterLevelMax, WaterLevelMin, WaterBlock and IceBlock inside the [[WorldConfig]].

`WaterLevelMax:64`

`WaterLevelMin:0`

> ***New in [2.2.1](https://github.com/Wickth/TerrainControl/wiki/Version-history#wiki-tc-2-2-1-dev)*** Set water level. Every empty block between these levels will be filled with the block from WaterBlock. Only works if UseWorldWaterLevel is set to false.

`WaterBlock:9`

> ***New in [2.2.1](https://github.com/Wickth/TerrainControl/wiki/Version-history#wiki-tc-2-2-1-dev)*** BlockId used as water in WaterLevel. Only works if UseWorldWaterLevel is set to false.

`IceBlock:79`

> ***New in [2.2.1](https://github.com/Wickth/TerrainControl/wiki/Version-history#wiki-tc-2-2-1-dev)*** BlockId used as ice. Only works if UseWorldWaterLevel is set to false.

`ReplacedBlocks:None`

> With this setting, you can replace some blocks. 
> 1=57 will replace all stone (id=1) with diamond blocks (id=57).
> 1=57(80-100) will replace all stone with diamond blocks, but only between layer 80 and 100. ***Are layers 80 and 100 included?***
> You can combine multiple rules using a "," . For example, if I want to replace all grass (id=2) with mycelium (id=110) between layers 100 and 256 and replace all stone with diamond blocks, I would write 2=110(110-256),1=57

> As of [[2.3.1-dev|Version history#wiki-tc-2-3-1-dev]] there is a new syntax: `(blockIdFrom,blockIdTo),(anotherBlockIdFrom,anotherBlockIdTo),(etc.)`. You can also use the advanced syntax:
`(blockIdFrom,blockIdTo,blockDataTo,minHeight,maxHeight),(etc.)`. 

> Some examples:

> `(1,57)` Replace all stone to diamond blocks.

> `(1,57),(2,110,0,112,127)` Replace all stone (id=1) to diamonds blocks (id=57) and all grass (id=2) from layers 112 to 127 to mycelium (id=110).

`disableNotchPonds:false`

> ***Removed as of [2.2.3](https://github.com/Wickth/TerrainControl/wiki/Version-history#wiki-tc-2-2-3-dev). Use the SmallLake resource in the resource queue.*** Previously: set this to true to disable [this](http://www.minecraftwiki.net/wiki/Generated_Structures#Lakes) kind of lakes.

##<a name="wiki-biome-visual-settings"></a>Biome visual settings
*[Back to top](#top)*

> Warning: these settings will only work for clients with the single player version of Terrain Control installed!

> These colors are hexadecimal colors. The first two digits are the red component (from 00 to ff), the third and fourth digit are the green component and the last two digits are the blue component. [Here](http://www.computerhope.com/htmcolor.htm) you could find a lot of possible values, but remember that you have to replace the # with 0x (so #7ba5ff is 0x7ba5ff). Most of these values are multipliers, so that the color you choose gets multiplied with the default color.

`SkyColor:0x7ba5ff` 

> Color for the sky.

`WaterColor:0xffffff`

> Color multiplier for the water.

`GrassColor:0xffffff`

> Color for the grass (block and tall grass). Use `GrassColorIsMultiplier` to set whether this is the actual grass color, or just a multiplier.

`GrassColorIsMultiplier:true`

> ***New in [2.3.2-dev](https://github.com/Wickth/TerrainControl/wiki/Version-history#wiki-tc-2-3-2-dev)***
> Whether the grass color is a multiplier.
> If you set it to true, the color will be based on this value, the `BiomeTemperature` and the `BiomeWetness`.
> This was the default behaviour before 2.3.2.
> If you set it to false, the grass color will be just this color.

`FoliageColor:0xffffff`

`FoliageColorIsMultiplier:true`

> Color for the oak leaves. Works just like `GrassColor` and `GrassColorIsMultiplier`. `GrassColorIsMultiplier` was added in 2.3.2-dev. Doesn't affect birch, jungle and pine leaves.

##<a name="sapling-settings"></a>Sapling settings
> ***New in [[2.3.1-dev|Version history#wiki-tc-2-3-1-dev]]***. This setting is the place of the Sapling resource. Because it isn't a resource that affects the initial generation, it has been placed apart from other resources in the Resources queue (see below). However, the syntax of the Sapling resource is almost identical to the syntax of the [[Tree resource|Resources queue#wiki-tree]]. Only the first argument is different: instead of being the frequency it is the SaplingType. The SaplingType can be ALL, 0 (oak), 1 (redwood), 2 (birch) or 3 (jungle).

`Sapling(SaplingType,Tree,TreeChance[,AnotherTree,AnotherTreeChance[,...]])`

> Example: 

>`Sapling(2,Forest,50,MyCustomBirch,100)`

> Only affects birch saplings. 50% chance to spawn a normal birch tree, 50% chance to spawn the BO2 MyCustomBirch.

##<a name="resources-queue"></a>Resources queue
*[Back to top](#top)*

> In the resources queue you can add, modify and remove the things that populate your world (trees, ores, etc.). On [[this page|Resources queue]] each resource is explained.

> Here is a small cheatsheet:

    SmallLake(Block[.BlockData],Frequency,Rarity,MinAltitude,MaxAltitude)
    UnderGroundLake(MinSize,MaxSize,Frequency,Rarity,MinAltitude,MaxAltitude)
    Dungeon(Frequency,Rarity,MinAltitude,MaxAltitude)
    Ore(Block[.BlockData],Size,Frequency,Rarity,MinAltitude,MaxAltitude,BlockSource[,BlockSource2,BlockSource3.....])
    UnderWaterOre(Block,Size,Frequency,Rarity,BlockSource[,BlockSource2,BlockSource3.....])
    CustomObject(CustomObjectName[,AnotherCustomObjectType.....])
    Tree(Frequency,TreeType,TreeType_Chance[,Additional_TreeType,Additional_TreeType_Chance.....])
    Plant(Block[.BlockData],Frequency,Rarity,MinAltitude,MaxAltitude,BlockSource[,BlockSource2,BlockSource3.....])
    Grass(Block,BlockData,Frequency,Rarity,BlockSource[,BlockSource2,BlockSource3.....])
    Reed(Block,Frequency,Rarity,MinAltitude,MaxAltitude,BlockSource[,BlockSource2,BlockSource3.....])
    Cactus(Block,Frequency,Rarity,MinAltitude,MaxAltitude,BlockSource[,BlockSource2,BlockSource3.....])
    Liquid(Block,Frequency,Rarity,MinAltitude,MaxAltitude,BlockSource[,BlockSource2,BlockSource3.....])
    AboveWaterRes(Block,Frequency,Rarity)
    Vines(Frequency,Rarity,MinAltitude,MaxAltitude)

As of [[2.4.5-dev|Version history#wiki-tc-2-4-5-dev]], Vein has been added:

    Vein(Block[.Data],MinRadius,MaxRadius,Rarity,OreSize,OreFrequency,OreRarity,MinAltitude,MaxAltitude,BlockSource[,BlockSource2,..])

##<a name="custom-objects"></a>Custom objects
*[Back to top](#top)*

`BiomeObjects:`

> ***New in [[2.3.4-dev|Version history#wiki-tc-2-3-4-dev]]*** A list of custom object names, seperated by a comma(`,`). If you use the keyword `UseBiome` as a custom object name (for example in the Tree, CustomObject or the Sapling resource), it will spawn one of these objects.

##<a name="structures"></a>Structures
*[Back to top](#top)*

***All structure settings are new in [[2.4.4-dev|Version history#wiki-tc-2-4-4-dev]]***

> Here you can find some settings for the structures. Keep in mind that if you disable the structure in the [[WorldConfig]], the structure won't spawn, regardless of these settings.

`StronholdsEnabled:true`

> If you set this to false, Minecraft will try to find a good stronghold position in a nearby biome where strongholds can spawn. If that fails, it will place the stronghold anyway in this biome.

`NetherFortessesEnabled:true`

> Whether Nether fortresses can start in this biome. Because the structure is so large, large parts of it can spawn in a neighbor biome.

`VillageType:disabled`

> The type of the village. Set it to `disabled` to disable villages, set it to `wood` to spawn a wooden village and set it to `sandstone` to spawn a sandstone village. Values are case-sensitive.

`MineshaftRarity:1`

> The Mineshaft rarity. 0 is no mineshafts, 1 is vanilla, 2 is like Minecraft Beta 1.8pre1 and 100 makes your biome a wooden chaos.

`RareBuildingType:disabled`

> The type of the rare building in this biome. Can be `desertPyramid`, `jungleTemple`, `swampHut` or `disabled`. Values are case-sensitive.

##<a name="mob-spawning"></a>Mob spawning
*[Back to top](#top)*

> Terrain Control has some basic mob spawning support built in.

> However, these settings only work for custom biomes. That's why as of [2.2.4](https://github.com/Wickth/TerrainControl/wiki/Version-history#wiki-tc-2-2-4) these settings don't appear for non-custom biomes.

> There are three different mob types: monsters, passive creatures and water creatures. Mobs always spawn in groups. You can then add a mob group to the correct list.

> The syntax of a group is like this:

> `{"mob": "Ocelot", "weight": 10, "min": 2, "max": 6}`

> As you can see, a mob group consists of several key:value pairs, seperated by a comma. All text is surrounded with double quotes. Two curly brackets mark the beginning and the end of the group. The syntax used here is called JSON.

> All groups are placed together in a list syntax, which looks like this:

> `[{group},{anothergroup},{etc.}]`

> A few examples:

> `[{"mob": "Sheep", "weight": 12, "min": 4, "max": 4}, {"mob": "Pig", "weight": 10, "min": 4, "max": 4}]`

> Spawn sheeps and pigs. Sheeps have a higher weight than pigs. Both always spawn in groups of 4.

> `[{"mob": "Sheep", "weight": 12, "min": 3, "max": 12}`

> Spawn just sheep in groups from 3 to 12.

`spawnMonstersAddDefaults:true`

> Set this to true to spawn the normal monsters for this biome and the monsters listed at spawnMonsters.

> Set this to false to spawn only the monsters listed at spawnMonsters.

`spawnMonsters:[]`

> List of (additional) monsters to spawn. Vanilla values:

>     [{"mob": "Spider", "weight": 10, "min": 4, "max": 4}, {"mob": "Zombie", "weight": 10, "min": 4, "max": 4},
>     {"mob": "Skeleton", "weight": 10, "min": 4, "max": 4}, {"mob": "Creeper", "weight": 10, "min": 4, "max": 4},
>     {"mob": "Slime", "weight": 10, "min": 4, "max": 4}, {"mob": "Enderman", "weight": 1, "min": 1, "max": 4}]

`spawnCreaturesAddDefaults:true`

> Set this to true to spawn the normal creatures (pigs, sheeps, cows, etc.) and the creatures listed at spawnCreatures.

> Set this to false to spawn only the creatures listed at spawnCreatures.

`spawnCreatures:[]`

> List of (additional) normal creatures to spawn. Vanilla values:

>     [{"mob": "Sheep", "weight": 12, "min": 4, "max": 4}, {"mob": "Pig", "weight": 10, "min": 4, "max": 4},
>     {"mob": "Chicken", "weight": 10, "min": 4, "max": 4}, {"mob": "Cow", "weight": 8, "min": 4, "max": 4}]

`spawnWaterCreaturesAddDefaults:true`

> Set this to true to spawn the water creatures (by default just the squid) and the water creatures listed at spawnWaterCreatures.
> Set this to false to spawn only the water creatures listed at spawnWaterCreatures.

`spawnWaterCreatures:[]`

> List of (additional) water creatures to spawn. Vanilla values: 

> `[{"mob": "Squid", "weight": 10, "min": 4, "max": 4}]`