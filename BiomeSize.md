The BiomeSize-value found in each BiomeConfig, by default at line 11. Similar to [[LandSize]] it can be set from 0 to [[GenerationDepth]]. It is used to change the size of biomes, but does not work on Ocean and River biomes by default. To change the absolute size of all biomes with one setting, change the GenerationDepth value in your [[WorldConfig]].

BiomeSize does not directly define how big a biome has to be but on which zoom layer it will be generated, for more background information see [Khoorns explanation of the layer system](http://dev.bukkit.org/server-mods/terrain-control/forum/29087-some-explanation/).

Generally, smaller numbers will lead to bigger biomes, but note that sometimes many small biomes (with high [[BiomeRarity]] and high BiomeSize) might cover more ground, because they fit in smaller spots than big biomes do.

