<a name="top"></a>
The placement of a both default and custom biomes on the map is controlled by the upper variables in the [[BiomeConfigs]]-files in your TerrainControl-folder. This article describes in detail how these variables work. All effects of changes of these variables can be seen on the biome map created by the /tc map-command.

### Jump to:

* [BiomeSize](#biome-size)
* [BiomeRarity](#biome-rarity)
* [BiomeColor](#biome-color)
* [BiomeRivers](#biome-rivers)
* [RiverBiome](#riverbiome)
* [IsleInBiome](#isle-in-biome)
* [BiomeIsBorder](#biome-is-border)
* [NotBorderNear](#not-border-near)
* [ReplaceToBiomeName](#replace-to-biome-name)

## <a name="biome-size"></a>BiomeSize
*[Back to top](#top)*

Size of the biome. Similar to LandSize in the [[WorldConfig.ini|WorldConfig]] it can be set from 0 to GenerationDepth. It is used to change the size of biomes, but does not work on Ocean and River biomes by default. To change the absolute size of all biomes with one setting, change the GenerationDepth value in your [[WorldConfig]].

BiomeSize does not directly define how big a biome has to be but on which zoom layer it will be generated, for more background information see [Khoorns explanation of the layer system](http://dev.bukkit.org/server-mods/terrain-control/forum/29087-some-explanation/).

Generally, smaller numbers will lead to bigger biomes, but note that sometimes many small biomes (with high BiomeRarity and high BiomeSize) might cover more ground, because they fit in smaller spots than big biomes do.

## <a name="biome-rarity"></a>BiomeRarity
*[Back to top](#top)*

Probability of the biome. Higher numbers = higher change to spawn that biome. Each biome has a change of *BiomeRarity of that biome*/*Sum of all BiomeRarities of that biome type*.

`IsleBiomes` and `BorderBiomes` are also limited by the settings `IsleInBiome`, `BiomeIsBorder` and `NotBorderNear`.

## <a name="biome-color"></a>BiomeColor
*[Back to top](#top)*

This is the internal (hexadecimal) color for this biome. It doesn't appear anywhere in your world. It is used for two things:

* The color in the map created by `/tc map`.

* If you are generating the biomes by image, this color must **exactly** match this value. Note: most image editors display hexadecimal colors as #****** instead of 0x******.

![The biome colors of the default biomes](http://i.imgur.com/IQhZy.png)

_The BiomeColors of the default biomes_

Download color swatches for PhotoShop of the default biome set: http://www.mediafire.com/?blfo8gwolgbaz6r

## <a name="biome-rivers"></a>BiomeRivers
*[Back to top](#top)*

Set this to false to disable rivers flowing through this biome. *As of [[2.4.5|Version-history#wiki-tc-2-4-5-dev]] this setting has been replaced with* `RiverBiome`.

## <a name="river-biome"></a>RiverBiome
*[Back to top](#top)*

***New in [[2.4.5-dev|Version-history#wiki-tc-2-4-5-dev]]***

Biome used as river in this biome. Leave blank to disable rivers flowing through this biome.

## <a name="isle-in-biome"></a>IsleInBiome
*[Back to top](#top)*

If, and only if, this biome is added as an isle in the WorldConfig.ini, this setting determines in which biome this biome should spawn. If this is left empty, this biome won't spawn.

## <a name="biome-is-border"></a>BiomeIsBorder
*[Back to top](#top)*

If, and only if, this biome is added as a border biome in the WorldConfig.ini, this setting determines next to which biome this biome should spawn. If this is left empty, this biome won't spawn.

## <a name="not-border-near"></a>NotBorderNear
*[Back to top](#top)*

If, and only if, this biome is added as a border biome in the WorldConfig.ini, this setting determines next to which biome this biome should **not** spawn. As an example you can set the Beach Biome's NotBorderNear-value to "Swampland" to prevent beaches to be generated between ocean and swampland.

Please note that this is not a way to avoid two NormalBiomes (such as desert and tundra) spawning next to each other, it is only usable on `BorderBiomes`.

## <a name="replace-to-biome-name"></a>ReplaceToBiomeName
*[Back to top](#top)*

***New in [[2.2.2-dev|Version-history#wiki-tc-2-2-2-dev]]***

Replace this biome to specified after the terrain has generated. Warning: this will cause saplings, colors, rainfall and mob spawning to work as in specified biome. For example, if you have set ReplaceToBiomeName to Jungle inside SwamplandBiomeConfig, the swamp biome will have the colors, rainfall and mobs of a jungle.

This doesn't affect the initial generation. If you set ReplaceToBiomeName to Ice Plains for a Jungle, the Jungle won't be covered with snow initially. However, during storms snow will fall in this biome, so during the first storm, snow will cover this biome.