In this tutorial we are going to create our first custom biome. In the previous tutorial we modified the standard desert to be more hilly and to have sandstone instead of stone. We will now create a hilly area with a lot of flowers and some trees.

You can continue working on the world of the [[previous tutorial|Beginners tutorial]]. Alternatively, you can create a new world with the seed `12`. Make sure that the `GenerationDepth` setting (found in the WorldConfig.ini) is set to `12` too. This will make the biomes bigger. If you have done that correctly, the coordinates found in the tutorial will work for you. If not, you will find yourself lost in some other biome and you'll have to search around a lot.

We'll start by adding the custom biome to the biome lists. The first list we are going to modify is the `CustomBiomes` list. Open up the WorldConfig.ini file and search for that setting. Edit the line with `CustomBiomes` to look like this:

`CustomBiomes:Flowerfield:40`

This will make Terrain Control generate and read the config files for the biome called `Flowerfield`. The biome will have the id 40. Biome ids work just like block ids, except that they are separate lists and that 254 is the highest possible biome id. Just like block ids, two biomes may not share the same id.

If you restart the server/game now, you'll see that a new file in the BiomeConfigs directory has popped up: `FlowerfieldBiomeConfig.ini`. However, your world looks still the same. We need to add our biome to one of the biome lists. `NormalBiomes`, found in the WorldConfig.ini, is a good choice, as it lets the biome generate as a normal biome, just like most of Minecraft's biomes. Add your biome to the `NormalBiomes` list:

`NormalBiomes:Desert,Forest,Extreme Hills,Swampland,Plains,Taiga,Jungle,Flowerfield`

Make sure the server is closed/world is unloaded, remove the region folder inside the world folder and start  the server/load the world again. If use the command `/tp -1010 78 -11` to teleport to that location, you can see the custom biome. It doesn't look very nice yet, but hey, we haven't yet changed any settings:

IMAGE

If you aren't using the Terrain Control mod on singleplayer, the colors will look a little bit different.

First of all, we are going to make the biome a lot greener. Open up the `FlowerfieldBiomeConfig.ini`. Scroll down until you see the `Visuals and weather` section. You can change the colors of the biome here. However, if you don't have the Terrain Control client mod, you won't see any effect. If you are going to use the map on singleplayer, this is of course no problem, but if you are going to use the world on a Bukkit server, most of your players will only see the standard Minecraft colors. All colors are hexadecimal. You can Google around a bit to find a color picker. Please note that most color pickers will prefix the color with a `#`, which is common in the webdesign-world. Terrain Control however requires you to use `0x` instead, which is common in the Java-world.

For this tutorial, we aren't going to use the color settings. Terrain Control has a cool option to save the biome with the id of another biome. This will cause the colors, weather and mobs of the biome to look like the other biome. Luckily, the terrain shape and features will still look the same. We are going to use the mushroom isle biome for this, as it has nice green grass (normally you can't see that, as the biome is covered in mycelium, but try placing down a block of grass there and you'll see it). As an added bonus, no hostily mobs will spawn in our flower field, as the mushroom biome has them disabled. Scroll up to find the `ReplaceToBiomeName` setting and set it to `MushroomIsland`.

Make sure the server is closed/world is unloaded, remove the region folder inside the world folder and start  the server/load the world again. If use the command `/tp -1010 78 -11` to teleport to that location, you can now see that the biome is a lot greener:

IMAGE

Now we are going to make the biome a bit more hilly. Open up the `FlowerfieldBiomeConfig.ini` again and set `BiomeVolatility` to `0.5`. If you would take a look now, you'll see that the land drops below sea level now on some places. We don't want this, so to fix this we raise the biome a bit, without making it more hilly. Set `BiomeHeight` to `0.5` to make the biome a bit higher.