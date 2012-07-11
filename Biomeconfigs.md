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

`MaxAverageDepth:0.0`

`Volatility1:0.0`

`Volatility2:0.0`

`VolatilityWeight1:0.5`

`VolatilityWeight2:0.45`

`DisableBiomeHeight:false`

`CustomHeightControl:0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0`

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