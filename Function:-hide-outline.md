``#mtb-generated:<namespace>/<multiblock_id>/outline/hide {args:{<arguments>}}``

This function is used to hide the outline. Take a look at [show outline](./Function:-show-outline) for more info about outlines.

# Context:
This function needs to run as the root marker of the multiblock instance you want to edit.

> [!NOTE]
> You can use the selector ``@e[type=minecraft:marker,tag=<namespace>-<multiblock_id>,tag=mtb.root]`` to find the root marker

# Example:

```mcfunction
# Hide the outline when a position is chosen
function #mtb-generated:tech_datapack/industrial_furnace/outline/hide
```