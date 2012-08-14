Looking for guidance on how to achieve a certain look, or hunting for inspiration? Check out these common Terrain Control use cases. Mysource has made some other examples [over here](http://kartwork.de/tutorial/html/world_styles.html).

* [One Giant Biome](#one-giant-biome)
* [Ocean world](#ocean-world)
* [Skylands](#skylands)
* [Diamond-Rich Mountains](#diamond-rich-mountains)

## Shaping Your World

###<a name="wiki-one-giant-biome"></a> One Giant Biome

![Gobicraft](http://i.imgur.com/qSb4y.png)

Want an all-desert world? It's easier than you might think!

The setting to pay attention to here is `NormalBiomes` inside the WorldConfig.ini—simply remove all other biomes from the list and leave only the one you'd like. Depending on the biome you use, you might want to make the world one huge endless continent by setting `LandRarity:100` and get rid of all ice with `IceRarity:1`.

    NormalBiomes:Desert
    LandRarity:100
    IceRarity:1

###<a name="wiki-ocean-world"></a> Ocean world

The easiest way to create an ocean world is by setting both `LandRarity` and `IceRarity` to 1 in the [[WorldConfig.ini|WorldConfig]]. Your world is now one large ocean, there are no continents anymore. You could also set the water level (`WaterLevelMax`) to something higher to get more water. You can also lower the ocean floor by setting `BiomeHeight` in the [[OceanBiomeConfig.ini|BiomeConfigs]] to something lower (but avoid -2.0, because that value is bugged!).

###<a name="wiki-skylands"></a> Skylands

Skylands are created using the CustomHeightControl variable in the [[BiomeConfig files|BiomeConfigs]]. You can find a detailed example [[here|Creating a skyworld]].

## Populating Your World

### <a name="wiki-diamond-rich-mountains"></a> Diamond-Rich Mountains

![A Steve's Best Friend](http://i.imgur.com/Y5Aal.png)

Here, we'll give snowy mountains a relatively higher density of diamond ore. Open the [[Ice MountainsBiomeConfig.ini|BiomeConfigs]] file. We'll adjust a few numbers in the resource queue for this one. Ores are distributed using the `Ore(Block,Size,Frequency,Rarity,MinAltitude,MaxAltitude,BlockSource[,BlockSource...])` directive, where:

* `Block` is the [block ID](http://www.minecraftwiki.net/wiki/Data_values) (or name) to distribute
* `Size` is the average size, in blocks, of each generated ore vein
* `Frequency` is the number of veins to generate per chunk
* `Rarity` is the percentage chance of each vein actually being placed
* `MinAltitude` and `MaxAltitude` are the vertical bounds of the ore distribution
* `BlockSource` is one or more block IDs (or names) which the ore is allowed to replace

Thus, in `Ice MountainsBiomeConfig.ini`, we have:

    Ore(DIAMOND_ORE,11,7,85,0,32,STONE)