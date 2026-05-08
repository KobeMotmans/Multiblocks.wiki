``#mtb-generated:<namespace>/<multiblock_id>/outline/show``

This function is used to show the outline for your multiblock. It can be used to easily mark placement without causing much visual lag.

![an example image](https://github.com/KobeMotmans/Multiblocks/blob/dev/docs/images/industrial_furnace_outline.png?raw=true)

# Context:
This function needs to run as the root marker of the multiblock instance that you want to edit.

> [!NOTE]
> You can use the selector ``@e[type=minecraft:marker,tag=<namespace>-<multiblock_id>,tag=mtb.root]`` to find the root marker

# Example:

```mcfunction
# during placement, show an outline instead of the whole blueprint
function #mtb-generated:tech_datapack/industrial_furnace/outline/show
```