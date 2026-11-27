# Integration versions

The 1.10.2 entries refer to the implemented MMD source branch. The **1.11.2 port is local and unpublished**; its [pinned builds and qualification](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Port-Status) document the checks performed so far. General manual gameplay and visual acceptance remain separate. Install third-party jars for the same Minecraft version.

| Mod | Minecraft versions | Integration |
| --- | --- | --- |
| **Pam’s HarvestCraft** | 1.10.2, 1.11.2 | Temperature-sensitive natural growth for supported crops and fruit, including fruit logs and saplings. |
| **AgriCraft** | 1.10.2 | Climate suitability for natural crop-stick growth, using the planted seed’s identity while preserving genetics and cross-crop behaviour. |
| **Forestry** | 1.10.2, 1.11.2 | Local temperature and seasonal humidity information for Forestry climate consumers. Forestry’s own controlled climates retain precedence. |
| **Mystical Agriculture** | 1.10.2, 1.11.2 | Magical resource crops remain exempt by default, with configurable mappings available to bring them into the climate system. |
| **Tough As Nails** | 1.10.2, 1.11.2 | Uses Sky’s local temperature as the environmental basis for its temperature system, while retaining body-temperature responses, clothing, wetness, thirst and other survival mechanics. |
| **JEI** | 1.10.2, 1.11.2 | A Climate Requirements category showing recognised plants’ preferred temperatures and current local suitability. |
| **Hwyla** | 1.10.2, 1.11.2 | Crop temperature requirements and growth status when looking at supported plants. |
| **The One Probe** | 1.10.2, 1.11.2 | Crop temperature requirements and growth status when looking at supported plants. |
| **CraftTweaker** | 1.10.2, 1.11.2 | Scripts can customise crop temperatures, exempt plants, map biomes to climates and query local conditions. |
| **Biomes O’ Plenty** | 1.10.2, 1.11.2 | Biome climate mappings that give its supported biomes appropriate seasonal weather. |
| **Thaumcraft** | 1.10.2 | Climate mappings for supported Overworld biomes. |
| **AbyssalCraft** | 1.10.2, 1.11.2 | Climate mappings for supported Overworld biomes. |
| **Vampirism** | 1.10.2, 1.11.2 | Climate mappings for supported Overworld biomes. |
| **GeographiCraft** | 1.10.2, 1.11.2 | Biome changes are respected when choosing climate defaults. |
| **BiomeTweaker** | 1.10.2, 1.11.2 | Biome changes are respected when choosing climate defaults. |
| **Realistic Terrain Generation** | 1.10.2 | Seasonal snow and ice generation in RTG worlds. |
| **Open Terrain Generator** | 1.10.2, 1.11.2 | Seasonal snow and ice generation in supported OTG terrain. |
| **Biome Bundle** | 1.10.2, 1.11.2 | Seasonal snow and ice generation when used with Open Terrain Generator. |
| **The Lost Cities** | 1.10.2, 1.11.2 | Seasonal snow and ice generation in Lost Cities worlds. |
| **Base Metals** | 1.10.2, 1.11.2 | Supplies mercury for the thermometer recipe. Other mods providing the appropriate mercury ingredient can also be used. |

The pinned 1.11.2 Biomes O’ Plenty, OTG/Biome Bundle and Lost Cities builds have completed [repeated whole-chunk comparisons with and without weather](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Performance-and-Multiplayer). All seven biome/generator profiles also pass fresh seasonal population checks. BOP’s native decoration variation and the effects of dense winter cover are documented with the results.

RTG, Thaumcraft and AgriCraft have no published 1.11.2 targets in this qualification set. Their 1.10.2 support remains documented in its own guide. The pinned JEI 4.5.1.296 bridge has completed [packaged client checks and screenshot review](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-JEI-Client-Checks), including live C/F readouts, server rules, optional plants, disabling and reconnects. General manual gameplay remains separate.

The 1.11.2 CurseForge relation list contains 17 optional projects and is [prepared for publishing](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Publishing-and-Dependencies). Forge retains its existing annotation-based requirements and load ordering; `mcmod.info` contains descriptive metadata, without a dependency list.
