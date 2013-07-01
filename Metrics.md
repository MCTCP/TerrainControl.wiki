As of Terrain Control 2.4.13, the plugin sends some stats to mcstats.org, a service by Hidendra. You can view the stats [here](http://mcstats.org/plugin/TerrainControl) (currently empty, but that will soon change). Terrain Control won't upload your configs, it will only send your `BiomeMode` along with some information of your computer.

The following data will be tracked:

* Number of players/servers using the plugin
* Java version
* Operating system + version
* Authentication mode (online/offline mode)
* MCStats version
* System architecture (32/64 bits)
* Number of system cores
* Game version (1.5.2/1.6.1/etc.)
* Server software (CraftBukkit/Forge/Spigot/etc.)
* Terrain Control version
* Server location (Germany/Russia/Netherlands/United States/etc.)
* Biome mode (Normal/FromImage/etc.)

The metrics are optional, you can switch them off in `plugins/Metrics/config.yml` (Bukkit-based servers) or
`config/PluginMetrics.cfg` (Forge-based servers).