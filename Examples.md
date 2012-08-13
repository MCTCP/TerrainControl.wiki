Looking for guidance on how to achieve a certain look, or hunting for inspiration? Check out these common Terrain Control use cases. Mysource has made some other examples [over here](http://kartwork.de/tutorial/html/world_styles.html).

* [One Giant Biome](#one-giant-biome)
* [Diamond-Rich Mountains](#diamond-rich-mountains)

## Shaping Your World

###<a name="wiki-one-giant-biome"></a> One Giant Biome

![Gobicraft](http://i.imgur.com/qSb4y.png)

Want an all-desert world? It's easier than you might think!

#### WorldConfig.ini

The setting to pay attention to here is `NormalBiomes`—simply remove all other biomes from the list and leave only the one you'd like. Depending on the biome you use, you might want to make the world one huge endless continent by setting `LandRarity:100` and get rid of all ice with `IceRarity:0`.

    NormalBiomes:Desert
    LandRarity:100
    IceRarity:1

## Populating Your World

### <a name="wiki-diamond-rich-mountains"></a> Diamond-Rich Mountains

![A Steve's Best Friend](http://i.imgur.com/Y5Aal.png)

Here, we'll give snowy mountains a relatively higher density of diamond ore.

#### Ice MountainsBiomeConfig.ini

We'll adjust a few numbers in the resource queue for this one. Ores are distributed using the `Ore(Block,Size,Frequency,Rarity,MinAltitude,MaxAltitude,BlockSource[,BlockSource...])` directive, where:

* `Block` is the [block ID](http://www.minecraftwiki.net/wiki/Data_values) (or name) to distribute
* `Size` is the average size, in blocks, of each generated ore vein
* `Frequency` is the number of veins to generate per chunk
* `Rarity` is the percentage chance of each vein actually being placed
* `MinAltitude` and `MaxAltitude` are the vertical bounds of the ore distribution
* `BlockSource` is one or more block IDs (or names) which the ore is allowed to replace

Thus, in `Ice MountainsBiomeConfig.ini`, we have:

    Ore(DIAMOND_ORE,11,7,85,0,32,STONE)