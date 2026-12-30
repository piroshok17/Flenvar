# Minecraft service access

[Flenvar 0.24.0](README.md) · [Session handling](PRIVACY.md#privacy)

Flenvar is a Windows desktop client. The player initiates sign-in in the account menu. Browsing local instances and editing settings do not require a Minecraft session.

## Sign-in and launch

1. The desktop client requests a device code from Microsoft’s consumers endpoint with the scope `XboxLive.signin`. If the player chooses Remember me on Windows, Flenvar also requests `offline_access` for session renewal. The player enters the code on a Microsoft page in their browser. The launcher polls for the result.
2. The Rust process requests an Xbox user token and XSTS authorization for Minecraft services.
3. Flenvar makes the following requests to `api.minecraftservices.com` in order. A failed check stops sign-in.

| Request | Purpose | Required result |
| --- | --- | --- |
| `POST /authentication/login_with_xbox` | Exchange Xbox authorization for a Minecraft session. | Minecraft access token |
| `GET /entitlements/mcstore` | Check whether this account can play Java Edition. | An item named `game_minecraft` or `product_minecraft` in this build |
| `GET /minecraft/profile` | Identify the player for game startup. | Valid player name and profile UUID |

4. On Play, Flenvar checks the session and selected installation before starting Java. A local instance name cannot substitute for a Minecraft profile. The launcher passes the game token to Java as described in [Privacy](PRIVACY.md#privacy).

## Verification status

The last reported live attempt reached Xbox authorization and returned HTTP 403 at `login_with_xbox`. The client stopped before calling either GET endpoint. The response alone does not identify the cause. The developer submitted an access request. Live access remains unverified.

| Alpha 24 check | Result | Scope |
| --- | --- | --- |
| Rust tests | 62 passed on Linux | Includes simulated authentication, rejection of missing entitlements and argument checks with a test Java program. |
| Java 25 with 26.1.2 | Exit 0 for Vanilla and Fabric | Java resolved both main classes using real libraries and `--dry-run`. No gameplay or rendering occurred. |
| Local file reuse | 61 Vanilla files and 7 additional Fabric files | A prepared test directory supplied all startup files for the quick check. A full installation still needs game assets. |
| Windows x64 | Cross-compiled | Full Windows gameplay and multiplayer with an authenticated account remain unverified. |

## Reviewing a sign-in error

The account panel shows the failed service stage and HTTP status when available. The copyable summary for a session exchange refusal includes the public application ID. It omits passwords, device codes and session tokens. Never post raw game command lines, logs or credentials in an issue.
