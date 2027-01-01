# Minecraft service access

[Flenvar 0.65.4 Public Beta 1](README.md) · [Session handling](PRIVACY.md#privacy)

Flenvar is a Windows desktop client. The player initiates sign-in in the account menu. Browsing local installations and editing settings do not require a Minecraft session.

## Sign-in and launch

1. The desktop client requests a device code from Microsoft’s consumers endpoint with the scope `XboxLive.signin`. If the player chooses Remember me on Windows, Flenvar also requests `offline_access` for session renewal. The player enters the code on a Microsoft page in their browser. The launcher polls for the result.
2. The Rust process requests an Xbox user token and XSTS authorization for Minecraft services.
3. Flenvar makes the following requests to `api.minecraftservices.com` in order. A failed check stops sign-in.

| Request | Purpose | Required result |
| --- | --- | --- |
| `POST /authentication/login_with_xbox` | Exchange Xbox authorization for a Minecraft session. | Minecraft access token |
| `GET /entitlements/mcstore` | Check whether this account can play Java Edition. | An item named `game_minecraft` or `product_minecraft` in this build |
| `GET /minecraft/profile` | Identify the player for game startup. | Valid player name and profile UUID |

4. On Play, Flenvar checks the session and selected installation before starting Java. A local installation name cannot substitute for a Minecraft profile. The launcher passes the game token to Java as described in [Privacy](PRIVACY.md#privacy).

## Verification status

On 1 January 2027, a Windows test of Flenvar 0.65.0 using the bundled AppID and device code flow reached Minecraft Entitlements (HTTP 200). Microsoft, Xbox, XSTS and Minecraft authentication succeeded. Flenvar found no recognized Java Edition entitlement, as expected for this account, and stopped before the profile request. HTTP 200 confirms that the request succeeded. It does not establish ownership.

Mojang Enforcement confirmed API access for the AppID on 31 December 2026. The HTTP 403 at `login_with_xbox` reported on 0.47.0 did not recur in the January test. API access does not imply endorsement of Flenvar.

### Public Beta 1 checks

0.65.4 adds an installer and an optional update check. The installer and ZIP contain identical launcher bytes. The release panel was tested in Chromium with simulated GitHub replies. Windows upgrade and end-to-end update download validation are pending.

The Flenvar profile and password reset flow are separate from Microsoft authorization. Recovery was tested with simulated responses.

| Check | Result |
| --- | --- |
| Rust suite on Linux | 120 passed, 0 failed, 7 ignored |
| Desktop interface in Chromium | Checked world search, late responses, retry, keyboard controls and saved skins after restart. Seven views were opened without a Flenvar login in each of the seven languages at 1240 × 750. |
| Simulated account flows | Checked registration, recovery, tester controls and the application registration error. |
| Windows x64 | Tested through the entitlement check with an unlicensed account. Profile retrieval, game launch and multiplayer still need a live test with a licensed account. |

Launch diagnostics can check the selected Java 21 or 25 runtime and resolve the main class with `--dry-run`. The optional graphics check uses LWJGL to request a hidden OpenGL 3.3 context without loading Minecraft, mods or account data. A successful check does not establish game compatibility.

Windows GPU validation and an authenticated launch through the main menu, a test world, exit and relaunch remain outstanding. Play requires a valid session, Java Edition entitlement and player profile.

### Earlier baseline

| Alpha 24 check | Result | Scope |
| --- | --- | --- |
| Rust tests | 62 passed on Linux | Includes simulated authentication, rejection of missing entitlements and argument checks with a test Java program. |
| Java 25 with 26.1.2 | Exit 0 for Vanilla and Fabric | Java resolved both main classes using real libraries and `--dry-run`. No gameplay or rendering occurred. |
| Local file reuse | 61 Vanilla files and 7 additional Fabric files | A prepared test directory supplied all startup files for the quick check. A full installation still needs game assets. |
| Windows x64 | Cross-compiled | Full Windows gameplay and multiplayer with an authenticated account remain unverified. |

## Reviewing a sign-in error

Flenvar records the public client ID used at the start of the attempt, whether it matches the bundled ID, the sign-in flow and stages returning HTTP 200. If Minecraft reports an invalid app registration, **Prepare support request** previews a local English draft. Nothing is sent automatically. Restoring the built-in ID clears saved Microsoft credentials after confirmation. Authenticated gameplay remains unverified.

The account panel shows the failed service stage and HTTP status when available. The copyable summary for a session exchange refusal includes the public application ID. It omits passwords, device codes and session tokens. Never post raw game command lines, logs or credentials in an issue.
