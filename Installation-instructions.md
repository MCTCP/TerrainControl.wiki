##<a name="singleplayer"></a> Singleplayer
Terrain Control only affects worlds created with the world type Terrain Control. If you don't edit the settings found in .minecraft/saves/*your_world_name*/TerrainControl, the world will look like a default Minecraft world. Each time you change the settings, you must delete the .minecraft/saves/*your_world_name*/region folder to generate the world again. Changed settings won't magically affect already generated chunks! Read [[this tutorial|Beginners' tutorial without the UI]] if you need any help creating and customizing your first world.

### 2.2 and newer
First, download and install [Modloader](http://www.minecraftforum.net/topic/75440-risugamis-mods/). Then download the download the zip linked on the homepage. Make sure that the Minecraft version for the download matches your Minecraft version. Put all files inside the zip in you minecraft.jar. Don't forget to delete the META-INF folder!

### 2.1.8 and older (only do this when installing an old version!)
Just download the zip linked on the homepage and put all files inside the zip in your minecraft.jar. Make sure that the Minecraft version of the download matches your Minecraft version. Don't forget to delete the META-INF folder!

##<a name="multiplayer"></a> Multiplayer
Terrain Control requires [Bukkit](http://bukkit.org/). Simply put the jar file in the plugins folder to install, just like every other Bukkit plugin. After you have installed it, you must still activate it for your world. If you don't have a multiworld management plugin like Multiverse, add the following to your bukkit.yml to enable Terrain Control for that world (use spaces, not tabs!):

    worlds:
      your_world_name:
        generator: TerrainControl

If you are using Multiverse, you can create a new Terrain Control world using:

`/mv create your_world_name normal -g TerrainControl`

If you are using another multiworld management plugin, look up the documentation for that plugin. Use TerrainControl (without a space!) as the generator name.

If you don't change the settings, the world will look like a default Minecraft world. Each time you change the settings, you must delete the *your_world_name*/region folder to generate the world again. Changed settings won't magically affect already generated chunks! Read [[this tutorial|Beginners' tutorial without the UI]] if you need any help creating and customizing your first world.