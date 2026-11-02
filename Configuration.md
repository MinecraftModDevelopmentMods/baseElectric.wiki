# Configuration

Edit `config/baseelectric.cfg` with the process stopped, then restart. An old `electricadvantage.cfg` is imported only if no base configuration exists. Recipe mode lives in `config/basepower.cfg`, not a separate Electric mode.

| Key | Default | Meaning |
| --- | --- | --- |
| `fabricator.recursion_limit` | 5, range 1-255 | Maximum assembler crafting-dependency depth. |
| `options.laser_sound` | `block.note.bass` | Registered sound used by the turret. |
| `options.petrolplastic_fluids` | `refined_oil;oil` | Semicolon-separated refinery feedstock registry names. |

Do not confuse translated display names with fluid registry names. Accepting additional raw crude in the refinery is a pack balance change; built-in crude compatibility does not silently expand this list.

OreSpawn owns world-generation profiles. Electric contributes sulfur and lithium provider rules; default selection considers sibling providers when creating fresh profiles. Persisted choices and imported explicit legacy values stay authoritative. Changing defaults is not automatic regeneration of explored chunks.

`plastic_equals_rubber` in basePower changes shared material aliases, so account for it when investigating insulation or board recipes. Optional converter settings also belong to basePower.

[Recipe modes](https://github.com/MinecraftModDevelopmentMods/basePower/wiki/Configuration-and-Recipes) | [Materials](https://github.com/MinecraftModDevelopmentMods/baseElectric/wiki/Materials-and-Recipes) | [Current configuration source](https://github.com/MinecraftModDevelopmentMods/baseElectric/blob/a7f987d5fad0cac148affbe9804a4e0b45f2c672/src/main/java/zone/moddev/mc/baseelectric/ElectricAdvantage.java)
