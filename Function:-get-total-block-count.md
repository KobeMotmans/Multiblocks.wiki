``#mtb-generated:<namespace>/<multiblock_id>/get_total_block_count``

This function is used to get the amount of blocks that need to be correct for the multiblock to complete.

# Context:
This function needs to run as the root marker of the multiblock instance you want inspect.

> [!NOTE]
> You can use the selector ``@e[type=minecraft:marker,tag=<namespace>-<multiblock_id>,tag=mtb.root]`` to find the root marker

### Return:
<ins>block count</ins>: The amount of blocks in the structure.

# Example:

```mcfunction
# Calculate the progress of the multiblock in a percentage and show it in the action bar (run as the multiblock)

scoreboard players set #100 temp 100

execute store result score #block_count temp run function #mtb-generated:tech_datapack/industrial_furnace/get_total_block_count
execute store result score #progress temp run function #mtb-generated:tech_datapack/industrial_furnace/progress

scoreboard players operation #progress temp *= #100 temp
scoreboard players operation #progress temp /= #block_count temp

title @a[distance=..20] actionbar [{text:"Industrial furnace progress: ",color:"gold"},{objective:"temp",name:"#progress"},{text:"%"}]
```