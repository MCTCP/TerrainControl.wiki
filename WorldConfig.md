The *WorldConfig.ini* is one of the settings file used by the TerrainControl plugin. It controls the overall world generation.

## Overview of the WorldConfig.ini
On the following page the settings of this file will each be explained in detail. Please note that some of the options are now moved to the settings file of the biome (biomes/ _BiomeName_ BiomeConfig). If you can´t find some of the settings in the WorldConfig.ini, look there.

### WorldConfig.ini
`ModeTerrain:Normal`

> These are different generators that can be used to generate your terrain.

> * Normal - This mode uses all the futures of the terrain generator, like the one in vanilla Minecraft.
> * OldGenerator - This generator will generate the terrain in the way the Minecraft 1.7.3 terrain generator created it.
> * TerrainTest - This generator creates terrain normally but no resources.
> * NotGenerate - This setting will create empty chunks of terrain.
> * Default - This generator creates default Notch terrain. ***Needs further elaboration! Does this mean that the mod's settings are ignored?***

`ModeBiome:Normal`

> Here you can define how Biomes are to be generated. The following settings are available:

> * Normal - Uses all TerrainControl features.
> * OldGenerator - Generates Biomes like in Minecraft 1.7.3 .
> * Default - Means the default Biome generator of vanilla Minecraft will be used. ***Is this correct?***

### Biome Generator
`GenerationDepth:10`

> Main value for generation. Bigger value increase zoom. All sizes must be smaller than this.

> So if you want big biome object you must set size of object near 0 

> If you want small object you must set size of object near GenerationDepth

> Also small values (about 1-2) and big values (about 20) may affect generator performance

`LandRarity:97`

> Land rarity from 100 to 1. If you set this to something smaller than 90 and LandSize to something near 0 beware the big oceans...

`LandSize:0`

> Land size from 0 to GenerationDepth. Making LandSize larger will make the size of the land smaller.

`LandFuzzy:6`

> Make land more fuzzy and make lakes. Must be from 0 to GenerationDepth - LandSize

`IceRarity:90`

> Ice areas rarity from 100 to 1. If you set this to someting smaller than 90 and IceSize to something near 0 beware an snow/ice world...

`IceSize:3`

> Ice area size from 0 to GenerationDepth. Making IceSize larger will make the size of the areas where the IceBiomes spawn smaller. 

`FrozenRivers:true`

> Make the rivers flowing trough an IceBiome frozen. By default, Taiga is a normal biome (not an IceBiome!), so rivers flowing trough taigas are not frozen, even if you set this to true.

`FrozenOcean:true`

> Make the oceans near an IceBiome frozen. By default, Taiga is a normal biome (not an IceBiome!), so oceans near taigas are not frozen, even if you set this to true.

`RiverRarity:4`

> River rarity. Must be from 0 to GenerationDepth.

`RiverSize:0`

> River size from 0 to GenerationDepth - RiverRarity

`RiversEnabled:true`

`NormalBiomes:Desert,Forest,Extreme Hills,Swampland,Plains,Taiga,Jungle`

> Biomes which used in normal biome algorithm. Biome name is case sensitive.

`IceBiomes:Ice Plains,Ice Mountains`

> Biomes which used in ice biome algorithm. Biome name is case sensitive.

`IsleBiomes:MushroomIsland,TaigaHills,JungleHills,ForestHills`

> Biomes which used as isles. Biome name is case sensitive. Inside the biome config of the biome you can decide in which biome this isle should spawn. Please note that the Hills-biomes are actually 'islands' inside a biome. Jeb_ has done this in 1.1 to make the terrain generator more interesting: players were complaining that the biomes were too flat.

`BorderBiomes:MushroomIslandShore,Beach,ExtremeHillsEdge`

> Biomes that are used as borders. Biome name is case sensitive. In the biome config of the biome you can specify next to which biome this border should spawn. You can also set there next to which biome this border should **not** spawn.

`CustomBiomes:`

> List of **all** custom biomes. This will make Terrain Control generate/use the BiomeConfig file for the biomes here. Biomes listed here must now be listed in NormalBiomes, IceBiomes, IsleBiomes or BorderBiomes to let them generate.

> Example: 

> CustomBiomes:TestBiome1, TestBiome2

> This will add two biomes and generate biome config files. You can now add TestBiome1 and TestBiome2 to one of the biome lists to let them actually spawn.

### Terrain Generator

`WaterLevel:64`

> Set water level. Every empty block under this level will be flooded with the WaterBlock (see below).

`WaterBlock:9`

> Block id used as water in WaterLevel. 9 is water, 11 is lava. Other block ids can be found [on the Minecraft Wiki](http://www.minecraftwiki.net/wiki/Data_values).

`IceBlock:79`

> Block id used as ice. See [the Minecraft Wiki](http://www.minecraftwiki.net/wiki/Data_values) for other possible values.

`MaxAverageHeight:0.0`

> If this value is greater than 0, then it will affect how much, on average, the terrain will rise before leveling off when it begins to increase in elevation.

> If the value is less than 0, then it will cause the terrain to either increase to a lower height before leveling out or decrease in height if the value is a large enough negative.

`MaxAverageDepth:0.0`

> If this value is greater than 0, then it will affect how much, on average, the terrain (usually at the ottom of the ocean) will fall before leveling off when it begins to decrease in elevation. 

> If the value is less than 0, then it will cause the terrain to either fall to a lesser depth before leveling out or increase in height if the value is a large enough negative.

`FractureHorizontal:0.0`

> Can increase (values greater than 0) or decrease (values less than 0) how much the landscape is fractured horizontally.

`FractureVertical:0.0`

> Can increase (values greater than 0) or decrease (values less than 0) how much the landscape is fractured vertically.

> Positive values will lead to large cliffs/overhangs, floating islands, and/or a cavern world depending on other settings.

`Volatility1:0.0`

`Volatility2:0.0`

> Another type of noise. This noise is independent from biomes. The larger the values the more chaotic/volatile landscape generation becomes.

> Setting the values to negative will have the opposite effect and make landscape generation calmer/gentler.

`VolatilityWeight1:0.5`

`VolatilityWeight2:0.45`

> Adjusts the weight of the corresponding volatility settings. This allows you to change how prevalent you want either of the volatility settings to be in the terrain.

`DisableBiomeHeight:false`

> Disables all noises except Volatility1 and Volatility2. Disables default block chance from height: normally lower areas are filled with stone and higher areas are air. If you set this to true, you will get a Nether-like world.

`CustomHeightControl:0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0`

> List of custom height factor, 17 double entries, each entire control of about 7 blocks height from down. Positive entry - better chance of spawn blocks, negative - smaller. You can for example make underground caves or floating islands with this.

> Values which affect your configuration can only be found by experimenting. Values may be very high or very low, like ~3000.0 depends from height

> Example:

> CustomHeightControl:0.0,-2500.0,0.0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0

> Make empty layer above bedrock layer. Looks like some underground cave.

`RemoveSurfaceStone:false`

> Attempts to replace all surface stone with biome surface block

`DisableBedrock:false`

> Disable bottom of map bedrock generation

`CeilingBedrock:false`

> Enable ceiling of map bedrock generation

`FlatBedrock:false`

> Make bottom layer of bedrock flat

`BedrockobBlock:7`

> BlockId used as bedrock. See [the Minecraft Wiki](http://www.minecraftwiki.net/wiki/Data_values) for possible values.

### Map Objects
`StrongholdsEnabled:true`

`VillagesEnabled:true`

`MineshaftsEnabled:true`

### BOB Objects Variables
`CustomObjects:true`

> Enable/disable custom objects

`objectSpawnRatio:2`

> Number of attempts for place rep chunk

`DenyObjectsUnderFill:false`

> Deny custom objects underFill even it enabled in objects 

`CustomTreeMinTime:60`

`CustomTreeMaxTime:600`

> Minimum and maximum time in seconds for growing custom tree from sapling./

### Cave Variables
`caveRarity:7`

`caveFrequency:40`

`caveMinAltitude:8`

`caveMaxAltitude:128`

`individualCaveRarity:25`

`caveSystemFrequency:1`

`caveSystemPocketChance:0`

`caveSystemPocketMinSize:0`

`caveSystemPocketMaxSize:4`

`evenCaveDistribution:false`

### Canyon Variables
`canyonRarity:2`

`canyonMinAltitude:20`

`canyonMaxAltitude:68`

`canyonMinLength:84`

`canyonMaxLength:112`

`canyonDepth:3.0`

### Old Biome Generator Variables

`oldBiomeSize:1.5`

`minMoisture:0.0`

`maxMoisture:1.0`

`minTemperature:0.0`

`maxTemperature:1.0`

> This generator works only with old terrain generator!