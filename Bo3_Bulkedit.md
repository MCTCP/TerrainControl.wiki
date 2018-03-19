> **Note** This page has been copied from the old MCTCP forums. ([Old location](http://forum.mctcp.com/t/bo3-bulkedit-a-tool-to-modify-all-your-bo3-files/1058)). Both the program and the original page were written by [LanToaster](https://github.com/LanToaster).

## Bo3_BulkEdit 2.0
**Overview:**
Bo3_BulkEdit is a Python based tool to modify your exported Objects all at once with the minimum of time Spent.
It now also converts WorldEdit Schematic Files to Bo3 Files.

You can specify several PlaceHolder blocks in your Objects that get Changed automaticly. For Example a building Grid out of IronBlocks can be automaticly Removed, The Center Position can be adjusted by a DiamondBlock or you can get an Array of Blockchecks through EmeraldBlocks so your Objects will always spawn Exactly how you want them to.

Furthermore, it can also create simple Preview Images of your Objects if you require it. This is especially usefull if you created a large amount of Trees or got a Package of Objects and need a quick overview over each object.

## Download:
**Current Version:**
www.the-sanctuary.info/downloads/Bo3_BulkEdit2.rar
www.the-sanctuary.info/downloads/Bo3_BulkEdit2-Images.rar
**Legacy Version:**
www.the-sanctuary.info/downloads/Bo3_BulkEdit(Win).rar

Also, take a look at: Bo3_Layouter
http://forum.mctcp.com/t/bo3-layouter-a-tool-to-create-semi-random-structures/1843

## Configuration:
This is the default Config File:

    ### Default Settings ###
    Obj_default:
        ######################
        ### Basic Settings ###
        ######################
        RemoveComments: -NONE-
        Description: -NONE-
        Tree: -NONE-
        Frequency: -NONE-
        Rarity: -NONE-
        RotateRandomly: -NONE-
        SpawnHeight: -NONE-
        SpawnHeightOffset: -NONE-
        SpawnHeightVariance: -NONE-
        MinHeight: -NONE-
        MaxHeight: -NONE-
        ExtrudeMode: -NONE-
        ExtrudeThroughBlocks: -NONE-
        MaxBranchDepth: -NONE-
        ExcludedBiomes: -NONE-
        SourceBlocks: -NONE-
        MaxPercentageOutsideSourceBlock: -NONE-
        OutsideSourceBlock: -NONE-
        ### Preview - BO3 Bulk Edit will generate an Object Preview ###
        Preview: false
        #################################################
        ###           PlaceHolder  Settings           ###
        ### You may use these Settings Multiple times ###
        #################################################
        AIR_Block: SPONGE:1
        REMOVE_Block: IRON_BLOCK
        CHECK_Block: EMERALD_BLOCK
        BRANCH_Block: GOLD_BLOCK
        CENTER_Block: DIAMOND_BLOCK
        ###############################
        ###      Shift  Object      ###
        ### Moves the Object around ###
        ###############################
        Shift_X: 0
        Shift_Y: 0
        Shift_Z: 0
        ######################################################################################################
        ### Block Changes:                                                                                 ###
        ### EXAMPLE: Change: Block -> RandomBlock | SMOOTH_BRICK:1 -> SMOOTH_BRICK:1,50,SMOOTH_BRICK:2,100 ###
        ######################################################################################################
        Change: Block -> RandomBlock | SMOOTH_BRICK:1 -> SMOOTH_BRICK,40,SMOOTH_BRICK:1,50,SMOOTH_BRICK:2,40,COBBLESTONE,100

You can create different Object Sets like this. Most of the Settings are the same you will find in your Objects, and Bo3_BulkEdit will change them accordingly. The Default Setting of: "-NONE-" wont change a thing.
Apart from that there are some Additional Settings:

Each Set of Settings begins with:
"Obj_NAME" and the Objects that refer to that set of Settings should be named: "Obj-NAME_"
Obviously, the default settings will be used when there is no set of rules for fitting the Prefix.

Prefixes like: "we-" and "Obj-Tree_" will be Removed. So a freshly Exporte PineTree named: "we-Obj-Tree_PineTree.bo3" will result in just a: "PineTree.bo3"

RemoveComments: true
Will remove Comments from the Object
Preview: false
Wether or not it should Generate a Preview Image of the Object.
Shift_X: 0
Shift_Y: 0
Shift_Z: 0
Will Move the Complete Object in the Direction.

AIR_Block: SPONGE:1
REMOVE_Block: IRON_BLOCK
CHECK_Block: EMERALD_BLOCK
BRANCH_Block: GOLD_BLOCK
CENTER_Block: DIAMOND_BLOCK
These
 are PlaceHolder Blocks, that are usually Removed on Processing. You can
 define those more times for the same Setting if you desire.

Change: Block -> RandomBlock | SMOOTH_BRICK:1 -> SMOOTH_BRICK,40,COBBLESTONE,100
Will Change Blocks according to the Line.

**_Please Note that the Spacing in the Config needs to be Exact, and Names/Settings are CaseSensitive_**

## Object Preview:
The Preview setting will require the Image files provided in an extra archive. They contain most of the Aviable Blocks. If you wish to Change or Add to them, you will just need to name the Image according to the Blockname inside your Objects. (*Note: A ":" that represents a DataValue will must be named "-" For Example: "STONE:1" will be "STONE-1.png"*)

The Previews will be placed in a SubDirectory of the Results. 


**_If you have Problems/Questions or Feedback, feel free to Contact me._**

## Download:
**Current Version:**
www.the-sanctuary.info/downloads/Bo3_BulkEdit2.rar
www.the-sanctuary.info/downloads/Bo3_BulkEdit2-Images.rar
**Legacy Version:**
www.the-sanctuary.info/downloads/Bo3_BulkEdit(Win).rar