<a name="wiki-top"></a>Here the biome config file is explained. Each biome has it's own config file. You can find the biome config files in /plugins/TerrainControl/worlds/_worldname_/BiomeConfigs.

## Jump to

* [Biome placement and climate](#biome-placement-and-climate)
* [Terrain generator variables](#terrain-generator-variables)
* [Biome visual settings](#biome-visual-settings)
* [Resources queue](#resources-queue)
* [Mob spawning](#mob-spawning)

##<a name="wiki-biome-placement-and-climate"></a>Biome placement and climate
*[Back to top](#top)*

`[[BiomeSize]]:4`

> Size of the biome. Similar to LandSize in the [[WorldConfig.ini|WorldConfig]] it can be set from 0 to GenerationDepth. It is used to change the size of biomes, but does not work on Ocean and River biomes by default. To change the absolute size of all biomes with one setting, change the GenerationDepth value in your [[WorldConfig]].

> BiomeSize does not directly define how big a biome has to be but on which zoom layer it will be generated, for more background information see [Khoorns explanation of the layer system](http://dev.bukkit.org/server-mods/terrain-control/forum/29087-some-explanation/).

> Generally, smaller numbers will lead to bigger biomes, but note that sometimes many small biomes (with high BiomeRarity and high BiomeSize) might cover more ground, because they fit in smaller spots than big biomes do.

`BiomeRarity:100`

> Probability of the biome. Higher numbers = higher change to spawn that biome. Each biome has a change of *BiomeRarity of that biome*/*Sum of all BiomeRarities of that biome type*.

> `IsleBiomes` and `BorderBiomes` are also limited by the settings `IsleInBiome`, `BiomeIsBorder` and `NotBorderNear`.

`BiomeColor:0x999900`

> This is the internal (hexadecimal) color for this biome. It doesn't appear anywhere in your world. It is used for two thing:

> * The color in the map created by `/tc map`.

> * If you are generating the biomes by image, this color must **exactly** match this value. Note: most image editors display hexadecimal colors as #****** instead of 0x******.

`BiomeRivers:true`

> Set this to false to disable rivers flowing through this biome.

`IsleInBiome:`

> If, and only if, this biome is added as an isle in the WorldConfig.ini, this setting determines in which biome this biome should spawn. If this is left empty, this biome won't spawn.

`BiomeIsBorder:`

> If, and only if, this biome is added as a border biome in the WorldConfig.ini, this setting determines next to which biome this biome should spawn. If this is left empty, this biome won't spawn.

`[[NotBorderNear]]:`

> If, and only if, this biome is added as a border biome in the WorldConfig.ini, this setting determines next to which biome this biome should **not** spawn. As an example you can set the Beach Biome's NotBorderNear-value to "Swampland" to prevent beaches to be generated between ocean and swampland.

> Please note that this is not a way to avoid two NormalBiomes (such as desert and tundra) spawning next to each other, it is only usable on `BorderBiomes`.

`BiomeTemperature:0.8`

> Biome temperature from 0.0 to 1.0.

`BiomeWetness:0.4`

> Biome wetness from 0.0 to 1.0.

`ReplaceToBiomeName:`

> ***New in [2.2.2](https://github.com/Wickth/TerrainControl/wiki/Version-history#wiki-tc-2-2-2-dev)*** Replace this biome to specified after the terrain has generated. Warning: this will cause saplings, colors, rainfall and mob spawning to work as in specified biome. For example, if you have set ReplaceToBiomeName to Jungle inside SwamplandBiomeConfig, the swamp biome will have the colors, rainfall and mobs of a jungle.

> This doesn't affect the initial generation. If you set ReplaceToBiomeName to Ice Plains for a Jungle, the Jungle won't be covered with snow initially. However, during storms snow will fall in this biome, so during the first storm, snow will cover this biome.

##<a name="wiki-terrain-generator-variables"></a>Terrain Generator Variables
*[Back to top](#top)*

`BiomeHeight:0.1`

> The height of the biome. 0.0 is half of map height.

![Comparing...](http://i.imgur.com/ffpQY.png)

> -2.0 is currently (last checked in 2.1.8) bugged: only the water and the bedrock generates.

![Biome Height Bug](http://i.imgur.com/dNZuZ.png)

> Here you can see that the desert doesn't generate when it's BiomeHeight is set to -2.

`BiomeVolatility:0.3`

> How hilly the biome is.

`MaxAverageHeight:0.0`

> If this value is greater than 0, then it will affect how much, on average, the terrain will rise before leveling off when it begins to increase in elevation.

> If the value is less than 0, then it will cause the terrain to either increase to a lower height before leveling out or decrease in height if the value is a large enough negative.

`MaxAverageDepth:0.0`

> If this value is greater than 0, then it will affect how much, on average, the terrain (usually at the bottom of the ocean) will fall before leveling off when it begins to decrease in elevation. 

> If the value is less than 0, then it will cause the terrain to either fall to a lesser depth before leveling out or increase in height if the value is a large enough negative.

`Volatility1:0.0`

`Volatility2:0.0`

> Another type of noise. This noise is independent from the place in the biome. That means that even if you set this to someting high (like 1.0), there will still be some flat areas. The larger the values the more chaotic/volatile landscape generation becomes.

> Setting the values to negative will have the opposite effect and make landscape generation calmer/gentler.

`VolatilityWeight1:0.5`

`VolatilityWeight2:0.45`

> Adjusts the weight of the corresponding volatility settings. This allows you to change how prevalent you want either of the volatility settings to be in the terrain.

`DisableBiomeHeight:false`

> Disables all noises except Volatility1 and Volatility2. Disables default block chance from height: normally lower areas are filled with stone and higher areas are air. If you set this to true, you will get a Nether/Skylands-like world (depending on the values used in CustomHeightControl).

`CustomHeightControl:0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0`

> List of custom height factor, 17 double entries, each entire control of about 7 blocks height from down. Positive entry - better chance of spawn blocks, negative - smaller. You can for example make underground caves or floating islands with this.

> Values which affect your configuration can only be found by experimenting. Values may be very high or very low, like ~3000.0 depends from height

> Example:

> CustomHeightControl:0.0,-2500.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0

> Makes empty layer above bedrock layer. Looks like an underground cave.
> You can also create skylands with this if you set first 8 values to something near -2500.0.

`SurfaceBlock:2`

> Surface block id of the biome. Most biomes use grass (id=2) as surface block. See the [Minecraft Wiki](http://www.minecraftwiki.net/wiki/Data_values) for the possible block ids.

`GroundBlock:3`

> Ground block of the biome. Most biomes use dirt (id=3) as ground block.

`UseWorldWaterLevel:true`

> ***New in [2.2.1](https://github.com/Wickth/TerrainControl/wiki/Version-history#wiki-tc-2-2-1-dev)*** Set this to true to use the WaterLevelMax, WaterLevelMin, WaterBlock and IceBlock of this biome (see below). Set this this to false to use the WaterLevelMax, WaterLevelMin, WaterBlock and IceBlock inside the [[WorldConfig]].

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

> Color multiplier for the grass blocks. Note that the initial color (without the multiplier) is dependant on the BiomeTemperature and BiomeWetness values.

`FoliageColor:0xffffff`

> Color multiplier for the leaves and the tall grass. Note that the initial color (without the multiplier) is dependant on the BiomeTemperature and BiomeWetness values.

##<a name="wiki-resources-queue"></a>Resources queue
*[Back to top](#top)*

> This is the default resources queue vof the forest biome. Below each line is explained.

    SmallLake(WATER,4,7,8,120)
    SmallLake(LAVA,2,3,8,120)
    UnderGroundLake(50,60,2,5,0,50)
    Dungeon(8,100,0,128)
    Ore(DIRT,32,20,100,0,128,STONE)
    Ore(GRAVEL,32,10,100,0,128,STONE)
    Ore(CLAY,32,1,100,0,128,STONE)
    Ore(COAL_ORE,16,20,100,0,128,STONE)
    Ore(IRON_ORE,8,20,100,0,64,STONE)
    Ore(GOLD_ORE,8,2,100,0,32,STONE)
    Ore(REDSTONE_ORE,7,8,100,0,16,STONE)
    Ore(DIAMOND_ORE,7,1,100,0,16,STONE)
    Ore(LAPIS_ORE,7,1,100,0,16,STONE)
    UnderWaterOre(SAND,7,4,100,DIRT,GRASS)
    UnderWaterOre(CLAY,4,1,100,DIRT,CLAY)
    CustomObject()
    Tree(10,Forest,20,BigTree,10,Tree,100)
    Plant(RED_ROSE,2,100,0,128,GRASS,DIRT,SOIL)
    Plant(YELLOW_FLOWER,2,100,0,128,GRASS,DIRT,SOIL)
    Grass(LONG_GRASS,1,15,100,GRASS,DIRT)
    Plant(PUMPKIN,1,3,0,128,GRASS)
    Liquid(WATER,20,100,8,128,STONE)
    Liquid(LAVA,10,100,8,128,STONE)

> Here all possible resources are explained.

> Most options share the same arguments. `Block` is the block name or id that should generate. `BlockData` is the block data of that block. For block ids and block data, see [the Minecraft Wiki](http://www.minecraftwiki.net/wiki/Data_values). `Frequency` is how many times Terrain Control tries to place that resource per chunk. `Rarity` is how many change each attempt has. `MinAltitude` and `MaxAltitude` are the minimum and maximum y-coordinate where the resource should generate. `BlockSource` is the block which the resource needs to generate. For example, ores are generated inside stone, and tall gras is generated on top of grass or dirt.

`SmallLake(Block[.BlockData],Frequency,Rarity,MinAltitude,MaxAltitude)`

> Generates a small lake like [this](http://www.minecraftwiki.net/wiki/Generated_Structures#Lakes).

`UnderGroundLake(MinSize,MaxSize,Frequency,Rarity,MinAltitude,MaxAltitude)`

> Generates a small underground lake.

`Dungeon(Frequency,Rarity,MinAltitude,MaxAltitude)`

> Generates a small dungeon with a spawner and some loot.

`Ore(Block[.BlockData],Size,Frequency,Rarity,MinAltitude,MaxAltitude,BlockSource[,BlockSource2,BlockSource3.....])`

> Generates a ore vein. Note: underground dirt and gravel patches are also generated using the ore generator.

`UnderWaterOre(Block,Size,Frequency,Rarity,BlockSource[,BlockSource2,BlockSource3.....])`

> Generates those circles at the bottom of water lakes.

`CustomObject()`

> Calls the BO2 generator.

`Tree(Frequency,TreeType,TreeType_Chance[,Additional_TreeType,Additional_TreeType_Chance.....])`

> Generates a tree. Possible TreeTypes are Tree (the standard Minecraft tree), BigTree, Forest (actually a birch tree), HugeMushroom (not a tree, but also generated using the tree generator), SwampTree, Taiga1, Taiga2, JungleTree (big Jungle tree) and GroundBush (also not a tree, but generated using the tree generator).

> `Tree(10,Forest,20,BigTree,10,Tree,100)` means that Terrain Control tries to generate ten trees in a chunk. It first tries to generate a birch tree with 20% change. If it fails to generate a birch tree it tries to generate a BigTree with 10% change. If that also fails, it tries to generate a normal tree with 100% change.

> Please note that there are never 10 trees in a chunk, simply because there isn't enough space for that.

`Plant(Block[.BlockData],Frequency,Rarity,MinAltitude,MaxAltitude,BlockSource[,BlockSource2,BlockSource3.....])`

> Generates a plant.

`Grass(Block,BlockData,Frequency,Rarity,BlockSource[,BlockSource2,BlockSource3.....])`

> Generates grass.

`Liquid(Block,Frequency,Rarity,MinAltitude,MaxAltitude,BlockSource[,BlockSource2,BlockSource3.....])`

> Generates a liquid block at the side of a wall.

`AboveWaterRes(Block,Frequency,Rarity)`

> Not found in the example above. Generates a block on the water, like the lily pads in the swamp biomes.

`Vines(Frequency,Rarity,MinAltitude,MaxAltitude)`

> Not found in the example above (forests don't have vines!). This generates vines against hills and inside caves. The vines on the trees are generated by the tree itself.

##<a name="wiki-mob-spawning"></a>Mob spawning
*[Back to top](#top)*

> These settings only work for custom biomes. That's why as of [2.2.4](https://github.com/Wickth/TerrainControl/wiki/Version-history#wiki-tc-2-2-4) these settings don't appear for non-custom biomes.

`spawnMonstersAddDefaults:true`

> Set this to true to spawn the normal monsters for this biome and the monsters listed at spawnMonsters.
> Set this to false to spawn only the monsters listed at spawnMonsters.

`spawnMonsters:[]`

`spawnCreaturesAddDefaults:true`

> Set this to true to spawn the normal creatures (pigs, sheeps, cows, etc.) and the creatures listed at spawnCreatures.
> Set this to false to spawn only the creatures listed at spawnCreatures.

`spawnCreatures:[]`

`spawnWaterCreaturesAddDefaults:true`

> Set this to true to spawn the water creatures (just the squid) and the water creatures listed at spawnWaterCreatures.
> Set this to false to spawn only the water creatures listed at spawnWaterCreatures.

`spawnWaterCreatures:[]`