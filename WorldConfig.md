<a name="wiki-top"></a>The *WorldConfig.ini* is the main settings file used by the TerrainControl plugin. It controls most of the biome placement, cave and canyon distribution, structure spawning and some other settings. Settings that are biome specific can be found in the [[BiomeConfigs]]. On the following page the settings of this file will each be explained in detail.

##Jump to

* [Configuration settings](#configuration-settings)
* [Generator modes](#generator-modes)
* [Biome generator variables](#biome-generator-variables)
* [Biome image generator variables](#biome-image-generator-variables)
* [Terrain generator variables](#terrain-generator-variables)
* [Map objects](#map-objects)
* [World visual settings](#world-visual-settings)
* [BO2 objects variables](#bo2-objects-variables)
* [Cave variables](#cave-variables)
* [Canyon variables](#canyon-variables)
* [Old biome generator variables](#old-biome-generator-variables)

##<a name="configuration-settings"></a>Configuation settings
*[Back to top](#top)*

`SettingsMode:WriteAll`

> Normally, each time Terrain Control reads the config files, it also writes to them. With this setting you can change how Terrain Control writes to the config files. Possible modes:

> * WriteAll - Autoupdate settings from old versions, order them, add comments, reset invalid settings and remove custom comments.
> * WriteWithoutComments - Same as WriteAll, but removes all comments, both the ones of Terrain Control and your own.
> * WriteDisable - Don't write to the comment files. Errors are not corrected, old settings are read, but they are also not corrected. Custom comments won't be removed with this mode.

##<a name="generator-modes"></a>Generator modes
*[Back to top](#top)*

`TerrainMode:Normal`

> These are different generators that can be used to generate your terrain.

> * Normal - This mode uses all the features of the terrain generator. Biomes still look like the ones in vanilla Minecraft.
> * OldGenerator - This generator will generate the terrain in the way the Minecraft Beta 1.7.3 terrain generator created it.
> * TerrainTest - This generator creates terrain normally but adds no resources. Is faster than Normal.
> * NotGenerate - This setting will create empty chunks of terrain.
> * Default - This generator creates default terrain. Except the biomes, all the mod settings are ignored.

`BiomeMode:Normal`

> Here you can define how Biomes are to be generated. The following settings are available:

> * Normal - Uses all features of Terrain Control. Even with the default settings your biomes will be placed diffently than vanilla Minecraft.
> * FromImage - Reads the biomes from an image file. See 'Biome Image Generator Variables' below for more information.
> * OldGenerator - Generates biomes like in Minecraft Beta 1.7.3.
> * Default - Means the default biome generator of vanilla Minecraft will be used.

##<a name="biome-generator-variables"></a>Biome Generator Variables
*[Back to top](#top)*

> The values in this section only work when `ModeBiome` is set to Normal or `ModeBiome` is FromImage and `ImageMode` is ContinueNormal

`GenerationDepth:10`

> Main value for generation. Bigger values 'zoom in', so that the biomes get larger: 

> ![Comparing...](http://i.imgur.com/nygAb.png)

> All sizes (`*Size`) must be smaller than this.

> So if you want big objects (biomes/rivers/etc.) you must set size of that objects near 0.

> If you want small objects you must set size of the objects near `GenerationDepth`.

> Also small values (about 1-2) and big values (about 20) may affect generator performance.

> A tutorial (by thedeadlytao) about `GenerationDepth`, `LandSize` and `LandRarity` can be found [here](http://dev.bukkit.org/server-mods/terrain-control/forum/35885-generation-depth-and-land-size-rarity-explained/).

`BiomeRarityScale:100`

> Max biome rarity from 1 to infinity. By default this is 100, but you can raise it for fine-grained control, or to create biomes with a chance of occurring smaller than 1/100.

`LandRarity:97`

> Land rarity from 100 to 1. Higher numbers give more land. Values are quite sensitive, look at the image. Set it to 100 to completely disable oceans.

> ![Comparing...](http://i.imgur.com/iFWCE.png)

> As you can see the oceans are completely gone with `LandRarity:100`.

`LandSize:0`

> Land size from 0 to `GenerationDepth`. Making `LandSize` larger will make the size of the land smaller.

`LandFuzzy:6`

> Generates more lakes (=small ocean biomes) at the edge of the continent. As a side effect, the continent will also get a bit larger. Must be from 0 to `GenerationDepth` - `LandSize`. Map of the edge of a continent:

> ![Comparing...](http://i.imgur.com/lQXiJ.png)

`IceRarity:90`

> Ice areas rarity from 100 to 1. This setting controls the rarity of the `IceBiomes`. It doesn't control the `NormalBiomes` that have a low temperature, like Taiga in the default settings. Comparing `IceRarity:90` with `IceRarity:97` gives this result:

> ![Comparing...](http://i.imgur.com/5CFVQ.png)

`IceSize:3`

> Ice area size from 0 to `GenerationDepth`. Making `IceSize` smaller will make the size of the areas where the `IceBiomes` spawn larger, but rarer (it generates them on another zoom level). It doesn't control the `NormalBiomes` that have a low temperature, like Taiga in the default settings. Comparing `IceSize:3` with `IceSize:1` gives this result:

> ![Comparing...](http://i.imgur.com/I5Dbm.png)

`FrozenRivers:true`

> Make the rivers flowing trough an `IceBiome` frozen. By default, Taiga is added as a `NormalBiome` (not an `IceBiome`!), so rivers flowing trough taigas are not frozen, even if you set this to true.

> *As of [[2.4.5-dev|Version history#wiki-tc-2-4-5-dev]] this setting has been removed.* For each biome, you can now use `RiverBiome` to set the biome used as river.

`FrozenOcean:true`

> Make the oceans near an `IceBiome` frozen. By default, Taiga is added as a `NormalBiome` (not an `IceBiome`!), so oceans near taigas are not frozen, even if you set this to true.

`RiverRarity:4`

> River rarity. Must be from 0 to `GenerationDepth`.

`RiverSize:0`

> River size from 0 to `GenerationDepth` - `RiverRarity`. Making this larger will make the rivers larger, without affecting how much rivers will spawn.

> ![Comparing...](http://i.imgur.com/z5x4F.png)

`RiversEnabled:true`

> Enable or disable rivers. If you just want rivers in some biomes, set this to true and disable the rivers in the [[BiomeConfigs]] instead.

`NormalBiomes:Desert,Forest,Extreme Hills,Swampland,Plains,Taiga,Jungle`

> The biomes used in the normal biome algorithm. Biome name is case sensitive and whitespace sensitive. Don't type a space after the comma.

`IceBiomes:Ice Plains`

> The biomes used in the ice biome algorithm. The name is a little misleading: adding biomes to this section won't make them frozen, the `BiomeTemperature` settings in the [[BiomeConfigs]] can do that instead. Biome name is case sensitive.

`IsleBiomes:MushroomIsland,Ice Mountains,DesertHills,ForestHills,TaigaHills,River,JungleHills`

> Biomes which used as isles. Biome name is case sensitive. Inside the biome config of the biome you can decide in which biome this isle should spawn. Please note that the Hills-biomes are actually 'islands' inside a biome. [Jeb_](/jebox) has done this in Minecraft 1.1 to make the terrain generator more interesting: players were complaining that the biomes were too flat.

`BorderBiomes:MushroomIslandShore,Beach,Extreme Hills Edge`

> Biomes that are used as borders. Biome name is case sensitive. In the biome config of the biome you can specify next to which biome this border should spawn. You can also set there next to which biome this border should **not** spawn.

`CustomBiomes:`

> List of **all** custom biomes. This will make Terrain Control generate/use the BiomeConfig file for the biomes here. Biomes listed here must now be listed in `NormalBiomes`, `IceBiomes`, `IsleBiomes` or `BorderBiomes` to let them generate.

> Example: 

> `CustomBiomes:TestBiome1:80,TestBiome2:81`

> This will add two biomes and generate biome config files. TestBiome1 will be saved with biome id 80, TestBiome2 with biome id 81. You can now add TestBiome1 and TestBiome2 to one of the biome lists (`NormalBiomes`, `IsleBiomes`, etc.) to let them actually spawn.

##<a name="biome-image-generator-variables"></a>Biome Image Generator Variables
*[Back to top](#top)*

> The values in this section only work when `BiomeMode` is set to FromImage.

`ImageMode:Repeat`

> What to do when terrain is generated outside the boundaries of the image: `Repeat`, `ContinueNormal`, `FillEmpty`

>  `Repeat` - repeat the image.

>  `ContinueNormal` - continue normal generation.

>  `FillEmpty` - fill it with one biome.

`ImageFile:map.png`

> PNG file to read the biomes from. Place it next to this file.

`ImageFillBiome:Ocean`

> When using the `FillEmpty` mode this biome will be used when generating outside the image.

`ImageXOffset:0`

`ImageZOffset:0`

> Translates the map origin. For some reason, this number needs to be multiplied with -1 when using `FillEmpty`.

##<a name="terrain-generator-variables"></a>Terrain Generator Variables
*[Back to top](#top)*

`WorldHeightBits:7`

> The height of the world. `WorldHeightBits:7` = 2^7 blocks high = 128 blocks high. `WorldHeightBits:8` = 2^8 blocks high = 256 blocks high. 

`WaterLevelMax:64`

`WaterLevelMin:0`

> Select water level. Every empty block between this levels will be flooded with the `WaterBlock` (see below). Caves are exempt.

> In the [[biome configs|BiomeConfigs]] you can override all water values using `UseWorldWaterLevel:false` in there.

`WaterBlock:9`

> Block id used as water in `WaterLevel`. 9 is water, 11 is lava. Other block ids can be found [on the Minecraft Wiki](http://www.minecraftwiki.net/wiki/Data_values).

`IceBlock:79`

> Block id used as ice. See [the Minecraft Wiki](http://www.minecraftwiki.net/wiki/Data_values) for other possible values.

`FractureHorizontal:0.0`

> Can increase (values greater than 0) or decrease (values less than 0) how much the landscape is fractured horizontally.

`FractureVertical:0.0`

> Can increase (values greater than 0) or decrease (values less than 0) how much the landscape is fractured vertically.

> Positive values will lead to large cliffs/overhangs, floating islands, and/or a cavern world depending on other settings.

> A comparisation of different FractureHorizontal and FractureVertical values:

> ![Comparing](http://i.imgur.com/2pd8k.jpg)

`RemoveSurfaceStone:false`

> Set this to true to place the biome surface block on top of all exposed stone:

> ![Comparing](http://i.imgur.com/OEjLh.png)

`DisableBedrock:false`

> Disable bottom of map bedrock generation.

`CeilingBedrock:false`

> Enable ceiling of map bedrock generation.

`FlatBedrock:false`

> Make bottom layer of bedrock flat.

`BedrockobBlock:7`

> Block id used as bedrock. See [the Minecraft Wiki](http://www.minecraftwiki.net/wiki/Data_values) for possible values.

##<a name="map-objects"></a>Map Objects
*[Back to top](#top)*

### Stable builds
> Generate-structures in the server.properties file is ignored by Terrain Control. Use these settings instead.

`StrongholdsEnabled:true`

`VillagesEnabled:true`

`MineshaftsEnabled:true`

`PyramidsEnabled:true`

`NetherFortressEnabled:false`

> Can generate even in the overworld if you set this to true.

### Dev builds
> As of [[2.4.4-dev|Version history#wiki-tc-2-4-4-dev]], a lot of settings have been added.

`StongholdsEnabled:true`

> Whether the strongholds are enabled.

`StrongholdCount:3`

> The number of stronholds in the world.

`StrongholdDistance:32.0`

`StrongholdSpread:3`

`VillagesEnabled:true`

> Whether the villages are enabled for the world.

`VillageSize:0`

> The size of the village. Larger is bigger. Normal worlds have 0 as default, superflat worlds 1.

`VillageDistance:32`

> The minimum distance between the village centers in chunks. Minimum value is 9.

`RareBuildingsEnabled:true`

> Whether the rare buildings are enabled. Rare buildings are either desert pyramids, jungle temples or swamp huts.

`MinimumDistanceBetweenRareBuildings:`

> The minimum distance between rare buildings in chunks.

`MaximumDistanceBetweenRareBuildings:`

> The maximum distance between rare buildings in chunks.

`MineshaftsEnabled:true`

> Whether the underground abandoned mineshafts are enabled.


`NetherFortressesEnabled:false`

> Whether the Nether fortresses are enabled. Can spawn even in the overworld if this is set to true.

##<a name="world-visual-settings"></a>World visual settings
*[Back to top](#top)*

> Warning: values in this section will work only for clients with singleplayer version of TerrainControl

> You can change the sky, grass and foliage colors inside the [[biome configs|BiomeConfigs#wiki-biome-visual-settings]].

`WorldFog:0xc0d8ff`

> World fog color

`WorldNightFog:0x0b0d17`

> World night fog color

##<a name="bo2-objects-variables"></a>BO2 Objects Variables
*[Back to top](#top)*

`objectSpawnRatio:2`

> Number of attempts for place rep chunk

##<a name="cave-variables"></a>Cave Variables
*[Back to top](#top)*

> This information has been copied from Bucyruss' [[BiomeTerrainMod|Version history#wiki-btm]].

`caveRarity:7`

> This controls the odds that a given chunk will host a single cave and/or the start of a cave system.

`caveFrequency:40`

> The number of times the cave generation algorithm will attempt to create single caves and cave systems in the given chunk. This value is larger because the likelihood for the cave generation algorithm to bailout is fairly high and it is used in a randomizer that trends towards lower random numbers. With an input of 40 (default) the randomizer will result in an average random result of 5 to 6. This can be turned off by setting the "even cave distribution" setting (below) to true.

`caveMinAltitude:8`

`caveMaxAltitude:128`

> Sets the minimum and maximum altitudes at which caves will be generated. These values are used in a randomizer that trends towards lower numbers so that caves become more frequent the closer you get to the bottom of the map. Setting even cave distribution (above) to true will turn off this randomizer and use a flat random number generator that will create an even density of caves at all altitudes.

`individualCaveRarity:25`

> The odds that the cave generation algorithm will generate a single cavern without an accompanying cave system. Note that whenever the algorithm generates an individual cave it will also attempt to generate a pocket of cave systems in the vicinity (no guarantee of connection or that the cave system will actually be created).

`caveSystemFrequency:1`

> The number of times the algorithm will attempt to start a cave system in a given chunk per cycle of the cave generation algorithm (see cave frequency setting above). Note that setting this value too high with an accompanying high cave frequency value can cause extremely long world generation time.

`caveSystemPocketChance:0`

> This can be set to create an additional chance that a cave system pocket (a higher than normal density of cave systems) being started in a given chunk. Normally, a cave pocket will only be attempted if an individual cave is generated, but this will allow more cave pockets to be generated in addition to the individual cave trigger.

`caveSystemPocketMinSize:0`

`caveSystemPocketMaxSize:4`

> The minimum and maximum size that a cave system pocket can be. This modifies/overrides the cave system frequency setting (above) when triggered.

`evenCaveDistribution:false`

> Setting this to true will turn off the randomizer for cave frequency (above). Do note that if you turn this on you will probably want to adjust the cave frequency down to avoid long load times at world creation.

##<a name="canyon-variables"></a>Canyon Variables
*[Back to top](#top)*

> Use this variables to control the spawning of the canyons/ravines.

`canyonRarity:2`

`canyonMinAltitude:20`

`canyonMaxAltitude:68`

`canyonMinLength:84`

`canyonMaxLength:112`

`canyonDepth:3.0`

##<a name="old-biome-generator-variables"></a>Old Biome Generator Variables
*[Back to top](#top)*

> These settings only work when `ModeBiome` is set to OldGenerator.

`oldBiomeSize:1.5`

`minMoisture:0.0`

`maxMoisture:1.0`

`minTemperature:0.0`

`maxTemperature:1.0`