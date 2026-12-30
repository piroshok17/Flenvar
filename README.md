# <img src="media/icon.svg" width="36" alt=""> Flenvar

**Private alpha 0.24.0 · Windows x64 · Rust** &nbsp; [Español](README.es.md) · [Minecraft API review](API.md) · [Privacy](PRIVACY.md#privacy)

Flenvar is an independent desktop launcher for Minecraft: Java Edition. Each instance has its own worlds, mods, memory limit and window settings. The launcher prepares Java and game files and starts Java directly.

**Sign-in status.** We have requested access to Minecraft services. The last reported live attempt returned HTTP 403 at the Minecraft session exchange, before the license check. We have yet to verify a full launch with an eligible account. This public repository contains documentation and screenshots only.

![Signed-out Flenvar home screen with the active instance and Play button](media/home-en.png)

## What players can do

- **Prepare an instance.** Choose Vanilla or Fabric, set up Java 21 or 25 and reuse matching files from a local Minecraft installation. Forge and NeoForge support is experimental for 1.21.1.
- **Scan offline.** Open Installation → Scan offline to see what Flenvar has cached, what can be copied from `.minecraft` and how much remains to download. The scan needs matching local metadata and leaves files untouched.
- **Manage mods.** Browse Modrinth, import compatible packs and check dependencies. An isolated Vanilla test leaves the original mods and saves in place.
- **Protect saves.** Import a copy, create a verified backup before launch or restore to a new folder.
- **Choose a destination.** Quick Play can pass a selected world or saved server to compatible game versions. Launch requires a valid Microsoft session, Java Edition entitlement and player profile.

| Worlds | Saved servers |
| --- | --- |
| ![Per-world backup and play controls](media/worlds-en.png) | ![Server list with hidden addresses](media/servers-en.png) |

## What we verified

Java 25 resolved both the Vanilla and Fabric entry classes for 26.1.2 in dry runs. These checks stop before the game opens. [Test results and API requests](API.md) explain the boundaries of that verification.

| Launch diagnostics | Fabric catalog |
| --- | --- |
| ![Quick Java test without the full asset download](media/diagnostics-en.png) | ![Fabric installation controls](media/mods-en.png) |

The screenshots use sample data. The interface supports English, Spanish and Russian.

Maintained by [piroshok17](https://github.com/piroshok17). [Report an issue](https://github.com/piroshok17/Flenvar/issues) without credentials, device codes, private addresses or raw logs.

**NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**
