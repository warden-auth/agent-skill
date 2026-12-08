# Warden SDK: VB.NET

The C# SDK as a tiny library your VB.NET project references. Requires .NET 8+. Current version: Warden.Client 1.2.0.

## Install

```sh
curl -o Warden/WardenClient.cs --create-dirs https://wardenauth.dev/packages/csharp/1.2.0/WardenClient.cs
curl -o Warden/Warden.csproj https://wardenauth.dev/packages/csharp/1.2.0/Warden.csproj
dotnet add reference Warden/Warden.csproj
```

Run in your project folder (.NET 8+). VB.NET can't compile C# source, so the SDK is a tiny C# library your project references.

- Then `Imports Warden`.
- The API is the same as C#. Use `Await` in an `Async` method, or `.GetAwaiter().GetResult()` from `Sub Main`.

## Quick start

`Program.vb`, with the seller's application ID and public key in place of the placeholders:

```vb
Imports Warden

Module Program
    Sub Main()
        Dim app As New WardenClient("YOUR_APP_ID",
            "YOUR_PUBLIC_KEY",
            "1.0", "https://wardenauth.dev/api/v1")

        app.InitAsync().GetAwaiter().GetResult()
        Console.Write("License key: ")
        Dim user = app.LicenseAsync(Console.ReadLine()).GetAwaiter().GetResult()
        Console.WriteLine("Welcome " & user.Username & "!")
    End Sub
End Module
```

This is the minimum. Add what SKILL.md asks for: fail closed on every error, `check` on a timer, and the valuable parts fetched after sign-in.

## Errors

Failures throw `WardenException`; `ex.Response` holds the server's reply when it rejected the request.

## Methods

| Call | What it does |
|---|---|
| `Await app.InitAsync(…)` | Start a session. Call this first. |
| `Await app.LoginAsync(…)` | Log in with a username and password. |
| `Await app.RegisterAsync(…)` | Create an account by redeeming a license key. |
| `Await app.LicenseAsync(…)` | Log in with just a license key. |
| `Await app.UpgradeAsync(…)` | Redeem another key on an existing account. |
| `Await app.CheckAsync(…)` | Whether the session is still logged in. |
| `Await app.CheckBlacklistAsync(…)` | Whether this machine's IP or HWID is blacklisted. |
| `Await app.VarAsync(…)` | Read a global variable. |
| `Await app.GetVarAsync(…)` | Read one of the user's variables. |
| `Await app.SetVarAsync(…)` | Write one of the user's variables. |
| `Await app.FileAsync(…)` | Download a file into memory. |
| `Await app.WebhookAsync(…)` | Call one of your webhooks through the server. |
| `Await app.LogAsync(…)` | Send a log line to your dashboard. |
| `Await app.BanAsync(…)` | Ban the current user (e.g. after detecting a debugger). |
| `Await app.TamperAsync(…)` | Report a debugger, cracking tool, hook or modified client; follow the action Warden returns. |
| `Await app.FetchOnlineAsync(…)` | Usernames with a logged-in session. |
| `Await app.FetchStatsAsync(…)` | User, online and key counts. |
| `Await app.ChatGetAsync(…)` | The last 50 messages in a channel. |
| `Await app.ChatSendAsync(…)` | Post to a channel. |
| `Await app.LogoutAsync(…)` | End the session. |

`file` takes a file ID from the dashboard's Files page and `var` a variable's name from its Variables page. For any other call's exact parameters, read the SDK file's own definition before using it; don't guess.

## Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/vbnet: edit `Program.vb`, then `dotnet run` (needs .NET 8+ (or open WardenExample.vbproj in Visual Studio)).
