*Note: there aren't any dev builds yet for 1.7. This page is based on what will most likely happen, but no promises that the current version of this guide will still be accurate when a dev build for 1.7 is out.*

Terrain Control used to try to make old configs still produce similar terrain on modern Terrain Control versions. Trees would generate on a different spot, but there wouldn't be an ugly border between old and new terrain.

For Minecraft 1.7 we have tried to do the same. However, you'll most likely need to do a few changes to your world. Before you upgrade to Minecraft 1.7, please execute the following steps.

It goes without saying, but make a backup of your whole server: world, plugins, configs, everything that you don't want to lose.

## CustomBiomes
Mojang has doubled the amount of vanilla biomes, so if you're using custom biomes, at most likely some of them will need a new id. If you used `ReplaceToBiomeName` in the custom biome, just change the id: the biome id of the custom biome hasn't been saved to the map files. If you did, you'll need to change the id of the map files too. There are a few tools for this:

* TODO search for tools

If you're not generating the whole world from a biome map image, it's extremely important that you keep the order of the ids the same: if you previously used `CustomBiomes:MyBiome:30,MyOtherBiome:32` make sure that `MyOtherBiome` still has a higher id than `MyBiome`.

## Taiga
The old taiga biome no longer has snow, except on the peaks. Set the `ReplaceToBiomeName` setting of both `Taiga` and `TaigaHills` to `Cold Taiga`. Also use one of the biome id replacement tools mentioned above to change all occurences of the ids 5 (Taiga) and 19 (TaigaHills) in your world files to 30 (Cold Taiga).

## BiomeTemperature
TODO write about snow on mountain peaks and how to prevent it
