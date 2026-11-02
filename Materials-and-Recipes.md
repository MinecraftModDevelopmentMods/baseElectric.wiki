# Materials And Recipes

Recipes use the shared [basePower recipe mode](https://github.com/MinecraftModDevelopmentMods/basePower/wiki/Configuration-and-Recipes). Minecraft 1.10.2 does not have recipe-book advancements. Use a compatible recipe viewer and the actual crafting grid; server configuration governs alternatives.

## From Raw Materials To Electronics

1. Crush potatoes for starch, then smelt to bioplastic. Properly registered pack rubber can also satisfy relevant insulation recipes.
2. Crush appropriate carbon material to obtain `dustCarbon`; combine with sand for silicon mix, then smelt to silicon ingots.
3. Make copper/tin/gold nuggets. Normal integrated circuits use two rows: `sss/nnn`, silicon ingots above one supported nugget type, producing three.
4. Make blank boards shapelessly from plastic and copper plate; Normal also permits copper ingot.
5. Solder mix uses two tin dust plus lead or silver dust, producing three; smelt it. Normal also registers copies of lead/tin/silver ingots as solder-compatible.
6. Combine blank board, microchip and solder shapelessly for a control circuit.
7. Craft the PSU from wire, circuit board and the mode's iron/steel ingredient, then build machine frames.

Tech microchips use `prp/sss/nnn`, plastic around redstone above silicon and supported nuggets. Tech PSU uses steel plate. Apocalyptic adds salvage down the electronics chain and omits ordinary photovoltaic crafting; progression can involve registered villager trades.

## Conductors And Stores

Six electric conduits: `ppp/ccc/ppp`, plastic/rubber above and below copper ingots. A compact alternative uses plastic/rubber and copper rods. Electric track is shapeless conduit + steel frame.

Battery pattern is `pXp/pYp/pZp`, plastic on the sides:

| Battery | X | Y | Z |
| --- | --- | --- | --- |
| Lead-acid | Lead ingot | Sulfur | Water bucket |
| Nickel-hydride | Nickel ingot | Redstone | Water bucket |
| Alkaline | Iron ingot | Gunpowder | Zinc ingot |
| Lithium | Lithium ingot | Redstone | Carbon dust |

Bucket return is part of the water-battery recipe; it is not an extra free water source.

## Standard Machines

One-part frame is `uX./pfp`; two-part frame `uXY/pfp`. `u=PSU`, `p=steel plate`, `f=steel frame`.

| Machine | X | Y |
| --- | --- | --- |
| Steam generator | Steam conduit | Governor |
| Hydro generator | Sprocket | Sprocket |
| Battery array | Chest | - |
| Crusher | Sprocket | Diamond |
| Laser turret | Diamond | Emerald, or reversed |
| Drill | Diamond block | - |
| Assembler | Crafting table | - |
| Growth chamber | Flower pot | Microchip |
| Growth controller | Flower pot | Circuit board |
| Electric oven | Glass pane | PSU |
| Distiller | Bucket | Bucket |
| Pump | Piston | Bucket |
| Refinery | Piston | Sprocket |

Arc furnace: eight brick blocks around a PSU. Photovoltaic outside Apocalyptic: `ggg/sss/wuw`, glass panes, silicon, wire and PSU. LED: glass panes / microchips / wire, three of each. Electric switch: lever above wire-frame-wire.

## Minerals And Interoperability

Lithium ore smelts to one ingot or crushes to two powder; powder smelts to ingot. Sulfur ore crushes to four sulfur powder. Canonical names include `oreLithium`, `dustLithium`, `ingotLithium`, `nuggetLithium`, and `oreSulfur`/`dustSulfur`/`sulfur`, with British sulfur aliases.

Fresh OreSpawn profiles prefer Mineralogy sulfur, then BaseMinerals, then baseElectric. Lithium prefers BaseMinerals, otherwise baseElectric. Disabled alternatives remain editable; existing user choices win. Unmodernised BaseMinerals may still need a manual sulfur overlap adjustment.

The lithium nugget is an **unused legacy registration with no demonstrated producer in the tested pack**, not a prerequisite for lithium batteries. Do not invent a conversion recipe to obtain it. Other required survival paths were replayed through actual crafting/processing in the [progression checks](https://github.com/MinecraftModDevelopmentMods/basePower/blob/master-1.10.2/docs/1.10/recipe-progression-checks.md).

[Exact current recipe source](https://github.com/MinecraftModDevelopmentMods/baseElectric/blob/a7f987d5fad0cac148affbe9804a4e0b45f2c672/src/main/java/zone/moddev/mc/baseelectric/init/Recipes.java)
