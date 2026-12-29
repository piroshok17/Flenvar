# <img src="media/icon.svg" width="36" alt=""> Flenvar

**Windows x64 · Rust · Alpha 4** &nbsp; / &nbsp; [Español](README.es.md) · [Microsoft sign-in and privacy](PRIVACY.md)

Flenvar is an independent desktop launcher for Minecraft: Java Edition. It keeps worlds and settings separate for each instance and shares verified game files between installations.

![Flenvar Alpha 4 home screen with Survival selected and separate Play and Installation controls](media/home-en.png)

## Project status

The Windows application is in private testing. This repository contains screenshots and documentation. There is no public executable or source release here.

| Feature | Alpha 4 |
| --- | --- |
| Instances | Create, rename and switch profiles. Renaming an instance keeps its game folder. |
| Vanilla | Check downloads, pause installation and reuse files that match Mojang’s metadata. |
| Java | Detect local x64 runtimes or install Java 21 or 25 in Flenvar’s own directory. |
| Languages | English, Spanish and Russian. Custom profile names stay unchanged. |
| Microsoft sign-in | Implemented and tested with simulated responses. Live service access is pending. |
| Direct launch | Java startup tested with a small test program. A full authenticated Minecraft session remains unverified. |

Nahui Hardcore and Skyblock are example profiles. Mod loader installation is still in development.

## Why Flenvar needs Minecraft API access

When a player signs in, Flenvar needs to authenticate their Microsoft account through Xbox services, check their Java Edition entitlement and retrieve their Minecraft profile. The launcher requires a valid session, entitlement and profile before it starts a game. Players can manage instances without signing in.

The player enters credentials in a Microsoft-hosted browser flow. Flenvar stores no Microsoft passwords or refresh tokens. [Read about session handling and local files](PRIVACY.md).

## Java management

The Java panel shows the required runtime, whether a compatible installation was found and the size of an optional private download. Users can select an existing executable without changing system-wide Java settings.

![Java 25 panel with the runtime size and local file picker](media/java-en.png)

Developed by [piroshok17](https://github.com/piroshok17). For public project questions, use [Issues](https://github.com/piroshok17/Flenvar/issues). Never post login codes, tokens or unredacted command lines.

**NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**
