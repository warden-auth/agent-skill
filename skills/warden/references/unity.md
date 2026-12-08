# Warden SDK: Unity

One C# file in Assets/, for any Unity platform. Requires Unity 2021.3+. Current version: Warden.Client 1.2.0.

## Install

```sh
curl -o Assets/Warden/WardenClient.cs --create-dirs https://wardenauth.dev/packages/csharp/1.2.0/WardenClient.cs
```

Run in your Unity project folder (Unity 2021.3+). The HWID comes from SystemInfo.deviceUniqueIdentifier.

- Or drop the file into `Assets/Warden/` by hand. The device ID works on every platform Unity builds for.
- The example adds a `WardenLogin` component you can put on any GameObject. Awaits resume on Unity's main thread.

## Quick start

`WardenLogin.cs`, with the seller's application ID and public key in place of the placeholders:

```csharp
using UnityEngine;
using Warden;

public class WardenLogin : MonoBehaviour
{
    private WardenClient _app;

    private async void Start()
    {
        _app = new WardenClient("YOUR_APP_ID",
            "YOUR_PUBLIC_KEY",
            "1.0", "https://wardenauth.dev/api/v1");
        await _app.InitAsync();
    }

    public async void SignIn(string key)
    {
        try
        {
            var user = await _app.LicenseAsync(key);
            Debug.Log($"Welcome {user.Username}!");
        }
        catch (WardenException ex) { Debug.LogError(ex.Message); }
    }

    private void OnDestroy() => _app?.Dispose();
}
```

This is the minimum. Add what SKILL.md asks for: fail closed on every error, `check` on a timer, and the valuable parts fetched after sign-in.

## Errors

Failures throw `WardenException`; `e.Response` holds the server's reply when it rejected the request.

## Methods

| Call | What it does |
|---|---|
| `await app.InitAsync(…)` | Start a session. Call this first. |
| `await app.LoginAsync(…)` | Log in with a username and password. |
| `await app.RegisterAsync(…)` | Create an account by redeeming a license key. |
| `await app.LicenseAsync(…)` | Log in with just a license key. |
| `await app.UpgradeAsync(…)` | Redeem another key on an existing account. |
| `await app.CheckAsync(…)` | Whether the session is still logged in. |
| `await app.CheckBlacklistAsync(…)` | Whether this machine's IP or HWID is blacklisted. |
| `await app.VarAsync(…)` | Read a global variable. |
| `await app.GetVarAsync(…)` | Read one of the user's variables. |
| `await app.SetVarAsync(…)` | Write one of the user's variables. |
| `await app.FileAsync(…)` | Download a file into memory. |
| `await app.WebhookAsync(…)` | Call one of your webhooks through the server. |
| `await app.LogAsync(…)` | Send a log line to your dashboard. |
| `await app.BanAsync(…)` | Ban the current user (e.g. after detecting a debugger). |
| `await app.TamperAsync(…)` | Report a debugger, cracking tool, hook or modified client; follow the action Warden returns. |
| `await app.FetchOnlineAsync(…)` | Usernames with a logged-in session. |
| `await app.FetchStatsAsync(…)` | User, online and key counts. |
| `await app.ChatGetAsync(…)` | The last 50 messages in a channel. |
| `await app.ChatSendAsync(…)` | Post to a channel. |
| `await app.LogoutAsync(…)` | End the session. |

`file` takes a file ID from the dashboard's Files page and `var` a variable's name from its Variables page. For any other call's exact parameters, read the SDK file's own definition before using it; don't guess.

## Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/unity: edit `Assets/Warden/Examples/WardenLogin.cs`, then `Copy Assets/ into your project` (needs Unity 2021.3+).
