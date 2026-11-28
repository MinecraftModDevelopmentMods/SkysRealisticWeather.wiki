# Version support and documentation scope

Use a release built for your Minecraft version and loader. Match client and server mod versions. Integration names alone do not establish support for every release of the other mod.

| Minecraft | Loader baseline | Game Java | Mod documented | API | Config | Source |
| --- | --- | --- | --- | --- | --- | --- |
| 1.10.2 | Forge 12.18.3.2511 | Java 8 | 0.1.22.110021 | 8 | 8 | [master-1.10.2](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/tree/master-1.10.2) |
| 1.11.2 | Forge 13.20.1.2588 | Java 8 | 0.1.21.111021 | 8 | 8 | [master-1.11.2](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/tree/master-1.11.2) · [release](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/releases/tag/0.1.21.111021) |
| 1.12.2 | Forge 14.23.5.2859 | Java 8 | 0.1.22.112021 candidate | 8 | 8 | Local checkout; source and binary not published yet. |

The [1.12.2 guide](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/Minecraft-1.12.2) documents the local port and its pack/API features. Its candidate status does not imply a public download.

The 1.11.2 port has its own version hub, API examples, [integration matrix](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/Integration-Versions) and configuration notes. The release is public on GitHub, Maven and [CurseForge](https://www.curseforge.com/minecraft/mc-mods/skysrealisticweather/files/9858141). Automated two-client multiplayer and repeated whole-chunk checks are [documented separately](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/1.11.2-Performance-and-Multiplayer). Do not copy a Forge config or a CraftTweaker script into another port without checking that port’s guide.

## What the version numbers mean

- **Mod version** identifies the client/server build.
- **API version** describes the public Java integration surface. API 8 keeps API 7 query/zone method signatures and adds `FIRE`, `LAVA` and `TORCH` temperature-source values.
- **Config version** controls configuration migration. It is separate from the world’s saved settings schema.
- **World settings schema 1** stores explicit per-world settings and seasonal offsets; child temperature-zone persistence belongs to the child mod.

Source availability, a successful build, a published download and a live multiplayer test are different states. The implementation documented here has local packaged server and API coverage. Refer to each project file’s release information for its distribution status.

---
[Wiki home](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/Home) · [Minecraft 1.10.2 guide](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/wiki/Minecraft-1.10.2) · [Implementation source](https://github.com/MinecraftModDevelopmentMods/SkysRealisticWeather/blob/a4c6f7930c06cd97c2a503deecc6f92137c167f3/README.md)
