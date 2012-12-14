BO3 objects will be the successor of the [[BO2 objects]]. They do not exist in the stable TC versions, and in the development versions they are quite useless.

## Getting BO3s
Currently, the only way to make a BO3 is to create an empty file with the extension `.bo3`, like `example.bo3`. Place it in one of the custom object folders and start the server. You will notice that Terrain Control has added some default settings.

A *very* simple example BO3 can be found [here](https://dl.dropbox.com/u/23288978/terraincontrol/BO3Test.zip).

## Placing the BO3s in your world
Works exactly like the BO2s, but `spawnInBiome` is now `ExcludedBiomes`. If you want your BO3 in just a few biomes, it is recommend to not use `UseWorld`, but to write the BO3 name directly in the `Tree` or `CustomObject` resources, or the `BiomeObjects` list.

## The settings in the BO3 file

### BO3 object

`Author:Unknown`

> The author of the BO3 object. Not used by Terrain Control, but it can be used by an external application.

`Description:No description given`

> A short description of the BO3 object. Not used by Terrain Control, but it can be used by an external application.

`Version:3`

> BO3s have version number three. Don't change this! It can be used by external applications to do a version check.

`SettingsMode:WriteAll`

> Normally, each time Terrain Control reads the BO3 object, it also writes to it. With this setting you can change how Terrain Control writes to this BO3. Possible modes:

> * `WriteAll` - Autoupdate settings from old versions, order them, add comments, reset invalid settings and remove custom comments.
> * `WriteWithoutComments` - Same as `WriteAll`, but removes all comments, both the ones of Terrain Control and your own.
> * `WriteDisable` - Don't write to the comment files. Errors are not corrected, old settings are read, but they are also not corrected. Custom comments won't be removed with this mode.

### Main settings

`Tree:true`

> This needs to be set to true to spawn the object in the Tree and Sapling resources.

`Frequency:1`

> The frequency of the BO3 from 1 to 200. Tries this many times to spawn this BO3 in a chunk when using the CustomObject(...) resource.

`Rarity:100.0`

> The rarity of the BO3 from 0 to 100. Each spawn attempt has rarity% chance to succeed when using the CustomObject(...) resource.

> The rarity can be very small. 0.0001 is possible.

`RotateRandomly:false`

> If you set this to true, the BO3 will be placed with a random rotation.

`SpawnHeight:highestBlock`

> The spawn height of the BO3 - randomY, highestBlock or highestSolidBlock.

`ExcludedBiomes:`

> When spawned with the UseWorld keyword, this BO3 should NOT spawn in the following biomes.

> If you write the BO3 name directly in the BiomeConfigs, this will be ignored.

> `ExcludedBiomes:All` will make this object not spawn in UseWorld.

### Blocks

> All the blocks used in the BO3 are listed here.

> Syntax: `Block(id[.data],x,y,z[,nbtfile.nbt,chance[,anothernbtfile.nbt,chance[,...]]])`

> So Block(CHEST,0,0,0,chest.nbt,50,anotherchest.nbt,100) will spawn a chest at the BO3 origin, and give it a 50% chance to have the contents of chest.nbt, or, if that fails, a 100% percent chance to have the contents of anotherchest.nbt.

> The NBT file needs to be structured like this (you can name the Data compound tag to whatever you want):

> ![chest.nbt > Compound tag Data > some other tags. with (String) id set to Chest](http://i.imgur.com/1T31X.png)