The *WorldConfig.ini* is one of the settings file used by the TerrainControl plugin. It controls the overall world generation like the Biome Generator, Terrain Generator and Map Objects amongst others.

## Overview of the WorldConfig.ini
In the following, the settings of the file will each be explained in detail.

### WorldConfig.ini
`ModeTerrain:Normal`

> Possible terrain modes : Normal, OldGenerator, TerrainTest, NotGenerate, Default

> * Normal - use all features
> * OldGenerator - generate land like 1.7.3 generator
> * TerrainTest - generate only terrain without any resources
> * NotGenerate - generate empty chunks
> * Default - use default Notch terrain generator

`ModeBiome:Normal`

> Possible biome modes : Normal, OldGenerator, Default

> * Normal - use all features
> * OldGenerator - generate biome like 1.7.3 generator
> * Default - use default Notch biome generator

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
>   CustomBiomes:TestBiome1, BiomeTest2
> This will add two biomes and generate biome config files

### Terrain Generator

### Map Objects

### BOB Objects Variables

### Cave Variables

### Canyon Variables

### Old Biome Generator Variables