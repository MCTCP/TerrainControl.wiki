BO3Tools is a Bukkit plugin that allows you to export your WorldEdit selection as a BO3 object. It can also convert a BO2 object to a BO3 object. More tools will be added in the future.

## Features
* Convert a WorldEdit selection to a BO3.
* Lets you select the origin of the BO3.
* Convert a BO2 to a BO3.
* Automatically sets the author of the BO3 to the name of the player who used the command.
* Has size limits which make sure that the BO3 is never larger than 32x256x32.
* Permissions support.
* In-game, so no block lists that need to be updated.
* Doesn't directly use internal server code, so it doesn't need to be updated on every Minecraft update.

## Download, installation and configuration
Make sure that WorldEdit and Terrain Control are installed. Installation works like any Bukkit plugin: drop it in the plugins folder. There is no config file.

Until a BukkitDev project is made, use [this post](http://dev.bukkit.org/server-mods/terrain-control/forum/45632-terrain-control-2-4/?page=11#p216) for the download.

## Commands and permissions
`bo3tools.all` gives access to all the commands. Server operators automatically have this permission.

### exportbo3
`/exportbo3 <name> [--includeair]` exports your WorldEdit selection as a BO3. The BO3 will be placed in the `GlobalObjects` folder. The name will be prefixed with `we-` (WorldEdit) to not overwrite existing BO3s. The name of the player who used the command will be used as the author of the BO3.

BO3Tools sets the origin of the BO3 object at the center of the bottom. If you aren't happy with that, just left-click a block with a wooden hoe before using the command to use that block as the center,

By default BO3Tools won't include air blocks. If your BO3 needs to replace other materials with air make sure that you append `--includeair` to the command.

`/export` is an alias for `/exportbo3`. The permission of the command is `bo3tools.exportbo3`.

### convertbo2
`convertbo2 <name>` converts the selected BO2 to a BO3. It will convert the block list and most of the settings. BO3Tools places the file in the `GlobalObjects` folder. It will add `-converted` to the name. If a player issued the command, his/her name will be used as the author of the BO3. If the console (or anything else that isn't a player) issued the command the author will be set to `Unknown`.

The permission of the command is `bo3tools.convertbo2`.