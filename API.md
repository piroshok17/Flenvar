# Minecraft service access

[Flenvar 0.10.1](README.md) · [Session handling](PRIVACY.md#privacy)

Flenvar is a Windows desktop client. The player initiates sign-in in the account menu. Browsing local instances and editing settings do not require a Minecraft session.

## Sign-in and launch

1. The desktop client requests a device code from Microsoft’s consumers endpoint with the scope `XboxLive.signin`. The player enters the code on a Microsoft page in their browser. The launcher polls for the result.
2. The Rust process requests an Xbox user token and XSTS authorization for Minecraft services.
3. Flenvar makes the following requests to `api.minecraftservices.com` in order. A failed check stops sign-in.

| Request | Purpose | Required result |
| --- | --- | --- |
| `POST /authentication/login_with_xbox` | Exchange Xbox authorization for a Minecraft session. | Minecraft access token |
| `GET /entitlements/mcstore` | Check whether this account can play Java Edition. | An item named `game_minecraft` or `product_minecraft` in this build |
| `GET /minecraft/profile` | Identify the player for game startup. | Valid player name and profile UUID |

4. On Play, Flenvar checks the session and selected installation before starting Java. A local instance name cannot substitute for a Minecraft profile. The launcher passes the game token to Java as described in [Privacy](PRIVACY.md#privacy).

## Verification status

The private build passed 27 automated tests. The account tests use synthetic credentials and responses. They check client ID validation, rejection of a missing entitlement and exclusion of the test token from the UI snapshot. A separate Java test checks startup arguments using a test program.

These tests do not establish live service access. End-to-end verification with an eligible account and a real game process is pending. No reviewer needs to post credentials or device codes in this repository.
