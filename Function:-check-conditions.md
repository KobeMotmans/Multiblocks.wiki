``#mtb-generated:<namespace>/<multiblock_id>/check_conditions``

This function is used to check if all the additional conditions are true.

# Context:
This function needs to run as the root marker of the multiblock instance you want inspect.

> [!NOTE]
> You can use the selector ``@e[type=minecraft:marker,tag=<namespace>-<multiblock_id>,tag=mtb.root]`` to find the root marker

### Return:
<ins>conditions met</ins>: ``1`` if all conditions are met, else ``fail``

# Example:

```mcfunction
# Run a particle command while the multiblock is completed (run as the multiblock root)

execute store result #conditions temp run function #mtb-generated:tech_datapack/industrial_furnace/check_conditions
execute store result #progress temp run function #mtb-generated:tech_datapack/industrial_furnace/get_progress
execute store result #block_count temp run function #mtb-generated:tech_datapack/industrial_furnace/get_block_count

execute if score #conditions temp matches 1 if score #progress temp = #conditions temp run particle happy_villager ~ ~ ~ 
```
