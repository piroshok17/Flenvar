# <img src="media/icon.svg" width="36" alt=""> Flenvar

**Private alpha 0.10.1 · Windows x64 · Rust** &nbsp; [Español](README.es.md) · [API access](API.md) · [Privacy](PRIVACY.md#privacy)

Flenvar is an independent desktop launcher for Minecraft: Java Edition. Players can keep a Vanilla world and a modded Fabric installation separate, each with its own saves, settings and memory limit.

**A request for Minecraft service access has been submitted. Approval is pending.** Flenvar requires a valid session, Java Edition entitlement and player profile to launch the game. Local instance management works while signed out. This repository contains documentation and screenshots only.

![Signed-out home screen showing Survival with the Snowy Taiga cover and separate game instances](media/home-en.png)

## Why Flenvar requests access

When the player chooses to sign in, Microsoft handles authentication in the browser. Flenvar uses Xbox authorization to obtain a Minecraft session, check game ownership and retrieve the Java profile for direct launch. Minecraft is not bundled with Flenvar.

The account checks have been tested with simulated responses. A full launch with a real account remains unverified. [See the exact requests, failure cases and test coverage](API.md).

## In this build

| Area | What players can do |
| --- | --- |
| Installations | Check game files against Mojang metadata, reuse matching downloads and select Java 21 or 25. |
| Fabric | Install the loader on supported versions, review dependencies and import compatible Modrinth packs into separate instances. |
| Local content | Disable mods, check for updates and restore removed files from an instance’s trash. |
| Personalization | Choose a cover, switch between English, Spanish and Russian, or opt into Discord Rich Presence. |

![Fabric catalog showing the performance pack and individual mod installation controls](media/mods-en.png)

Nahui Hardcore and Skyblock are example instances. The NeoForge label is a preset. This build installs Vanilla and Fabric only.

Maintained by [piroshok17](https://github.com/piroshok17). [Public questions](https://github.com/piroshok17/Flenvar/issues) are welcome. Never post login codes, tokens or process command lines.

**NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**
