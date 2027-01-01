# <img src="media/icon.svg" width="36" alt=""> Flenvar

**0.65.0 · Public Beta 1 · Windows x64 · Rust**

[Español](README.es.md) · [Minecraft API review](API.md) · [Privacy](PRIVACY.md#privacy) · [Discord](https://discord.gg/bPFFfw7MRw)

[**Download Flenvar for Windows x64**](https://github.com/piroshok17/Flenvar/raw/refs/heads/main/downloads/Flenvar-0.65.0-Public-Beta-1-Windows-x64.zip) · [SHA-256](downloads/Flenvar-0.65.0-Public-Beta-1-Windows-x64.zip.sha256)

Flenvar is an independent launcher for Minecraft Java Edition. Manage installations, import saves, organize mods and preview skins without an invitation. A Flenvar account is optional. Cloud profiles remain invite-only.

> **Before you download**  
> Playing requires a Microsoft account with a Java Edition license. On 1 January 2027, Flenvar reached the license check on Windows (HTTP 200). The test account had no Java Edition license, so the launcher stopped before loading a player profile. Launching the game with a licensed account remains unverified. [Test details](API.md#verification-status).

## Getting started

1. Use the download link above. The green Code button downloads the entire repository.
2. The executable is unsigned. Run the PowerShell command below in your download folder and compare the ZIP hash. Discard the file if the hashes differ. Keep Windows security protections enabled.
3. Extract the whole folder and open **Flenvar.exe**. You need [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
4. Test with a copy of your world first. If you used the closed beta, close Flenvar and back up `%LOCALAPPDATA%\Flenvar\alpha-01` before updating. This build reuses that folder.
5. To connect your game account, select **Accounts → Microsoft · Minecraft Java**. Enter your Microsoft password only in the browser.

```powershell
Get-FileHash -Algorithm SHA256 .\Flenvar-0.65.0-Public-Beta-1-Windows-x64.zip
```

SHA-256 `923a99c75e73095a21b65086def12b79ea4da2bb682efcd0b657d9b7681c721c`

Screenshots below may show an earlier beta.

![Flenvar home with the installation selector, Play and Continue](media/home-en.jpg)

## Flenvar accounts

With an invitation, choose **Create account** and enter the verification code sent to your email. A tester account lets you save a preview skin, language and Discord preferences to your profile. Microsoft sign-in and a Minecraft license are still required to play.

Select **Forgot your password?** while signed out. Enter the email code and a new password, then sign in again. This resets only your Flenvar password. Never post invitation or email codes in issues or Discord.

Select **Rename** in your account to change your Flenvar username. Your email and Minecraft identity stay the same. The owner can search tester profiles and suspend or restore cloud access without deleting profiles or local installations. The owner panel groups tester access, action history and invitations. Counts show access status across all testers, even when searching by name.

## Profile skins

On sign-in, Appearance loads your Flenvar skin and arm model unless the installation has its own skin or an unsaved draft. Select Classic or Slim and **Update profile skin** to save that choice across devices. **Remove local skin** returns to the profile preview without deleting your original PNG.

## Local wardrobe

Open **Appearance**, import a 64 × 64 PNG, select the model and use **Local wardrobe → Save copy**. Keep up to 24 skins, star favorites or export a texture as PNG. Select a thumbnail to preview it, then save for the current installation. Copies remain available across Flenvar accounts for the same Windows user after sign-out.

## Installation tools

- Search installations by name, version or loader. Star a favorite to filter the list or spot it in the top selector.
- If the Java memory limit exceeds available RAM, **Play** lets you adjust the allocation before startup. You can retry a failed preflight check from the same panel.
- In **Appearance**, drop a 64 × 64 PNG up to 1 MiB. Choose Classic or Slim, rotate the character and press **Walk**. Drafts last until you close Flenvar. Save each skin to its installation to keep it.

![Local skin preview with Flenvar’s sample character](media/appearance-en.jpg)

The skin changes only the Flenvar preview. Your Minecraft profile and in-game appearance stay the same.

## Installations and local saves

An **installation** groups a Minecraft version, loader, mods and settings. A **local save** is a world you play in that installation. For example, two worlds can share a Fabric setup while a separate Vanilla installation keeps its own saves.

| Installations | Local saves |
| --- | --- |
| ![Switch installations without leaving the list](media/installations-en.jpg) | ![Search worlds and check version warnings](media/worlds-en.jpg) |

- Switch installations without returning to Home or losing your place in the list. **Play** opens the selected installation. Use a world's own button to go straight to that save on supported versions.
- Check for version mismatches, back up a world before opening it or restore a copy to a new folder.
- Open the clock to see the last launch, duration and launch count for each installation. Time includes loading and menus.

## Mods and servers

| Fabric catalog | Saved servers |
| --- | --- |
| ![Modrinth mods and pack import](media/mods-en.jpg) | ![Saved servers with addresses hidden](media/servers-en.jpg) |

Browse Modrinth, import compatible `.mrpack` files or try Vanilla in isolation while keeping your mods and saves intact. Find resource packs and shaders under **Mods → Installed** and backups under **Local saves → Backups**. On compatible versions, **Join** passes the selected server to Minecraft.

## Compatibility and support

- Vanilla and Fabric with Java 21 or 25 as required. Forge and NeoForge support is experimental for 1.21.1.
- [Launch diagnostics](API.md#verification-status) can test Java and graphics before sign-in. These checks stop before gameplay.
- The interface and optional Discord Rich Presence support English, Spanish, Russian, Brazilian Portuguese, French, German and Italian. Screenshots use sample data.

Maintained by [piroshok17](https://github.com/piroshok17). [Report an issue](https://github.com/piroshok17/Flenvar/issues) with your version and steps to reproduce it. Keep credentials, sign-in codes, private addresses and raw logs out of public reports.

To support development, star this repository or make a voluntary contribution on [Ko-fi](https://ko-fi.com/piroshok17_).

**NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**
