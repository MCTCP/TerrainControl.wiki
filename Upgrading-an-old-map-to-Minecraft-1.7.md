Terrain Control always tried to make sure old configs still produce similar terrain on modern versions of Terrain Control. Trees would generate on a different spot, but there wouldn't be an ugly border between old and new terrain.

For Minecraft 1.7 we have tried to do the same, and we've been quite successful: terrain shape and biome layout are still the same. However, you'll most likely need to do a few changes to your world. Before you upgrade to Minecraft 1.7, please do the following steps.

It goes without saying, but make a backup of your whole server: world, plugins, configs, everything that you don't want to lose. If anything goes wrong, you'll be very happy that you made a backup.

## CustomBiomes
Mojang has doubled the amount of vanilla biomes, so if you're using custom biomes, most likely at least some of them will need a new id. If you used `ReplaceToBiomeName` in the custom biome, just change the id: the biome id of the custom biome hasn't been saved to the map files. If you didn't use `ReplaceToBiomeName`, you'll need to change the id of the map files too. There are two tools for this:

* [BiomeEdit](http://www.minecraftforum.net/topic/1072652-biomeedit/) - advanced mass-processing program
* [ClimateChanger](https://github.com/rutgerkok/ClimateChanger#climatechanger) - change one id into another

ClimateChanger is probably the easiest to use.

If you're not generating the whole world from a biome map image, it's extremely important that you keep the order of the ids the same: if you previously used `CustomBiomes:MyBiome:30,MyOtherBiome:32` make sure that `MyOtherBiome` still has a higher id than `MyBiome`.

## Taiga
The old taiga biome no longer has snow, except on some mountain peaks. Set the `ReplaceToBiomeName` setting of both `Taiga` and `TaigaHills` to `Cold Taiga` if you still want snow for newly generated taigas. To fix all existing taiga biomes in your world, use one of the biome id replacement tools mentioned above to change all occurences of the ids 5 (Taiga) and 19 (TaigaHills) to 30 (Cold Taiga).

## BiomeTemperature
*Note: no snow currently generates at the top of the mountains (missing feature in Terrain Control) but Minecraft will automatically correct this when snow falls during storms. You can force a storm using the command /toggledownfall.*

Have a biome with a low temperature like 0.2? Previuusly, that was still high enough to prevent snow. However, in Minecraft 1.7 the biome will now have snow on the top. The height at which it starts snowing is calculated like this:

`snowHeight = 600 * biomeTemperature - 30`

Or, if you want to know what biome temperature you need for a given snow height:

`biomeTemperature = snowHeight/600 + 0.05`

So if you don't want snow at all you'll need to increase the biome temperature. 0.48 is enough to prevent all snow, even if a player builds to y = 255.