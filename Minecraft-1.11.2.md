# Minecraft 1.11.2

> Release 0.1.21.111021 · Forge 13.20.1.2588 · Java 8 · API 8 · config 8. [Download on GitHub](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/releases/tag/0.1.21.111021). [Also available on CurseForge](https://www.curseforge.com/minecraft/mc-mods/skysrealisticweather/files/9858141).

The 1.11.2 port keeps the 365-Minecraft-day year, Per Biome Climate default, configurable seasons, farming rules, thermometers, local heating and API contracts. It uses version-appropriate integration jars and the Forge 1.11 APIs.

[Port status and pinned integration builds](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Port-Status) · [Building and disposable checks](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Building)

## Players

- [Getting started](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Getting-Started)
- [Configuration](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Configuration)
- [Climate presets and biome mapping](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Climates-and-Biomes)
- [Weather events](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Weather-Events)
- [Farming](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Farming)
- [Thermometers](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Thermometers)
- [Distant rain and snow](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Distant-Weather)

## Packs and servers

- [Pack setup](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Pack-Author-Workflow)
- [Mod integrations](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Modpack-Integrations)
- [CraftTweaker](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-CraftTweaker)
- [Generator compatibility](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Generator-Compatibility)
- [Administration](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Administration)
- [Saved world settings](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Saved-World-Settings)
- [Dependency metadata and publishing](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Publishing-and-Dependencies)
- [Real-world weather requests](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Real-World-Weather)

## Java API

- [API setup and compiled examples](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-API-Getting-Started)
- [Overview](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-API-Overview)
- [Complete reference](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-API-Reference)
- [Cookbook](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-API-Cookbook)
- [World generation](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-API-World-Generation)
- [Registration and events](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-API-Registration-and-Events)
- [Heating and zones](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Temperature-Zones)

## Qualification

Packaged native checks cover crop growth, optional bridges, climate queries, world generation, heaters, thermometer crafting and save/reload. Three complete API examples compile against the 1.11.2 API. Distant weather draws through an offscreen graphics context without opening a game window.

The longer climate sample completes without crashes and passes 335/336 balance checks. British Isles averages 35.025 snow dates/year against an upper target of 35; this small outlier remains recorded without changing thresholds.

Two real packaged clients now pass the documented multiplayer scenarios. Repeated generation comparisons cover vanilla, Biomes O’ Plenty, OTG/Biome Bundle and Lost Cities, with a separate dense-snow stress case. See [multiplayer and performance results](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Performance-and-Multiplayer) for timings, the park-tree fix and comparison limits. [JEI client checks and screenshot review](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-JEI-Client-Checks) are also complete, including a compact-panel layout fix. The port has been accepted for release after local gameplay testing. See [troubleshooting](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Troubleshooting) and [version support](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/Version-Support).
