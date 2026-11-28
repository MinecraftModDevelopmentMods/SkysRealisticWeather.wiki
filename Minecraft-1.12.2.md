# Minecraft 1.12.2

> Local candidate 0.1.22.112021 · Forge 14.23.5.2859 · Java 8 · API 8 · config 8. No public binary or Maven release is available yet.

This port keeps the 365-Minecraft-day year, Per Biome Climate default, farming rules, thermometers and local heating. It restores AgriCraft, Thaumcraft and RTG, adds original KubeJS support, and expands the climate mappings for popular biome mods. Use this guide for integration builds, API examples and the candidate's recorded qualification. Gameplay testing is required before publication.

## Players and server owners

- [Configuration](1.12.2-Configuration)
- [Weather events](1.12.2-Weather-Events)
- [Farming and seed tooltips](1.12.2-Farming)
- [Thermometers](1.12.2-Thermometers)
- [Administration and weather controls](1.12.2-Administration)
- [Distant weather](1.12.2-Distant-Weather)

## Pack authors

- [Integration builds and port status](1.12.2-Port-Status)
- [CraftTweaker and modpack integrations](1.12.2-Modpack-Integrations)
- [KubeJS rules, queries, controls, events and temperature zones](1.12.2-KubeJS)
- [Biome audit](1.12.2-Biome-Audit)
- [Generator compatibility and OTG virtual/saved biomes](1.12.2-Generator-Compatibility)
- [Building and separate test profiles](1.12.2-Building)
- [Climate testing assumptions](1.12.2-Testing-Assumptions)
- [Generation performance and two-client checks](1.12.2-Performance-and-Multiplayer)
- [JEI and HEI client checks](1.12.2-Recipe-Viewer-Checks)
- [Legacy client transport observations](1.12.2-Client-Transport)

## Java API

The [complete API reference](1.12.2-API-Reference) covers setup with the local API jar, runtime and supplied-biome queries, crop rules, registration, events and world-generation contracts. Matching API numbers do not make different Minecraft versions binary compatible.

Use [temperature zones](1.12.2-Temperature-Zones) for heated or cooled cuboids. Queries for loaded positions never request terrain; generation queries accept the generator’s biome directly. Other mods retain ownership of their controlled climates and registered zones.

Real-world weather remains opt-in and uses the same server-side [Open-Meteo request policy](1.11.2-Real-World-Weather). The [version matrix](Integration-Versions) distinguishes released integrations from this local candidate.
