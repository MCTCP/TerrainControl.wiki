## Gradle
Terrain Control uses [Gradle](http://www.gradle.org/). 

You don't need to have Gradle installed, as Terrain Control contains a small wrapper (Gradle Wrapper, `gradlew`) that automatically downloads Gradle. If you are using the wrapper, use `./gradlew` instead of `gradle` on Unix/Mac and use `gradlew.bat` on Windows.

## Building
The following command will build Terrain Control: (Execute it in the project root)

```
gradle
```

There will now be a file for CraftBukkit in `platforms/bukkit/build/distributions` and one for Forge in `platforms/forge/build/distributions/`.

## Eclipse

### Importing
Run the following command to create the necessary config files:

```
gradle setupDecompWorkspace eclipse
```

Now you can import the projects in Eclipse using `File --> Import --> General --> Exising Projects into Workspace`. Press `Next`. In the next screen, make sure that the checkbox `Search for nested projects` is checked. Now select the project directory as the root directory and import the three projects.

### Running
It is possible to run the Forge version directly from Eclipse. It requires a small amount of work to get this working. We are going the create two configurations, one for the client and one for the Forge server.

Open the `Run Configurations` screen (`Run --> Run Configurations...`). Right-click on `Java Application` and select `New`. Give the configuration a name, for example `TerrainControl Client`. Use the following settings in the `Main` and `Arguments` tabs:

```
Main class:       net.minecraft.launchwrapper.Launch
VM options:       -Xmx1G -Xms512M -Dfml.ignoreInvalidMinecraftCertificates=true
Program args:     --version 1.6 --tweakClass cpw.mods.fml.common.launcher.FMLTweaker --accessToken foo
```

Now repeat these steps for the server, with the following settings:

```
Main class:       cpw.mods.fml.relauncher.ServerLaunchWrapper
VM options:       -Xmx1G -Xms512M -Dfml.ignoreInvalidMinecraftCertificates=true
```

## Netbeans

### Importing
Netbeans users can import the settings generated for Eclipse. Run the following command:

```
gradle setupDecompWorkspace eclipse
```

In Netbeans, click `File --> Import Project --> Eclipse Project...`. Choose `Import Project ignoring Project Dependencies`. Import the `TerrainControl-Common` project, which is located at `path/to/terraincontrol/folder/common`. Ignore the warning about dependencies. (Gradle stores the dependency settings in the project, so you'll be fine.) Repeat these steps for the Bukkit and Forge projects, which are located at `path/to/terraincontrol/folder/platforms/bukkit` and `path/to/terraincontrol/folder/platforms/forge`. The `Project to Import` and the `Destination Folder` should be the same.

### Running
Just like we did for Eclipse, we're going to run the Forge project directly from Netbeans. We're going to create two configurations, one for the client and one for the server.

Right-click the `TerrainControl-Forge` project and select `Properties`. Click on `Run` in the (left) sidebar. Create a new configuration called something like `TC Client`. Use the following settings: 

*Replace the path in the VM options with the correct path. Unfortunately, the path needs to be absolute.*

```
Main class:       net.minecraft.launchwrapper.Launch
VM options:       -Xmx1G -Xms512M -Dfml.ignoreInvalidMinecraftCertificates=true -Dorg.lwjgl.librarypath="path/to/TerrainControl/platforms/forge/build/natives"
Program args:     --version 1.6 --tweakClass cpw.mods.fml.common.launcher.FMLTweaker --accessToken foo
```

Repeat these steps for the server, using these settings:

```
Main class:       cpw.mods.fml.relauncher.ServerLaunchWrapper
VM options:       -Xmx1G -Xms512M -Dfml.ignoreInvalidMinecraftCertificates=true
```

## IntelliJ IDEA

### Importing
Run the following command to create the necessary config files:

```
gradle setupDecompWorkspace ideaModule
```

Now import the project in IDEA: click on the project directory, click OK, click Gradle, click Finish.

### Running
We're going to create to configurations, one to start the Forge client and one to start the Forge server.

Let's start with the client. Click `Run --> Edit Configurations...`. In the screen that pops up, click `+` and select `Application`. Give the configuration a name, for example `TC Client`. Use the following settings:

```
Main class:          net.minecraft.launchwrapper.Launch
VM options:          -Xmx1G -Xms512M -Dfml.ignoreInvalidMinecraftCertificates=true -Dorg.lwjgl.librarypath="path/to/TerrainControl/platforms/forge/build/natives"
Program args:        --version 1.6 --tweakClass cpw.mods.fml.common.launcher.FMLTweaker --accessToken foo
Classpath of module: platforms_forge
```

Note: if the main class is not found, you can use the `...` button next to the text field to select it. Copy-pasting doesn't work sometimes.

Repeat these steps for the server, but use the following settings:

```
Main class:          cpw.mods.fml.relauncher.ServerLaunchWrapper
VM options:          -Xmx1G -Xms512M -Dfml.ignoreInvalidMinecraftCertificates=true
Classpath of module: platforms_forge
```