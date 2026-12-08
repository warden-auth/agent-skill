# Warden SDK: WPF

The C# package in a WPF or WinForms app. Requires .NET 8+ on Windows, or .NET Framework 4.7.2+. Current version: Warden.Client 1.2.0.

## Install

```sh
dotnet nuget add source https://wardenauth.dev/packages/nuget/index.json -n warden
dotnet add package Warden.Client
```

Same package as C#. Works with WPF and WinForms on .NET 8+ or .NET Framework 4.7.2+.

- Call the SDK from `async void` event handlers; the awaits resume on the UI thread, so you can update controls directly.

## Quick start

`MainWindow.xaml.cs`, with the seller's application ID and public key in place of the placeholders:

```csharp
using System.Windows;
using Warden;

public partial class MainWindow : Window
{
    private readonly WardenClient _app = new WardenClient(
        appId: "YOUR_APP_ID",
        publicKey: "YOUR_PUBLIC_KEY",
        version: "1.0",
        apiUrl: "https://wardenauth.dev/api/v1");

    public MainWindow() => InitializeComponent();

    private async void SignIn_Click(object sender, RoutedEventArgs e)
    {
        try
        {
            await _app.InitAsync();
            var user = await _app.LicenseAsync(KeyBox.Text);
            MessageBox.Show($"Welcome {user.Username}!");
        }
        catch (WardenException ex) { MessageBox.Show(ex.Message); }
    }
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

https://github.com/warden-auth/sdk/tree/main/examples/wpf: edit `MainWindow.xaml.cs`, then `dotnet run` (needs .NET 8+ on Windows (or open the .csproj in Visual Studio)).
