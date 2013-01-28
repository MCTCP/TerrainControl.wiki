This page focuses on the basics of creating and editing biomes including changing ground and water blocks, ore generation, tree/plant spawning and creating hills/pits.  For info on the `replaceblocks` feature, using `customheightcontrol` and more difficult features like waterfalls see Advance Biomes Customization (Under Construction).

Creating biomes can be broken into four important parts- notes on editing/creating/backing up files, what type the biome is, editing terrain generation and biome populations. 

# Notes on Editing and Creating

## Creating Biome Files
There are two ways to create biome files.  The first is to simply copy and paste an existing biome file, renaming it and adding it to the world config.  Do note the biome file must end with "BiomeConfig" in order to work following this pattern- nameBiomeConfig.ini.  Alternatively you may follow the steps below to add the biome to the `worldconfig` then running Terrain Control so it creates a default biome file for you.

Adding your file to the `worldconfig` is fairly simple.  In the `custombiome` field add the name of your biome file minus the "BiomeConfig" part followed by a colon and a unique number.  The number defines certain biome features such as temperature/wetness and grass/leaf colors.  Vanilla biomes take up the first 23 values (at present), it is recommended you start your numbering with room to spare in case more vanilla biomes are added.  The number may use a vanilla biomes number if you wish for it to have the same settings as that vanilla biome but may not use another custom biomes number/settings.  Keep in mind the custom biomes settings for temp/moisture/color will be ignored if it is set to a vanilla biomes and will not change the vanilla biome.  To change a vanilla biome you must edit its file directly.

Once you have your biome set up in `custombiomes` add it to either `normalbiome`, `borderbiome` or `islebiome` depending on how you want it to generate (more on this below) in the world.  If  you are creating a world using `fromImage` this is technically not necessary to add biomes in one of these three lines since they only determine how biomes are placed on the map.  However if you want normal generation to occur once the image edge has been reached you should add them appropriately. 

## Editing notes
Terrain Control has 3 ways of reading files that is set in the `worldconfig`.  In the `worldconfig` setting `settingsmode` you may enter WriteAll, WriteWithoutComments or WriteDisable.  WriteAll writes the helpful comments detailing how functions work as well as reorganizing information in a sensible order and correcting mistakes.  It will also remove any comments you add, restoring the file to its default state.  WriteWithoutComments removes the helpful comments while still organizing and correcting the files, it will still remove any comments you add as well.  Useful for users more familiar/comfortable with the settings that don't need the comments.  WriteDisable will keep Terrain Control from changing anything in its files.  It won't correct mistakes, organize information or add/remove the comments. Some versions of Terrain Control contain bugs that write to the files incorrectly, if you encounter this using WriteDisable is the only way around it.

When editing the files you should use a simple text editor such as notepad or a code editor such as notepad++ (recommended).  Using complex editors such as Microsoft Word may cause problems since they often save the files with unseen extra formating.  


***Work in progress, more to come***
Side note: Maybe the editing notes should be their own page that is linked to in any basic tutorial that involves file editing?