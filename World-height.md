<a name="top"></a>In the [[BiomeConfigs]] there are some settings which control the height and shape of your biomes. Not every setting has been thorougly described yet, so if you have found some more information, please add it here.

## Jump to
* [BiomeHeight](#biomeheight)
* [BiomeVolatility](#biomevolatility)
* [MaxAverageHeight](#maxaverageheight)
* [MaxAverageDepth](#maxaveragedepth)
* [Volatility1 and Volatility2](#volatility1)
* [VolatilityWeight1 and VolatilityWeight2](#volatilityweight1)
* [DisableBiomeHeight](#disablebiomeheight)
* [CustomHeightControl](#customheightcontrol)

##<a name="biomeheight"></a>BiomeHeight
*[Back to top](#top)*

The height of the biome. 0.0 is half of map height. Doesn't work when `ModeTerrain` in the [[WorldConfig]] is set to OldGenerator.

![Comparing...](http://i.imgur.com/ffpQY.png)

-2.0 is currently (checked in 2.1.8 & 2.2.5) bugged; no landmass generates:

![Biome Height Bug](http://i.imgur.com/dNZuZ.png)

Conversion table between the actual height and the `BiomeHeight`  (because worlds are never completely flat, you may see some differences):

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

##<a name="biomevolatility"></a>BiomeVolatility
*[Back to top](#top)*

How hilly the biome is. Doesn't work when `ModeTerrain` in the [[WorldConfig]] is set to OldGenerator.

##<a name="maxaverageheight"></a>MaxAverageHeight
*[Back to top](#top)*

If this value is greater than 0, then it will affect how much, on average, the terrain will rise before leveling off when it begins to increase in elevation.

If the value is less than 0, then it will cause the terrain to either increase to a lower height before leveling out or decrease in height if the value is a large enough negative.

##<a name="maxaveragedepth"></a>MaxAverageDepth
*[Back to top](#top)*

If this value is greater than 0, then it will affect how much, on average, the terrain (usually at the bottom of the ocean) will fall before leveling off when it begins to decrease in elevation. 

If the value is less than 0, then it will cause the terrain to either fall to a lesser depth before leveling out or increase in height if the value is a large enough negative.

##<a name="volatility1"></a><a name="volatility2"></a>Volatility1 and Volatility2
*[Back to top](#top)*

Another type of noise. This noise has a different weight in differnt places in the biome. That means that if you set to 1.0 there will be some flat areas and there will be some hilly areas. 

The larger the values the more chaotic/volatile landscape generation becomes. Setting the values to negative will have the opposite effect and make landscape generation calmer/gentler.

##<a name="volatilityweight1"></a><a name="volatilityweight2"></a>VolatilityWeight1 and VolatilityWeight2
*[Back to top](#top)*

Adjusts the weight of the corresponding volatility settings. This allows you to change how prevalent you want either of the volatility settings to be in the terrain.

##<a name="disablebiomeheight"></a>DisableBiomeHeight
*[Back to top](#top)*

Disables default block chance from height: normally lower areas are filled with stone and higher areas are air. If you set this to true, you will get a Nether/Skylands-like world (depending on the values used in CustomHeightControl).

##<a name="customheightcontrol"></a>CustomHeightControl
*[Back to top](#top)*

List of custom height factors represented by floating point numbers, each entry controls about 7 blocks height. Used to force or surpress blocks a certain altitudes. The left most 0.0 affects biome floor, the right most 0.0 affects biome ceiling.

For 7-bits worlds (WorldHeightBit is set to 7 in the [[WorldConfig]]) there are 17 numbers, for 8-bits worlds there are 33 numbers.

Negative numbers will cause less blocks to spawn at a certain altitude, positive numbers will cause more blocks to spawn. 

Values which affect your configuration can only be found by experimenting. Values may be very high or very low, like ~3000.0 depends from height.

Example:

`CustomHeightControl:0.0,-2500.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0`

Makes empty layer above bedrock layer. Looks like some kind of underground cave.

You can also create skylands with this if you set first 8 values to something near -2500.0.