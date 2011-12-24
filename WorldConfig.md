The *WorldConfig.ini* is one of the settings file used by the TerrainControl plugin. It controls the overall world generation like the Biome Generator, Terrain Generator and Map Objects amongst others.

## Overview of the WorldConfig.ini
In the following, the settings of the file will each be explained in detail.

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

> Land rarity from 100 to 1. If you set smaller than 90 and LandSize near 0 beware Big oceans.

`LandSize:0`

> Land size from 0 to GenerationDepth.

`LandFuzzy:6`

> Make land more fuzzy and make lakes. Must be from 0 to GenerationDepth - LandSize

`IceRarity:90`

> Ice areas rarity from 100 to 1. If you set smaller than 90 and IceSize near 0 beware ice world

`IceSize:3`

> Ice area size from 0 to GenerationDepth.

`FrozenRivers:true`

`FrozenOcean:true`

`RiverRarity:4`

> River rarity.Must be from 0 to GenerationDepth.

`RiverSize:0`

> River size from 0 to GenerationDepth - RiverRarity

`RiversEnabled:true`

`NormalBiomes:Desert,Forest,Extreme Hills,Swampland,Plains,Taiga`

> Biomes which used in normal biome algorithm. Biome name is case sensitive.

`IceBiomes:Ice Plains,Ice Mountains`

> Biomes which used in ice biome algorithm. Biome name is case sensitive.

`IsleBiomes:MushroomIsland`

> Biomes which used as isles. You must set IsleInBiome in biome config for each biome here. Biome name is case sensitive.

`BorderBiomes:MushroomIslandShore`

> Biomes which used as borders. You must set BiomeIsBorder in biome config for each biome here. Biome name is case sensitive.

`CustomBiomes:`

> List of ALL custom biomes.

> Example: 

> CustomBiomes:TestBiome1, BiomeTest2

> This will add two biomes and generate biome config files

### Terrain Generator

`WaterLevel:64`

> Set water level. Every empty block under this level will be fill water or another block from WaterBlock

`WaterBlock:9`

> BlockId used as water in WaterLevel

`IceBlock:79`

> BlockId used as ice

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

> Adjust the weight of the corresponding volatility settings. This allows you to change how prevalent you want either of the volatility settings to be in the terrain.

`DisableBiomeHeight:false`

> Disable all noises except Volatility1 and Volatility2. Also disable default block chance from height.

`CustomHeightControl:0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0`

> List of custom height factor, 17 double entries, each entire control of about 7 blocks height from down. Positive entry - better chance of spawn blocks, negative - smaller

> Values which affect your configuration may be found only experimental. That may be very big, like ~3000.0 depends from height

> Example:

> CustomHeightControl:0.0,-2500.0,0.0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0

> Make empty layer above bedrock layer. 

`RemoveSurfaceStone:false`

> Attempts to replace all surface stone with biome surface block

`DisableBedrock:false`

> Disable bottom of map bedrock generation

`CeilingBedrock:false`

> Enable ceiling of map bedrock generation

`FlatBedrock:false`

> Make bottom layer of bedrock flat

`BedrockobBlock:7`

> BlockId used as bedrock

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