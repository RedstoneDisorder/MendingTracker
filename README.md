# MendingTracker
![Modrinth Downloads](https://img.shields.io/modrinth/dt/kLfekvnT?logo=modrinth)
![Modrinth Version](https://img.shields.io/modrinth/v/kLfekvnT)

This mod adds a HUD element that tracks how many equipment pieces need mending, and how much XP is needed to fully repair all your items. If MiniHUD is installed, an info line can be displayed instead.

## Minecraft compatibility

| Minecraft | Mending Tracker build | Java |
| --- | --- | --- |
| 26.4 and 26.4.1 | `1.0.2_mc26.4-26.4.1` | 25 |
| 26.2 and 26.3 | [1.0.1_mc26.2-26.3](https://modrinth.com/mod/mending-tracker/version/oVDyNdoh) | 25 |
| 26.1, 26.1.1 and 26.1.2 | [1.0.0_mc26.1-26.1.2](https://modrinth.com/mod/mending-tracker/version/dNVqOT3x) | 25 |
| 1.21.11 | [1.0.0_mc1.21.11](https://modrinth.com/mod/mending-tracker/version/WCrcCm7v) | 21 |

## Installation

1. Install [Fabric Loader](https://fabricmc.net/use/installer/) for your Minecraft version. Use Loader 0.20.1 for the 26.4 and 26.4.1 build.
2. Put the matching Mending Tracker JAR and [Fabric API](https://modrinth.com/mod/fabric-api) in the client's `mods` folder. Fabric API `0.170.0+26.4.1` supports both 26.4 and 26.4.1.
3. Open the settings with `/mendingTracker` in-game or through [Mod Menu](https://modrinth.com/mod/modmenu/version/22.0.0-rc.3). For the optional `infoMending` line, install [MiniHUD 0.42.1](https://modrinth.com/mod/minihud/version/0.42.1) and [MaLiLib 0.31.1](https://modrinth.com/mod/malilib/version/0.31.1) and enable the line in MiniHUD.

The mod keeps its settings in `config/mending-tracker.json`.

## Building

Set `JAVA_HOME` to a JDK 25 installation and run `./gradlew build` (`.\gradlew.bat build` on Windows). Use `build/libs/mending-tracker-1.0.2_mc26.4-26.4.1.jar` for installation. The Gradle wrapper downloads the required Gradle version.

The `26.2-26.3`, `26.1.x`, and `1.21.11` branches contain the source for the corresponding older builds.

## Suggestions?
Please submit feedback through [GitHub issues](https://github.com/RedstoneDisorder/MendingTracker/issues)! I already have some ideas in mind, like adding an ETA when running XP farms or an uninstalling feature to revert changes to MiniHUD's config.
