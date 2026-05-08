``#mtb-generated:<namespace>/<multiblock_id>/move/set_pos``<br>

This function is used to move the whole multiblock to the current position.

# Context:
This function needs to run as the root marker of the multiblock instance that you want to edit.
It also needs to run at the position you want to move the multiblock to.

> [!NOTE]
> You can use the selector ``@e[type=minecraft:marker,tag=<namespace>-<multiblock_id>,tag=mtb.root]`` to find the root marker

# Example:

```mcfunction
# Reposition the multiblock when the player clicks with a new schematic item, in the right menu

# The implementing datapack uses a player ID system to link the multiblocks with the player
scoreboard players operation #search tbs.ID = @s tbs.ID

execute if score @s schematic.menu matches 2 if score @s schematic.click matches 1.. as @e[type=minecraft:marker,tag=tech_datapack-industrial_furnace,tag=mtb.root,tag=td.currently_placing,predicate=tech_datapack:match_player_id] run function #mtb-generated:tech_datapack/industrial_furnace/move/incr_x

```