This page focuses on the basics of creating and editing biomes including changing ground and water blocks, ore generation, tree/plant spawning and creating hills/pits.  For info on the `replaceblocks` feature, using `customheightcontrol` and more difficult features like waterfalls see Advance Biomes Customization (Under Construction).

Biome editing may be broken into four main parts- placement, terrain generation, biome population and appearance.  For information on placement see the <a href="https://github.com/Wickth/TerrainControl/wiki/Biome-Placement">biome placement</a> page.

## Terrain Generation
Editing the generation can change the relative heights of a biomes features, what its water and ground are made of, and how volatile its terrain is.

The first and most important variable in determining a biomes height is the `BiomeHeight` setting.  This variable is dependent on what `WorldHeightBits` is set to in the worldconfig.  Minecraft divides the terrain height it generates into equal positive and negative values with a `BiomeHeight` of 0.0 representing the middle.  On default settings (`WorldHeightBits:7`) the terrain will generate up to 128 blocks in height, which would put `BiomeHeight:0.0` at y=64.  If `WorldHeightBits` is changed to 8 then the generation height doubles to 256, and every height settings effect roughly doubles.  `WorldHeightBits:0.0` becomes y=128 and upping it to 0.1 will have double the effect of raising it to 0.1 on `WorldHeightBits:7`.  Upping the `WorldHeightBits` to 8 is necessary to get terrain generation up to the maximum of 256.  `WorldHeightBits` may be lowered to have the opposite effect, with each step lower the terrain generation max height will be cut in half.  A `WorldHeightBits` of 6 would not generate terrain above y=64.  Note: These features do not work if the generator is set to Old Generator in the worldconfig.

The following table can help with determining what height settings to use based on `WorldHeightBits` of 7 and 8.  Do not use -2.0 as a `BiomeHeight` setting as this is bugged.  Also note the terrain will not generate to the max of 256 and will stop at 255, if not a few blocks before that.  `BiomeHeight` may have any value between -10 and 10, although any value above/below 4/-4 has no further effect.

<table>
  <tr><th>BiomeHeight</th><th>WorldHeightBits:7</th><th>WorldHeightBits:8</th></tr>
  <tr><td>-4         </td><td>0                </td><td>0                </td></tr>
  <tr><td>-3.5       </td><td>7                </td><td>10               </td></tr>
  <tr><td>-3         </td><td>16               </td><td>28               </td></tr>
  <tr><td>-2.5       </td><td>24               </td><td>45               </td></tr>
  <tr><td>-2         </td><td>Error            </td><td>Error            </td></tr>
  <tr><td>-1.99      </td><td>32               </td><td>60               </td></tr>
  <tr><td>-1.5       </td><td>40               </td><td>78               </td></tr>
  <tr><td>-1         </td><td>48               </td><td>95               </td></tr>
  <tr><td>-0.5       </td><td>57               </td><td>111              </td></tr>
  <tr><td>0          </td><td>67               </td><td>128              </td></tr>
  <tr><td>0.5        </td><td>76               </td><td>144              </td></tr>
  <tr><td>1          </td><td>85               </td><td>156              </td></tr>
  <tr><td>1.5        </td><td>94               </td><td>173              </td></tr>
  <tr><td>2          </td><td>102              </td><td>190              </td></tr>
  <tr><td>2.5        </td><td>111              </td><td>207              </td></tr>
  <tr><td>3          </td><td>119              </td><td>223              </td></tr>
  <tr><td>3.5        </td><td>128              </td><td>240              </td></tr>
  <tr><td>4          </td><td>128              </td><td>255              </td></tr>
</table>