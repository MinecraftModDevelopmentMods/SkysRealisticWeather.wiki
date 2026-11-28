# Integration versions

Both the 1.10.2 and 1.11.2 versions are released. The 1.11.2 [pinned builds and qualification](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Port-Status) document its supported integration versions and checks. Install third-party jars for the same Minecraft version. The [1.12.2 candidate](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.12.2-Port-Status) is local and unpublished; its entries below are marked candidate.

| Mod | Minecraft versions | Integration |
| --- | --- | --- |
| **Pam’s HarvestCraft** | 1.10.2, 1.11.2, 1.12.2 candidate | Temperature-sensitive natural growth for supported crops and fruit, including fruit logs and saplings. |
| **AgriCraft** | 1.10.2, 1.12.2 candidate | Climate suitability for natural crop-stick growth, using the planted seed’s identity while preserving genetics and cross-crop behaviour. |
| **Forestry** | 1.10.2, 1.11.2, 1.12.2 candidate | Local temperature and seasonal humidity information for Forestry climate consumers. Forestry’s own controlled climates retain precedence. |
| **Mystical Agriculture** | 1.10.2, 1.11.2, 1.12.2 candidate | Magical resource crops remain exempt by default, with configurable mappings available to bring them into the climate system. |
| **Tough As Nails** | 1.10.2, 1.11.2, 1.12.2 candidate | Uses Sky’s local temperature as the environmental basis for its temperature system, while retaining body-temperature responses, clothing, wetness, thirst and other survival mechanics. |
| **JEI** | 1.10.2, 1.11.2, 1.12.2 candidate | A Climate Requirements category showing recognised plants’ preferred temperatures and current local suitability. |
| **Hwyla** | 1.10.2, 1.11.2, 1.12.2 candidate | Crop temperature requirements and growth status when looking at supported plants. |
| **The One Probe** | 1.10.2, 1.11.2, 1.12.2 candidate | Crop temperature requirements and growth status when looking at supported plants. |
| **CraftTweaker** | 1.10.2, 1.11.2, 1.12.2 candidate | Scripts can customise crop temperatures, exempt plants, map biomes to climates and query local conditions. |
| **Biomes O’ Plenty** | 1.10.2, 1.11.2, 1.12.2 candidate | Biome climate mappings that give its supported biomes appropriate seasonal weather. |
| **Thaumcraft** | 1.10.2, 1.12.2 candidate | Climate mappings for supported Overworld biomes. |
| **AbyssalCraft** | 1.10.2, 1.11.2, 1.12.2 candidate | Climate mappings for supported Overworld biomes. |
| **Vampirism** | 1.10.2, 1.11.2, 1.12.2 candidate | Climate mappings for supported Overworld biomes. |
| **GeographiCraft** | 1.10.2, 1.11.2, 1.12.2 candidate | Biome changes are respected when choosing climate defaults. |
| **BiomeTweaker** | 1.10.2, 1.11.2, 1.12.2 candidate | Biome changes are respected when choosing climate defaults. |
| **Realistic Terrain Generation** | 1.10.2, 1.12.2 candidate | Seasonal snow and ice generation in RTG worlds. |
| **Open Terrain Generator** | 1.10.2, 1.11.2, 1.12.2 candidate | Seasonal snow and ice generation in supported OTG terrain. |
| **Biome Bundle** | 1.10.2, 1.11.2, 1.12.2 candidate | Seasonal snow and ice generation when used with Open Terrain Generator. |
| **The Lost Cities** | 1.10.2, 1.11.2, 1.12.2 candidate | Seasonal snow and ice generation in Lost Cities worlds. |
| **Base Metals** | 1.10.2, 1.11.2, 1.12.2 candidate | Supplies mercury for the thermometer recipe. Other mods providing the appropriate mercury ingredient can also be used. |
| **KubeJS** | 1.12.2 candidate | Original Nashorn scripts: crop/biome rules, loaded climate queries, controls, callbacks and owned zones. |
| **Had Enough Items** | 1.12.2 candidate | Alternative recipe viewer using the JEI climate category. |
| **Oh The Biomes You’ll Go** | 1.12.2 candidate | Original author biome climate mappings and glacier exception. |
| **Traverse** | 1.12.2 candidate | Biome climates and native glaciers. |
| **Defiled Lands** | 1.12.2 candidate | Biome climates and protected defiled ice plains. |
| **Project: Vibrant Journeys** | 1.12.2 candidate | Overworld biome climate mappings. |
| **Ice and Fire** | 1.12.2 candidate | Glacier climate and native cover. |
| **Sakura** | 1.12.2 candidate | Bamboo and maple forest climates. |
| **Scape and Run: Parasites** | 1.12.2 candidate | Parasite biome mapping with native precipitation flags. |
| **Zoesteria** | 1.12.2 candidate | 52 curated climates and native snowy rocky/alpine exceptions. |
| **Biome Bundle O’ Plenty** | 1.12.2 candidate | OTG seasonal surface integration; virtual and saved biomes can differ. |
| **Vanilla Vistas** | 1.12.2 candidate | OTG seasonal surface integration. |

The pinned 1.11.2 Biomes O’ Plenty, OTG/Biome Bundle and Lost Cities builds have completed [repeated whole-chunk comparisons with and without weather](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Performance-and-Multiplayer). All seven biome/generator profiles also pass fresh seasonal population checks. BOP’s native decoration variation and the effects of dense winter cover are documented with the results.

RTG, Thaumcraft and AgriCraft have no published 1.11.2 targets in this qualification set. Their 1.10.2 support remains documented in its own guide. The pinned JEI 4.5.1.296 bridge has completed [packaged client checks and screenshot review](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-JEI-Client-Checks), including live C/F readouts, server rules, optional plants, disabling and reconnects. General manual gameplay remains separate.

The 1.11.2 CurseForge relation list contains 17 optional projects and is [documented separately](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Publishing-and-Dependencies). Forge retains its existing annotation-based requirements and load ordering; `mcmod.info` contains descriptive metadata, without a dependency list.

The 1.12.2 [biome audit](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.12.2-Biome-Audit) records the project-total download cutoff, registry extensions and unqualified pack-specific targets. GeographiCraft is pinned to 0.9.8.5 because 1.0 fails native dedicated-server spawn setup without weather as well. Dregora RL is not qualified outside its intended pack configuration.

The local 1.12.2 candidate has separate [generation and multiplayer results](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.12.2-Performance-and-Multiplayer), [JEI/HEI client checks](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.12.2-Recipe-Viewer-Checks) and [transport qualification](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.12.2-Client-Transport). Its 32 optional release relationships are prepared, but no 1.12.2 binary or Maven artifact is published yet.
