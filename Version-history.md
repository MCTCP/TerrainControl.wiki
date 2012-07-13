From new to old:

# Terrain Control age (by Khoorn)

##2.1.8

* Added new biome generation mode. Now you can generate biomes from png image map.
* Fix NPE custom ores.
* Updated SSP version to 1.2.5.

##2.1.7

* Fix ModeTerrain OldGenerator
* Fix NPE with wrong commands.

##2.1.6

* Added option for control mob spawn per biome
* Added biome id option for custom biomes.Now you may choose what id to use
* Added new command replace - replace biome ids in existed chunks. Use with caution!! Before use save world and turn off autosaving ( /save-off ). After use - restart server.
* Fix canyons.
* Fix bo2 not spawn in 128 height.
* Small help improvement.

##2.1.5

* Update max biomes to 256
* Fix ModeBiome Default.

##2.1.4
* Updated for 1.2.3 minecraft. ( thanks massivecraft.com ! )
* Added permissions support for commands. ( thanks massivecraft.com ! )
* Added new options WorldHeightBit
* Fix biome height value smaller than -2
* Allow replace one blocks for different depending on height
* Move many terrain setting from world config to biome configs. Old setting will be automatically moved to biome configs.
* Added: jungle trees, ground bush and vines.
* Fixed many bugs.

##2.0.6

* Added support for Height Mod in single
* Fixed some crashes when client connect to server
* Grass and foliage colors now works, but changing color is strange
* RemoveSurfaceStone - now disable stone noise what appears on surface sometimes

## 2.0.1

* Many code reworked. So fix old bugs and add new :/
* Allow send biome config to clients ( only biome place settings )
* New settings for biome colors, sky colors and fog color
* TC mod for SSP
* You can create TC worlds with SPP minecraft choosing world type in world creation options.

## 1.2.14

* Fix /tc check command
* Fix replacement block data.

## 1.2.13

* Add block data for replace, like ores before ( Thanks Raws! )
* Add BiomeRarityScale ( Thanks Raws!)
* Fix custom biome cause IllegalArgumentException, now custom biome is ocean biome for other plugins.
* Fix not delete sapling when custom tree grow

## 1.2.12

* Rename WaterLevel to WaterLevelMax (automatically)
* Delete CustomTreeMinTime and CustomTreeMaxTime now use only customTreeChance
* Added block data to ore and plant resource ( Thanks Raws! )
* New option in biome files NotBorderNear
* Make default config looks like normal 1.1 minecraft.

## 1.2.10

* New biome manager
* Added resources from 1.0.1 minecraft
* New command /tc map for fast biome map creation
* Many small fixes.

## 1.1.2

* Fix canyonMaxLength. 
* Fix underWaterOre. 
* Small hack for lighting

## 1.1.1

* Fix bug with not reading settings

## 1.1

* Remove some deprecated settings in world config.
* Better documentations for world config.

## 1.0

* Reworked resource system. This changes explained in biome config files.
* Replace blocks now have height settings
* Many small fixes.

# Phoenix Terrain Mod 

## 0.9.6

* Fix bo2 plugins.
* Remake /ptm check command - now this check or create config files 
* Added custom biomes settings.
* Sky and Hell biomes - now available too

## 0.9.5

* Fix NoClass bug.

## 0.9.4

* Fix for 1.8 added additional 
* Water and lava source fix. 
* Spawn villages on water fix. 
* Half trees fix ( except big trees) 
* Split ObjectsEnabled settings to per object 
* Added canyons settings.

## 0.8.2

* Fix custom objects biomes.

## 0.8.1
* fix: bo2 all biome
* fix: bo2 half spawn
* Added grow from sapling

## 0.8

* Added spawn command.
* Added DefaultSettings.ini on start
* Added Default BOBPlugins folder on start
* Added BOB list command for world

## 0.7.1

* Fix custom objects biomes.

## 0.7

* Fix dungeon settings.
* Add check command.
* Add waterBlock settings - block id of sea water.
* Add ceilingBedrock settings - bedrock on top layer.
* Add disableNotchHeightControl - when enabled terrain generate on full map,
without height factor.
* Add CustomHeightControl - list of custom height factor, 17 double entries, each entire control of 7 blocks height from down. Positive entry - better chance of spawn blocks, negative - smaller.

## 0.6.7

* Forgot to add copying from old folders to new, sorry.

## 0.6.6

* Add reload and biome commands.

## 0.6.5

* Better replacement, some fix with plugin init.

## 0.6.4

* Fix underground lakes.

## 0.6.3

* Remove oldgen.

## 0.6.2

* Fix flowing bug.

## 0.6.1

* Fix replacement.

## 0.6

* Some code clean up.
* Fix regen and may be wrong generation after restart.

## 0.5

* Convert older bukkit version to be a plugin.


