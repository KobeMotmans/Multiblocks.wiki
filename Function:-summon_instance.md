``#mtb-generated:<namespace>/<multiblock_id>/summon_instance {args:{<arguments>}}``

This function is used to summon a new instance of your multiblock. It will only summon the marker. The position of the marker will vary depending on the placement mode selected.

# Context:
This function needs to run at the location where you want to place your multiblock

### arguments:
- <ins>mirrored</ins> (optional): boolean | Whether the multiblock should be in a mirrored state when summoned.
- <ins>rotation</ins> (optional): int | The initial rotation of the multiblock. Can be: ``0``, ``90``, ``180``, ``270``

# Example:

```mcfunction
# Place a multiblock where the player clicks with a schematic item in front of them (placement mode facing)
execute if entity @s[y_rotation=-45..45] run return run function #mtb-generated:tech_datapack/industrial_furnace/summon_instance {args:{"rotation":0}}
execute if entity @s[y_rotation=45..135] run return run function #mtb-generated:tech_datapack/industrial_furnace/summon_instance {args:{"rotation":90}}
execute if entity @s[y_rotation=135..225] run return run function #mtb-generated:tech_datapack/industrial_furnace/summon_instance {args:{"rotation":180}}
execute if entity @s[y_rotation=225..315] run return run function #mtb-generated:tech_datapack/industrial_furnace/summon_instance {args:{"rotation":270}}
```