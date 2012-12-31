***This tutorial is about getting you started with Terrain Control without the User Interface. It is written for both singleplayer and multiplayer. You will directly edit the configuration files. If you would like to use the User Interface, read [[this tutorial|Beginners' tutorial with the UI]].***

Welcome, new user!

After you have succesfully [[installed Terrain Control|Installation instructions]], you can start creating your own worlds. Create a world on creative with TerrainControl as the generator and 12 as the seed. We re using this seed so that your world will be identical to the tutorial world. If you don't need any help creating a Terrain Control world with a specified seed, just skip this list.

* If you are on singleplayer, click Create New World, select Creative as the game mode and fill in a name for your world. Click on More World Options, and fill in 12 as the seed and choose TerrainControl as the world type.  Make sure Allow Cheats is on, you will need it for the `/tp` command.

* If you are on Bukkit and have Multiverse you can use `/mv create world_name NORMAL -s 12 -g TerrainControl` to create the world and `/mv tp world_name` to teleport to it. 

* If you are on Bukkit and have another multiworld-management plugin, look up the documentation of that plugin on how to create a new world. Use 12 as the seed and TerrainControl as the generator name.

* If you are on Bukkit and you don't have a multiworld-management plugin, go to your bukkit.yml file and add the following: (use spaces, not tabs!)

        worlds:
          your_world_name:
            generator: TerrainControl

  Go to the server.properties file and set the level-seed to 12. Delete the whole world folder to get a fresh level.dat with the correct seed.

* If you are on a Forge server, go to the server.properties and set the level-type to TerrainControl and the level-seed to 12. Delete the whole world folder to get a fresh level.dat with the correct generator and seed.

Now log in once on your world to let Terrain Control generate it's configuration files. You will notice that the world looks just like a default Minecraft world: you haven't yet changed the settings! Close down the game/the server again. 

Locate your Terrain Control settings folder. See the [[installation instructions]] to find out how. You should see something like this:

![Two folders, BiomeConfigs and BOBPlugins and the file WorldConfig.ini](http://i.imgur.com/C4rj6.png)

Let's open the [[WorldConfig.ini|WorldConfig]]. Notepad is fine. However, I won't recommend a text editor which supports styles. Also, never edit one of the files while the game is open (for the singleplayer version) or while the server is running (multiplayer version).

All lines starting with a # are comments. They give a brief description of each variable. On the [[WorldConfig]] page on the wiki, you can usually find a more detailed description.

To verify that everything works, we are going to change a variable. `GenerationDepth` is a nice one to change. If you set it to 9, all biomes get halved in size, on both axes. If you set it to 11, all biomes get doubled in size, again on both axes. If you set it to 12 the biomes are as large as in the Large Biomes world type. Let's try that. Change the number to 12 and save the file.

If you would start the game/the server now, you still won't see any changes. You have to explore new areas to see the new terrain, just like any other generator update in Minecraft. Because this is quite annoying, it is a better idea to delete the region folder inside the world folder. This deletes the terrain, but keeps the player positions and the map seed. Never do this while the game/the server is running!

After you have deleted the region folder, it is a good idea to start the game/the server and test your changes. You should now see a world with large biomes.

It's now time to explore the [[BiomeConfigs]] folder. Again, don't forget to close the game/the server. You see a lot of XBiomeConfig.ini files. Some look very obscure (what is SkyBiomeConfig.ini?), others are not a biome at all. (Since when is a beach a biome? Why is a river a biome? Why so many biomes have a Hills equivalent?)

![All BiomeConfigs as of Minecraft 1.3](http://i.imgur.com/985vq.png)

For now you could ignore those strange biomes. Just open up the DesertBiomeConfig.ini. If you scroll down, you will see the `BiomeHeight` and `BiomeVolatility` (just below **Terrain Generator Variables**). Let's add some hills to the desert! Set `BiomeHeight` to 0.5 (makes the terrain higher, but not more hilly) and `BiomeVolatility` to 0.9 (makes the terrain more hilly). Now save the result, delete the region folder, and find a desert biome. If you indeed used the seed 12, you can easily teleport to one using the command `/tp -977 89 57`.

![Hilly desert](http://i.imgur.com/oxBu5.png)

Maybe the stone in the cliff annoys you, wouldn't sandstone look better? Close the game/the server, open the DesertBiomeConfig.ini and set `ReplacedBlocks` (just above the Biome visual settings) to `(1,24)`. This replaces all stone (block id 1) with sandstone (block id 24). Delete the region folder and start the game/the server again.

![Hilly desert without stone](http://i.imgur.com/LLu5o.png)

Now you have seen a tiny bit of the power of Terrain Control. It's time for the next step! Until more tutorials have been written, you can take a look at the other settings in [[WorldConfig]] and the [[BiomeConfigs]]. On the [[home page|Home]] you could also find a lot of external tutorials. The [[examples]] page might also be useful.