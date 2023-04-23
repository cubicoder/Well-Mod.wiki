Welcome to the Well Mod wiki!

# Configuration
This mod has a variety of configuration options, split into client and server config files as per Forge's post-1.12.2 system.

Client config (located in the `config` folder in the root Minecraft directory):  
* `playSound`: Play the well cranking sound when someone takes fluid from a well (default: **true**)

Server config (located in the `serverconfig` folder in the directory for each world, meaning separate worlds can have separate settings):  
* `tankCapacity`: How many millibuckets of a fluid can wells hold (default: **100000**, set to 0 to disable)
* `onlyOnePerChunk`: When set to true, all wells in the chunk will stop working while there's more than 1 (default: **false**)
* `dataList`: Handle what fluids wells collect based on biome, and how much (default: `["{}"]`)

## Data config
Data is stored in a list. Each entry can take the following format:  
```
{MinTicks:50,MaxTicks:60,Fluid:{FluidName:"minecraft:lava",Amount:1000},Biomes:["minecraft:forest","minecraft:plains"],BiomeTags:["minecraft:is_nether"]}
```
* `Fluid` (required) defines the fluid name and amount in millibuckets to be generated.
* `MinTicks` and `MaxTicks` (optional) define the random range of ticks in which a well will generate the specified fluid. For a constant interval, set these to the same number. If not included, values will revert to the internal default (`MinTicks:160` and `MaxTicks:200`).
* `Biomes` and `BiomeTags` (optional) are lists of biomes and biome tags for which this data entry will apply. If not included, the data entry will apply to all biomes, essentially becoming a new default entry.  
**NOTE:** in 1.16, biome tags do not exist; instead, biome categories are used. They mostly correspond with the biome tags, but the way to enter them into the data config is different. Do not include the namespace, and remove the `is_`. For example, instead of `BiomeTags:["minecraft:is_nether"]`, you would just write `BiomeTags:["nether"]`.

Using a configuration GUI mod, such as MrCrayfish's [Configured](https://github.com/MrCrayfish/Configured), is highly recommended.