***Under construction.***

<!--
*This article is about getting you started with Terrain Control without the GUI. If you would like to use the GUI, also read [[this tutorial|Terrain Control User Interface]].*

Welcome, new user!

After you have succesfully [[installed Terrain Control|Installation instructions]], you can start creating your own worlds. First of all, we are going to locate the Terrain Control settings folder. For singleplayer you could find the settings in %appdata%/.minecraft/saves/your_world_name/TerrainControl. For multiplayer you could find the settings in your_server_folder/plugins/TerrainControl/worlds/your_world_name/. You should see something like this:

![Two folders, BiomeConfigs and BOBPlugins and the file WorldConfig.ini](http://i.imgur.com/C4rj6.png)

Let's open the [[WorldConfig.ini|WorldConfig]]. Notepad is fine. However, I won't recommend a text editor which supports styles. Also, never edit one of the files while the game is open (for the singleplayer version) or while the server is running (multiplayer version).

All lines starting with a # are comments. They give a brief description of each variable. On the [[WorldConfig]] page on the wiki, you can usually find a more detailed description.

To verify that everything works, we are going to change a variable. GenerationDepth is a nice one to change. If you set it to 9, all biomes get halved in size, on both axes. If you set it to 11, all biomes get doubled  in size, again on both axes. If you set it to 12 the biomes are as large as in the Large Biomes world type. Let's try that. Change the number to 12 and save the file.

If you would start the game/server, you won't see any changes. You have to explore new areas to see the new terrain, just like any other generator update in Minecraft. Because this is quite annoying, it is a better idea to delete the region folder. This deletes the terrain, but keeps the player positions. Don't do this while Minecraft is running!

![Typical single player save folder](http://i.imgur.com/FRx0F.png)

After you have deleted the region folder, it is a good idea to start Minecraft and test your changes. You should now see world with large biomes.

It's now time to explore the BiomeConfigs folder. You see a lot of XBiomeConfig.ini files. Some look very obscure (what is SkyBiomeConfig.ini?), others are not a biome at all. Since when is a beach a biome? Why is a river a biome? Why so many biomes have a Hills equivalent? For now you could ignore them. Just ...

To be continued -->
