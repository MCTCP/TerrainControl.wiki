Here the biome config file is explained. Each biome has it's own config file. You can find the biome config files in /plugins/TerrainControl/worlds/_worldname_/BiomeConfigs.


`BiomeSize:4`

>Size of the biome.

`BiomeRarity:100`

`BiomeColor:0x999900`

`BiomeRivers:true`

`IsleInBiome:`

`BiomeIsBorder:`

`NotBorderNear:`

`BiomeTemperature:0.8`

`BiomeWetness:0.4`

##Terrain Generator Variables
`BiomeHeight:0.1`

`BiomeVolatility:0.3`

`MaxAverageHeight:0.0`

> If this value is greater than 0, then it will affect how much, on average, the terrain will rise before leveling off when it begins to increase in elevation.

> If the value is less than 0, then it will cause the terrain to either increase to a lower height before leveling out or decrease in height if the value is a large enough negative.

`MaxAverageDepth:0.0`

> If this value is greater than 0, then it will affect how much, on average, the terrain (usually at the ottom of the ocean) will fall before leveling off when it begins to decrease in elevation. 

> If the value is less than 0, then it will cause the terrain to either fall to a lesser depth before leveling out or increase in height if the value is a large enough negative.

`Volatility1:0.0`

`Volatility2:0.0`

> Another type of noise. This noise is independent from the place in the biome. That means that even if you set this to someting high (like 1.0), there will still be some flat areas. The larger the values the more chaotic/volatile landscape generation becomes.

> Setting the values to negative will have the opposite effect and make landscape generation calmer/gentler.

`VolatilityWeight1:0.5`

`VolatilityWeight2:0.45`

> Adjusts the weight of the corresponding volatility settings. This allows you to change how prevalent you want either of the volatility settings to be in the terrain.

`DisableBiomeHeight:false`

> Disables all noises except Volatility1 and Volatility2. Disables default block chance from height: normally lower areas are filled with stone and higher areas are air. If you set this to true, you will get a Nether/Skylands-like world.

`CustomHeightControl:0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0`

> List of custom height factor, 17 double entries, each entire control of about 7 blocks height from down. Positive entry - better chance of spawn blocks, negative - smaller. You can for example make underground caves or floating islands with this.

> Values which affect your configuration can only be found by experimenting. Values may be very high or very low, like ~3000.0 depends from height

> Example:

> CustomHeightControl:0.0,-2500.0,0.0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0

> Makes empty layer above bedrock layer. Looks like some underground cave.

`SurfaceBlock:2`

`GroundBlock:3`

`ReplacedBlocks:None`

`disableNotchPonds:false`

##Biome visual settings
> Warning: these settings will only work for clients with the single player version of TerrainControl installed!

`SkyColor:0x7ba5ff`

`WaterColor:0xffffff`

`GrassColor:0xffffff`

`FoliageColor:0xffffff`

##Resources
    UnderGroundLake(50,60,2,5,0,50)
    Dungeon(8,100,0,128)
    Ore(DIRT,32,20,100,0,128,STONE)
    Ore(GRAVEL,32,10,100,0,128,STONE)
    Ore(CLAY,32,1,100,0,128,STONE)
    Ore(COAL_ORE,16,20,100,0,128,STONE)
    Ore(IRON_ORE,8,20,100,0,64,STONE)
    Ore(GOLD_ORE,8,2,100,0,32,STONE)
    Ore(REDSTONE_ORE,7,8,100,0,16,STONE)
    Ore(DIAMOND_ORE,7,1,100,0,16,STONE)
    Ore(LAPIS_ORE,7,1,100,0,16,STONE)
    UnderWaterOre(SAND,7,4,100,DIRT,GRASS)
    UnderWaterOre(CLAY,4,1,100,DIRT,CLAY)
    CustomObject()
    Plant(RED_ROSE,4,100,0,128,GRASS,DIRT,SOIL)
    Plant(YELLOW_FLOWER,4,100,0,128,GRASS,DIRT,SOIL)
    Grass(LONG_GRASS,1,20,100,GRASS,DIRT)
    Plant(PUMPKIN,1,3,0,128,GRASS)
    Liquid(WATER,20,100,8,128,STONE)
    Liquid(LAVA,10,100,8,128,STONE)

##Mob spawning
`spawnMonstersAddDefaults:true`

`spawnMonsters:[]`

`spawnCreaturesAddDefaults:true`

`spawnCreatures:[]`

`spawnWaterCreaturesAddDefaults:true`

`spawnWaterCreatures:[]`