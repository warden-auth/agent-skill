<!-- Warden rules for AI coding agents. From https://github.com/warden-auth/agent-skill — regenerated with each SDK release. -->

# Warden

Warden (https://wardenauth.dev) is a licensing service for programs that sellers distribute: customers sign in with a license key (or a username and password), and the program only runs, and only gets its valuable parts, while Warden says the key is good. Official SDKs exist for Python, C#, WPF, VB.NET, Unity, Java, Go, Rust, PHP, Ruby, Perl, Lua, JavaScript, TypeScript, React, Vue and C++.

Follow these rules exactly. Licensing code that *looks* right but fails open is worse than none: it gives the seller false confidence.

## 1. Get the app's details, never invent them

The program needs three values from the seller's Warden dashboard (open the application; the **Add Warden to your project** card on its overview shows them, with ready-made code):

| Value | What it is | Safe in the program? |
|---|---|---|
| Application ID | A UUID naming the app | Yes |
| Public key | 64 hex characters; the SDK checks every response against it | Yes |
| Version | Must match **Settings → Version** in the dashboard | Yes |

The API URL is always `https://wardenauth.dev/api/v1`.

- Ask the user for the application ID and public key. If they don't have them yet, write `YOUR_APP_ID` and `YOUR_PUBLIC_KEY` and tell them where to find the real ones. Never make up a UUID or key that looks real.
- **The seller key is different and secret.** It can create, delete and ban keys. It must never appear in a program that customers run, in client-side web code, in a commit, or in your replies. It belongs only on the seller's own server (a bot, a store, a backend), read from an environment variable such as `WARDEN_SELLER_KEY`. If you see one in client code, remove it and tell the user to rotate it (**Settings → Rotate seller key**).
- Never paste, print or log the user's keys, license keys or passwords, and don't ask the user to paste a seller key into the chat.

## 2. Use the official SDK, installed exactly as documented

- Pick the SDK for the project's language from the table below and follow its reference file for the install command, the quick start and the method names. Use the exact install command: SDKs come from `https://wardenauth.dev/packages/…`, not from public registries (a package with a similar name on PyPI or npm is not Warden's).
- Never write your own HTTP calls to the Warden API, and never edit the SDK file. The SDK verifies an Ed25519 signature, a timestamp and a nonce on every response; hand-written requests skip that, so a fake server could unlock the program.
- Never add a switch, flag, debug mode or environment variable that skips the license check or the signature check, not even "for testing". The seller can make a test key in the dashboard instead.
- Don't use KeyAuth's (or any other service's) class names or calls from memory. Warden's names are in the reference files. Moving from KeyAuth: see https://wardenauth.dev/docs/guides/moving-from-keyauth.

| Project | SDK reference | Version |
|---|---|---|
| Python | `references/python.md` | 1.2.0 |
| C# | `references/csharp.md` | 1.2.0 |
| WPF | `references/wpf.md` | 1.2.0 |
| VB.NET | `references/vbnet.md` | 1.2.0 |
| Unity | `references/unity.md` | 1.2.0 |
| Java | `references/java.md` | 1.2.0 |
| Go | `references/go.md` | 1.4.1 |
| Rust | `references/rust.md` | 1.3.0 |
| PHP | `references/php.md` | 1.2.0 |
| Ruby | `references/ruby.md` | 1.2.0 |
| Perl | `references/perl.md` | 1.2.0 |
| Lua | `references/lua.md` | 1.2.0 |
| JavaScript | `references/javascript.md` | 1.2.0 |
| TypeScript | `references/typescript.md` | 1.2.0 |
| React | `references/react.md` | 1.2.0 |
| Vue | `references/vue.md` | 1.2.0 |
| C++ | `references/cpp.md` | 1.2.0 |

## 3. The sign-in flow

1. Create **one** client with the four values (app ID, public key, version, API URL).
2. Call `init` first, once, before anything else. It fails if the version is out of date (show its message: it says where to download the update), the app is paused or the machine is blacklisted.
3. Sign the user in with **one** of:
   - `license(key)`: key only. The usual choice for programs sold by key.
   - `login(username, password)`, plus `register(username, password, key)` for a first-time sign-up, when the seller wants accounts.
   Ask the user which they want if the request doesn't say; default to `license`.
4. Only after sign-in succeeds, start the protected part of the program.
5. Keep checking: call `check` every few minutes (5 is a good default) on a background timer or loop, and exit or lock the program when it returns false or throws. Make sure an error inside the timer can't silently stop the checks. This is what makes a ban, a deleted key or an expired subscription take effect.
6. Call `logout` when the program closes, if it has a clean exit path.

The shape, in Python (write the same in the project's language, with the names from its reference file):

```python
import os, threading
from warden_auth import Warden, WardenError

app = Warden(app_id="YOUR_APP_ID", public_key="YOUR_PUBLIC_KEY",
             version="1.0", api_url="https://wardenauth.dev/api/v1")

def stop(message):
    print(message, flush=True)
    os._exit(1)  # ends the whole program, even from the timer thread below

try:
    app.init()
    app.license(input("License key: "))
    config = app.var("config")        # delivered only after sign-in
except WardenError as e:
    stop(str(e))                      # any failure: not licensed

def keep_checking():
    try:
        still_valid = app.check()
    except Exception:                 # anything at all: treat as signed out
        still_valid = False
    if not still_valid:
        stop("Your session has ended.")  # in a GUI, close the window instead
    timer = threading.Timer(300, keep_checking)
    timer.daemon = True
    timer.start()

keep_checking()
run_program(config)
```

**Fail closed, always.** Every failure means "not licensed": an exception, an error result, no network, a timeout, a bad signature, an unexpected response. Show the message, then stop. Never catch an error and carry on, never treat "couldn't reach the server" as success, and never add an offline mode or a grace period that unlocks the program without a successful sign-in. Each SDK reports failures in its own way (exceptions, error values, `success` flags); the reference file says how.

## 4. Deliver what matters after sign-in

Anything compiled into a program can be extracted, whether or not the user signs in. So keep the valuable parts in Warden and fetch them only after `license` / `login` succeeds:

- **Variables** (`var(name)`): configuration, endpoints, offsets, feature flags, decryption keys. The seller turns on **Require login** for each one in the dashboard (Variables page); remind them.
- **Files** (`file(file_id)`): the real module or payload, downloaded into memory. Don't write it to disk in plain text unless the program genuinely needs a file on disk.
- **Webhooks** (`webhook(name, …)`): call the seller's own APIs through Warden, so their URLs and API keys never ship in the program.
- **User variables** (`get_var` / `set_var`): per-user data and entitlements.

Variables, files, webhooks and chat need the seller to be on the Developer plan or higher.

## 5. Tampering and hardening

- When the program detects a debugger, a cracking tool, a hook or a modified file, call `tamper(kind, detail)` (`kind` is `debugger`, `tool`, `hook` or `modified`; `detail` names what was found) and follow the action it returns: `continue`, `refuse` (stop and show the message) or `banned` (stop). Warden counts strikes and applies the seller's tamper setting, so a single false alarm doesn't ban a paying customer. `ban(reason)` bans outright; use it only for certain cases.
- If the program remembers the license key between runs, store it with the operating system's protected storage (Windows DPAPI, macOS Keychain, libsecret), not a plain text file. Otherwise just ask for it each time.
- Tell the seller about the settings that do the rest, which live in the dashboard, not in code: **HWID lock** (on by default), a short **Session lifetime**, **Version** plus a download URL to refuse old builds, and the expected **file hash** of their release build.

## 6. Other cases

- **The seller doesn't want to change their program** (or it's a Windows program they can't easily edit): suggest the Warden loader, a ready-made Windows sign-in window that downloads, checks and starts their program. No code needed: https://wardenauth.dev/docs/guides/loader.
- **Checking keys from the seller's own server** (a Discord bot, a store, a game server): use the Seller API with the seller key from an environment variable. See `references/seller-api.md`. Never call the Seller API from a program customers run.
- **Web apps**: the browser can't keep anything secret. Use the JavaScript SDK in the browser only to gate the interface, and protect real data on the seller's server.

## 7. Before you finish

Go through this list and fix anything that fails:

- [ ] The official SDK is installed with the documented command, unmodified, and every call goes through it.
- [ ] No seller key anywhere in the program, the repository or your replies. `.env` files holding secrets are in `.gitignore`.
- [ ] `init` runs first; sign-in happens before any protected code or data is touched.
- [ ] Every failure path stops the program or keeps it locked. No offline unlock, no skip flag, no swallowed exception.
- [ ] `check` runs on a timer while the program is open.
- [ ] Valuable data comes from `var` / `file` / `webhook` after sign-in, not from the program itself.
- [ ] The version in the code matches the dashboard's **Settings → Version**.
- [ ] Placeholders (`YOUR_APP_ID`, `YOUR_PUBLIC_KEY`) are either replaced with the user's real values or clearly pointed out to them.

Then tell the user, briefly: what you added, what they still need to fill in or switch on in the dashboard (Require login on variables and files, HWID lock, version and download URL), and how to test it with a test key.

## Reference

- One file per language in `references/`: install, quick start, every method's name in that language, how errors are reported, notes.
- `references/client-api.md`: what each call does on the server.
- `references/seller-api.md`: the server-side API.
- Docs: https://wardenauth.dev/docs · Protecting your app: https://wardenauth.dev/docs/guides/protecting-your-app


_The `references/` files mentioned above follow, below._

---

# references/

## references/python.md


A pip package with no dependencies. Requires Python 3.9+. Current version: warden-auth 1.2.0.

### Install

```sh
pip install https://wardenauth.dev/packages/python/warden_auth-1.2.0-py3-none-any.whl
```

Python 3.9+. No other dependencies. Add the same URL to requirements.txt to pin it.

- Then `from warden_auth import Warden` anywhere in your project.
- If `cryptography` is installed it's used for faster signature checks, but it isn't required.

### Quick start

`main.py`, with the seller's application ID and public key in place of the placeholders:

```python
from warden_auth import Warden, WardenError

app = Warden(
    app_id="YOUR_APP_ID",
    public_key="YOUR_PUBLIC_KEY",
    version="1.0",
    api_url="https://wardenauth.dev/api/v1",
)

app.init()
user = app.license(input("License key: "))
print(f"Welcome {user.username}!")
```

This is the minimum. Add what SKILL.md asks for: fail closed on every error, `check` on a timer, and the valuable parts fetched after sign-in.

### Errors

Every failure raises `WardenError`. When the server rejected the request, `e.response` holds its reply.

### Methods

| Call | What it does |
|---|---|
| `app.init(…)` | Start a session. Call this first. |
| `app.login(…)` | Log in with a username and password. |
| `app.register(…)` | Create an account by redeeming a license key. |
| `app.license(…)` | Log in with just a license key. |
| `app.upgrade(…)` | Redeem another key on an existing account. |
| `app.check(…)` | Whether the session is still logged in. |
| `app.check_blacklist(…)` | Whether this machine's IP or HWID is blacklisted. |
| `app.var(…)` | Read a global variable. |
| `app.get_var(…)` | Read one of the user's variables. |
| `app.set_var(…)` | Write one of the user's variables. |
| `app.file(…)` | Download a file into memory. |
| `app.webhook(…)` | Call one of your webhooks through the server. |
| `app.log(…)` | Send a log line to your dashboard. |
| `app.ban(…)` | Ban the current user (e.g. after detecting a debugger). |
| `app.tamper(…)` | Report a debugger, cracking tool, hook or modified client; follow the action Warden returns. |
| `app.fetch_online(…)` | Usernames with a logged-in session. |
| `app.fetch_stats(…)` | User, online and key counts. |
| `app.chat_get(…)` | The last 50 messages in a channel. |
| `app.chat_send(…)` | Post to a channel. |
| `app.logout(…)` | End the session. |

`file` takes a file ID from the dashboard's Files page and `var` a variable's name from its Variables page. For any other call's exact parameters, read the SDK file's own definition before using it; don't guess.

### Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/python: edit `main.py`, then `python main.py` (needs Python 3.9+).

## references/csharp.md


A NuGet source package for .NET 8+ and .NET Framework 4.7.2+. Requires .NET 8+ or .NET Framework 4.7.2+. Current version: Warden.Client 1.2.0.

### Install

```sh
dotnet nuget add source https://wardenauth.dev/packages/nuget/index.json -n warden
dotnet add package Warden.Client
```

Run in your project folder (.NET 8+, or .NET Framework 4.7.2+). Adding the source is a one-time step per machine.

- Or commit a `nuget.config` with the source, so nobody on the team has to add it.
- `Warden.Client` is a source package: it adds `WardenClient.cs` to your build, so there's no DLL to ship. Then `using Warden;`.
- Pin a version with `dotnet add package Warden.Client --version <version>`.

### Quick start

`Program.cs`, with the seller's application ID and public key in place of the placeholders:

```csharp
using Warden;

using var app = new WardenClient(
    appId: "YOUR_APP_ID",
    publicKey: "YOUR_PUBLIC_KEY",
    version: "1.0",
    apiUrl: "https://wardenauth.dev/api/v1");

await app.InitAsync();
Console.Write("License key: ");
var user = await app.LicenseAsync(Console.ReadLine()!);
Console.WriteLine($"Welcome {user.Username}!");
```

This is the minimum. Add what SKILL.md asks for: fail closed on every error, `check` on a timer, and the valuable parts fetched after sign-in.

### Errors

Failures throw `WardenException`; `e.Response` holds the server's reply when it rejected the request. `CheckAsync()` and `CheckBlacklistAsync()` return booleans instead.

### Methods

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

### Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/csharp: edit `Program.cs`, then `dotnet run` (needs .NET 8+ (or open WardenExample.csproj in Visual Studio)).

## references/wpf.md


The C# package in a WPF or WinForms app. Requires .NET 8+ on Windows, or .NET Framework 4.7.2+. Current version: Warden.Client 1.2.0.

### Install

```sh
dotnet nuget add source https://wardenauth.dev/packages/nuget/index.json -n warden
dotnet add package Warden.Client
```

Same package as C#. Works with WPF and WinForms on .NET 8+ or .NET Framework 4.7.2+.

- Call the SDK from `async void` event handlers; the awaits resume on the UI thread, so you can update controls directly.

### Quick start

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

### Errors

Failures throw `WardenException`; `e.Response` holds the server's reply when it rejected the request.

### Methods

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

### Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/wpf: edit `MainWindow.xaml.cs`, then `dotnet run` (needs .NET 8+ on Windows (or open the .csproj in Visual Studio)).

## references/vbnet.md


The C# SDK as a tiny library your VB.NET project references. Requires .NET 8+. Current version: Warden.Client 1.2.0.

### Install

```sh
curl -o Warden/WardenClient.cs --create-dirs https://wardenauth.dev/packages/csharp/1.2.0/WardenClient.cs
curl -o Warden/Warden.csproj https://wardenauth.dev/packages/csharp/1.2.0/Warden.csproj
dotnet add reference Warden/Warden.csproj
```

Run in your project folder (.NET 8+). VB.NET can't compile C# source, so the SDK is a tiny C# library your project references.

- Then `Imports Warden`.
- The API is the same as C#. Use `Await` in an `Async` method, or `.GetAwaiter().GetResult()` from `Sub Main`.

### Quick start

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

### Errors

Failures throw `WardenException`; `ex.Response` holds the server's reply when it rejected the request.

### Methods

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

### Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/vbnet: edit `Program.vb`, then `dotnet run` (needs .NET 8+ (or open WardenExample.vbproj in Visual Studio)).

## references/unity.md


One C# file in Assets/, for any Unity platform. Requires Unity 2021.3+. Current version: Warden.Client 1.2.0.

### Install

```sh
curl -o Assets/Warden/WardenClient.cs --create-dirs https://wardenauth.dev/packages/csharp/1.2.0/WardenClient.cs
```

Run in your Unity project folder (Unity 2021.3+). The HWID comes from SystemInfo.deviceUniqueIdentifier.

- Or drop the file into `Assets/Warden/` by hand. The device ID works on every platform Unity builds for.
- The example adds a `WardenLogin` component you can put on any GameObject. Awaits resume on Unity's main thread.

### Quick start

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

### Errors

Failures throw `WardenException`; `e.Response` holds the server's reply when it rejected the request.

### Methods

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

### Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/unity: edit `Assets/Warden/Examples/WardenLogin.cs`, then `Copy Assets/ into your project` (needs Unity 2021.3+).

## references/java.md


One file, standard library only. Requires Java 17+. Current version: v1.2.0.

### Install

```sh
curl -o src/main/java/warden/Warden.java --create-dirs https://wardenauth.dev/packages/java/1.2.0/Warden.java
```

Java 17+. A single file with no dependencies: put it in your source tree as package warden.

- It uses `java.net.http` and the JDK's built-in Ed25519 verifier. Then `import warden.Warden;`.
- In Maven or Gradle projects it goes in `src/main/java/warden/`, which is where the command puts it.

### Quick start

`Main.java`, with the seller's application ID and public key in place of the placeholders:

```java
import warden.Warden;

public class Main {
    public static void main(String[] args) throws Exception {
        Warden app = new Warden(
            "YOUR_APP_ID",
            "YOUR_PUBLIC_KEY",
            "1.0",
            "https://wardenauth.dev/api/v1");

        app.init();
        String key = System.console().readLine("License key: ");
        Warden.User user = app.license(key);
        System.out.println("Welcome " + user.username() + "!");
    }
}
```

This is the minimum. Add what SKILL.md asks for: fail closed on every error, `check` on a timer, and the valuable parts fetched after sign-in.

### Errors

Failures throw `Warden.WardenException`; `e.getResponse()` holds the server's reply when it rejected the request.

### Methods

| Call | What it does |
|---|---|
| `app.init(…)` | Start a session. Call this first. |
| `app.login(…)` | Log in with a username and password. |
| `app.register(…)` | Create an account by redeeming a license key. |
| `app.license(…)` | Log in with just a license key. |
| `app.upgrade(…)` | Redeem another key on an existing account. |
| `app.check(…)` | Whether the session is still logged in. |
| `app.checkBlacklist(…)` | Whether this machine's IP or HWID is blacklisted. |
| `app.var(…)` | Read a global variable. |
| `app.getVar(…)` | Read one of the user's variables. |
| `app.setVar(…)` | Write one of the user's variables. |
| `app.file(…)` | Download a file into memory. |
| `app.webhook(…)` | Call one of your webhooks through the server. |
| `app.log(…)` | Send a log line to your dashboard. |
| `app.ban(…)` | Ban the current user (e.g. after detecting a debugger). |
| `app.tamper(…)` | Report a debugger, cracking tool, hook or modified client; follow the action Warden returns. |
| `app.fetchOnline(…)` | Usernames with a logged-in session. |
| `app.fetchStats(…)` | User, online and key counts. |
| `app.chatGet(…)` | The last 50 messages in a channel. |
| `app.chatSend(…)` | Post to a channel. |
| `app.logout(…)` | End the session. |

`file` takes a file ID from the dashboard's Files page and `var` a variable's name from its Variables page. For any other call's exact parameters, read the SDK file's own definition before using it; don't guess.

### Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/java: edit `Main.java`, then `java Main.java` (needs Java 22+ (or javac with Java 17+)).

## references/go.md


One file, standard library only. Requires Go 1.21+. Current version: v1.4.1.

### Install

```sh
curl -o warden/warden.go --create-dirs https://wardenauth.dev/packages/go/1.4.1/warden.go
```

Go 1.21+, standard library only. Run it in your module folder, then import it as <module>/warden (the module name is in go.mod).

### Quick start

`main.go`, with the seller's application ID and public key in place of the placeholders:

```go
package main

import (
    "fmt"

    "myapp/warden" // <your module>/warden
)

func main() {
    app, err := warden.New(
        "YOUR_APP_ID",
        "YOUR_PUBLIC_KEY",
        "1.0",
        "https://wardenauth.dev/api/v1")
    if err != nil {
        panic(err)
    }
    if err := app.Init(); err != nil {
        panic(err)
    }

    var key string
    fmt.Print("License key: ")
    fmt.Scanln(&key)
    user, err := app.License(key)
    if err != nil {
        fmt.Println(err)
        return
    }
    fmt.Printf("Welcome %s!\n", user.Username)
}
```

This is the minimum. Add what SKILL.md asks for: fail closed on every error, `check` on a timer, and the valuable parts fetched after sign-in.

### Errors

Methods return an `error` (a `*warden.Error`); `warden.AsError(err)` gives its `.Message` and the server's `.Response`.

### Methods

| Call | What it does |
|---|---|
| `app.Init(…)` | Start a session. Call this first. |
| `app.Login(…)` | Log in with a username and password. |
| `app.Register(…)` | Create an account by redeeming a license key. |
| `app.License(…)` | Log in with just a license key. |
| `app.Upgrade(…)` | Redeem another key on an existing account. |
| `app.Check(…)` | Whether the session is still logged in. |
| `app.CheckBlacklist(…)` | Whether this machine's IP or HWID is blacklisted. |
| `app.Var(…)` | Read a global variable. |
| `app.GetVar(…)` | Read one of the user's variables. |
| `app.SetVar(…)` | Write one of the user's variables. |
| `app.File(…)` | Download a file into memory. |
| `app.Webhook(…)` | Call one of your webhooks through the server. |
| `app.Log(…)` | Send a log line to your dashboard. |
| `app.Ban(…)` | Ban the current user (e.g. after detecting a debugger). |
| `app.Tamper(…)` | Report a debugger, cracking tool, hook or modified client; follow the action Warden returns. |
| `app.FetchOnline(…)` | Usernames with a logged-in session. |
| `app.FetchStats(…)` | User, online and key counts. |
| `app.ChatGet(…)` | The last 50 messages in a channel. |
| `app.ChatSend(…)` | Post to a channel. |
| `app.Logout(…)` | End the session. |

`file` takes a file ID from the dashboard's Files page and `var` a variable's name from its Variables page. For any other call's exact parameters, read the SDK file's own definition before using it; don't guess.

### Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/go: edit `main.go`, then `go run .` (needs Go 1.21+).

## references/rust.md


One module file plus four common crates. Requires Rust 1.71+. Current version: v1.3.0.

### Install

```sh
curl -o src/warden.rs https://wardenauth.dev/packages/rust/1.3.0/warden.rs
cargo add ureq@3 serde_json ed25519-dalek@2 sha2@0.10
```

Rust 1.71+. The SDK is one module file; the cargo add line pulls in its four dependencies.

- Add `mod warden;` to `main.rs`. Rust has no Ed25519 or HTTP in its standard library, so the SDK uses `ureq`, `serde_json`, `ed25519-dalek` and `sha2`.

### Quick start

`src/main.rs`, with the seller's application ID and public key in place of the placeholders:

```rust
mod warden;

fn main() -> Result<(), warden::WardenError> {
    let mut app = warden::Warden::new(
        "YOUR_APP_ID",
        "YOUR_PUBLIC_KEY",
        "1.0",
        "https://wardenauth.dev/api/v1",
    )?;
    app.init()?;

    let mut key = String::new();
    println!("License key: ");
    std::io::stdin().read_line(&mut key).ok();
    let user = app.license(key.trim())?;
    println!("Welcome {}!", user.username);
    Ok(())
}
```

This is the minimum. Add what SKILL.md asks for: fail closed on every error, `check` on a timer, and the valuable parts fetched after sign-in.

### Errors

Methods return `Result<_, WardenError>`; `e.message` is the reason and `e.response` the server's reply, if any.

### Methods

| Call | What it does |
|---|---|
| `app.init(…)` | Start a session. Call this first. |
| `app.login(…)` | Log in with a username and password. |
| `app.register(…)` | Create an account by redeeming a license key. |
| `app.license(…)` | Log in with just a license key. |
| `app.upgrade(…)` | Redeem another key on an existing account. |
| `app.check(…)` | Whether the session is still logged in. |
| `app.check_blacklist(…)` | Whether this machine's IP or HWID is blacklisted. |
| `app.var(…)` | Read a global variable. |
| `app.get_var(…)` | Read one of the user's variables. |
| `app.set_var(…)` | Write one of the user's variables. |
| `app.file(…)` | Download a file into memory. |
| `app.webhook(…)` | Call one of your webhooks through the server. |
| `app.log(…)` | Send a log line to your dashboard. |
| `app.ban(…)` | Ban the current user (e.g. after detecting a debugger). |
| `app.tamper(…)` | Report a debugger, cracking tool, hook or modified client; follow the action Warden returns. |
| `app.fetch_online(…)` | Usernames with a logged-in session. |
| `app.fetch_stats(…)` | User, online and key counts. |
| `app.chat_get(…)` | The last 50 messages in a channel. |
| `app.chat_send(…)` | Post to a channel. |
| `app.logout(…)` | End the session. |

`file` takes a file ID from the dashboard's Files page and `var` a variable's name from its Variables page. For any other call's exact parameters, read the SDK file's own definition before using it; don't guess.

### Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/rust: edit `src/main.rs`, then `cargo run` (needs Rust 1.71+).

## references/php.md


One file, no required extensions. Requires PHP 8.1+. Current version: v1.2.0.

### Install

```sh
curl -o Warden.php https://wardenauth.dev/packages/php/1.2.0/Warden.php
```

PHP 8.1+, no extensions required. HTTPS API URLs need ext-openssl or ext-curl enabled.

- Signatures use `ext-sodium` when it's loaded, otherwise a built-in verifier on GMP or bcmath, so a stock PHP install works.
- On Windows, enable HTTPS by adding `extension=openssl` to `php.ini`.
- In a web app, keep `$app->sessionId` in `$_SESSION` so each page load reuses one Warden session instead of calling `init()` again.

### Quick start

`main.php`, with the seller's application ID and public key in place of the placeholders:

```php
<?php
require_once __DIR__ . '/Warden.php';

$app = new Warden\Client(
    'YOUR_APP_ID',
    'YOUR_PUBLIC_KEY',
    '1.0',
    'https://wardenauth.dev/api/v1',
);

try {
    $app->init();
    $user = $app->license(readline('License key: '));
    echo "Welcome {$user->username}!\n";
} catch (Warden\WardenException $e) {
    echo $e->getMessage(), "\n";
}
```

This is the minimum. Add what SKILL.md asks for: fail closed on every error, `check` on a timer, and the valuable parts fetched after sign-in.

### Errors

Failures throw `Warden\WardenException`; `$e->response` holds the server's reply when it rejected the request.

### Methods

| Call | What it does |
|---|---|
| `$app->init(…)` | Start a session. Call this first. |
| `$app->login(…)` | Log in with a username and password. |
| `$app->register(…)` | Create an account by redeeming a license key. |
| `$app->license(…)` | Log in with just a license key. |
| `$app->upgrade(…)` | Redeem another key on an existing account. |
| `$app->check(…)` | Whether the session is still logged in. |
| `$app->checkBlacklist(…)` | Whether this machine's IP or HWID is blacklisted. |
| `$app->var(…)` | Read a global variable. |
| `$app->getVar(…)` | Read one of the user's variables. |
| `$app->setVar(…)` | Write one of the user's variables. |
| `$app->file(…)` | Download a file into memory. |
| `$app->webhook(…)` | Call one of your webhooks through the server. |
| `$app->log(…)` | Send a log line to your dashboard. |
| `$app->ban(…)` | Ban the current user (e.g. after detecting a debugger). |
| `$app->tamper(…)` | Report a debugger, cracking tool, hook or modified client; follow the action Warden returns. |
| `$app->fetchOnline(…)` | Usernames with a logged-in session. |
| `$app->fetchStats(…)` | User, online and key counts. |
| `$app->chatGet(…)` | The last 50 messages in a channel. |
| `$app->chatSend(…)` | Post to a channel. |
| `$app->logout(…)` | End the session. |

`file` takes a file ID from the dashboard's Files page and `var` a variable's name from its Variables page. For any other call's exact parameters, read the SDK file's own definition before using it; don't guess.

### Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/php: edit `main.php`, then `php main.php` (needs PHP 8.1+).

## references/ruby.md


One file, standard library only. Requires Ruby 3.0+. Current version: v1.2.0.

### Install

```sh
curl -o warden_auth.rb https://wardenauth.dev/packages/ruby/1.2.0/warden_auth.rb
```

Ruby 3.0+, standard library only. The module is WardenAuth, so it won't clash with the warden Rack gem.

- Then `require_relative "warden_auth"`.

### Quick start

`main.rb`, with the seller's application ID and public key in place of the placeholders:

```ruby
require_relative "warden_auth"

app = WardenAuth::Client.new(
  app_id: "YOUR_APP_ID",
  public_key: "YOUR_PUBLIC_KEY",
  version: "1.0",
  api_url: "https://wardenauth.dev/api/v1",
)

app.init
print "License key: "
user = app.license($stdin.gets.strip)
puts "Welcome #{user.username}!"
```

This is the minimum. Add what SKILL.md asks for: fail closed on every error, `check` on a timer, and the valuable parts fetched after sign-in.

### Errors

Failures raise `WardenAuth::Error`; `e.response` holds the server's reply when it rejected the request.

### Methods

| Call | What it does |
|---|---|
| `app.init(…)` | Start a session. Call this first. |
| `app.login(…)` | Log in with a username and password. |
| `app.register(…)` | Create an account by redeeming a license key. |
| `app.license(…)` | Log in with just a license key. |
| `app.upgrade(…)` | Redeem another key on an existing account. |
| `app.check(…)` | Whether the session is still logged in. |
| `app.check_blacklist(…)` | Whether this machine's IP or HWID is blacklisted. |
| `app.var(…)` | Read a global variable. |
| `app.get_var(…)` | Read one of the user's variables. |
| `app.set_var(…)` | Write one of the user's variables. |
| `app.file(…)` | Download a file into memory. |
| `app.webhook(…)` | Call one of your webhooks through the server. |
| `app.log(…)` | Send a log line to your dashboard. |
| `app.ban(…)` | Ban the current user (e.g. after detecting a debugger). |
| `app.tamper(…)` | Report a debugger, cracking tool, hook or modified client; follow the action Warden returns. |
| `app.fetch_online(…)` | Usernames with a logged-in session. |
| `app.fetch_stats(…)` | User, online and key counts. |
| `app.chat_get(…)` | The last 50 messages in a channel. |
| `app.chat_send(…)` | Post to a channel. |
| `app.logout(…)` | End the session. |

`file` takes a file ID from the dashboard's Files page and `var` a variable's name from its Variables page. For any other call's exact parameters, read the SDK file's own definition before using it; don't guess.

### Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/ruby: edit `main.rb`, then `ruby main.rb` (needs Ruby 3.0+).

## references/perl.md


One module, core Perl only. Requires Perl 5.20+. Current version: v1.2.0.

### Install

```sh
curl -o WardenAuth.pm https://wardenauth.dev/packages/perl/1.2.0/WardenAuth.pm
cpanm CryptX IO::Socket::SSL
```

Perl 5.20+, core modules only. CryptX is optional but makes signature checks instant; IO::Socket::SSL is needed for https.

- Then `use lib '.'; use WardenAuth;`.
- Without `CryptX`, a pure-Perl verifier checks signatures, which takes about half a second per request.

### Quick start

`main.pl`, with the seller's application ID and public key in place of the placeholders:

```perl
use strict;
use warnings;
use lib '.';
use WardenAuth;

my $app = WardenAuth->new(
    app_id     => 'YOUR_APP_ID',
    public_key => 'YOUR_PUBLIC_KEY',
    version    => '1.0',
    api_url    => 'https://wardenauth.dev/api/v1',
);

$app->init;
print 'License key: ';
chomp(my $key = <STDIN>);
my $user = $app->license($key);
print "Welcome $user->{username}!\n";
```

This is the minimum. Add what SKILL.md asks for: fail closed on every error, `check` on a timer, and the valuable parts fetched after sign-in.

### Errors

Failures die with a `WardenAuth::Error` (`$@->message`, `$@->response`). Wrap calls in `eval { ... }`.

### Methods

| Call | What it does |
|---|---|
| `$app->init(…)` | Start a session. Call this first. |
| `$app->login(…)` | Log in with a username and password. |
| `$app->register(…)` | Create an account by redeeming a license key. |
| `$app->license(…)` | Log in with just a license key. |
| `$app->upgrade(…)` | Redeem another key on an existing account. |
| `$app->check(…)` | Whether the session is still logged in. |
| `$app->check_blacklist(…)` | Whether this machine's IP or HWID is blacklisted. |
| `$app->var(…)` | Read a global variable. |
| `$app->get_var(…)` | Read one of the user's variables. |
| `$app->set_var(…)` | Write one of the user's variables. |
| `$app->file(…)` | Download a file into memory. |
| `$app->webhook(…)` | Call one of your webhooks through the server. |
| `$app->log(…)` | Send a log line to your dashboard. |
| `$app->ban(…)` | Ban the current user (e.g. after detecting a debugger). |
| `$app->tamper(…)` | Report a debugger, cracking tool, hook or modified client; follow the action Warden returns. |
| `$app->fetch_online(…)` | Usernames with a logged-in session. |
| `$app->fetch_stats(…)` | User, online and key counts. |
| `$app->chat_get(…)` | The last 50 messages in a channel. |
| `$app->chat_send(…)` | Post to a channel. |
| `$app->logout(…)` | End the session. |

`file` takes a file ID from the dashboard's Files page and `var` a variable's name from its Variables page. For any other call's exact parameters, read the SDK file's own definition before using it; don't guess.

### Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/perl: edit `main.pl`, then `perl main.pl` (needs Perl 5.20+).

## references/lua.md


One file with its own crypto and JSON. Requires Lua 5.3 or 5.4. Current version: v1.2.0.

### Install

```sh
curl -o warden.lua https://wardenauth.dev/packages/lua/1.2.0/warden.lua
```

Lua 5.3 or 5.4, no rocks needed. Uses LuaSocket if installed, otherwise the curl command; hosts with their own HTTP can pass an http function.

- Then `local warden = require("warden")`. SHA-2, Ed25519 and JSON are built in.
- Game engines and mod frameworks: pass `http = function(url, body, headers) return status, headers, body end` to `warden.new`.

### Quick start

`main.lua`, with the seller's application ID and public key in place of the placeholders:

```lua
local warden = require("warden")

local app = warden.new{
  app_id = "YOUR_APP_ID",
  public_key = "YOUR_PUBLIC_KEY",
  version = "1.0",
  api_url = "https://wardenauth.dev/api/v1",
}

app:init()
io.write("License key: ")
local user = app:license(io.read("l"))
print("Welcome " .. user.username .. "!")
```

This is the minimum. Add what SKILL.md asks for: fail closed on every error, `check` on a timer, and the valuable parts fetched after sign-in.

### Errors

Failures raise a `warden.Error` table (`tostring(err)` gives the message, `err.response` the server's reply). Call through `pcall`.

### Methods

| Call | What it does |
|---|---|
| `app:init(…)` | Start a session. Call this first. |
| `app:login(…)` | Log in with a username and password. |
| `app:register(…)` | Create an account by redeeming a license key. |
| `app:license(…)` | Log in with just a license key. |
| `app:upgrade(…)` | Redeem another key on an existing account. |
| `app:check(…)` | Whether the session is still logged in. |
| `app:check_blacklist(…)` | Whether this machine's IP or HWID is blacklisted. |
| `app:var(…)` | Read a global variable. |
| `app:get_var(…)` | Read one of the user's variables. |
| `app:set_var(…)` | Write one of the user's variables. |
| `app:file(…)` | Download a file into memory. |
| `app:webhook(…)` | Call one of your webhooks through the server. |
| `app:log(…)` | Send a log line to your dashboard. |
| `app:ban(…)` | Ban the current user (e.g. after detecting a debugger). |
| `app:tamper(…)` | Report a debugger, cracking tool, hook or modified client; follow the action Warden returns. |
| `app:fetch_online(…)` | Usernames with a logged-in session. |
| `app:fetch_stats(…)` | User, online and key counts. |
| `app:chat_get(…)` | The last 50 messages in a channel. |
| `app:chat_send(…)` | Post to a channel. |
| `app:logout(…)` | End the session. |

`file` takes a file ID from the dashboard's Files page and `var` a variable's name from its Variables page. For any other call's exact parameters, read the SDK file's own definition before using it; don't guess.

### Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/lua: edit `main.lua`, then `lua main.lua` (needs Lua 5.3+ and curl (or LuaSocket)).

## references/javascript.md


An npm package for Node and browsers, types included. Requires Node 20+ or any modern browser. Current version: warden-auth 1.2.0.

### Install

```sh
npm install https://wardenauth.dev/packages/npm/warden-auth-1.2.0.tgz
```

Node 20+ or any modern browser. No other dependencies.

- Then `import { Warden } from "warden-auth"`.
- For a plain web page with no bundler, import the ES module straight from your Warden site instead (see the TypeScript and React pages for bundlers).
- In browsers the HWID is a random ID kept in `localStorage`, so HWID locking is per browser profile rather than per machine.

### Quick start

`main.js`, with the seller's application ID and public key in place of the placeholders:

```javascript
import { Warden } from "warden-auth"

const app = new Warden({
  appId: "YOUR_APP_ID",
  publicKey: "YOUR_PUBLIC_KEY",
  version: "1.0",
  apiUrl: "https://wardenauth.dev/api/v1",
})

await app.init()
const user = await app.license(key)
console.log(`Welcome ${user.username}!`)
```

This is the minimum. Add what SKILL.md asks for: fail closed on every error, `check` on a timer, and the valuable parts fetched after sign-in.

### Errors

Failures throw `WardenError`; `e.response` holds the server's reply when it rejected the request. `check()` and `checkBlacklist()` return booleans instead.

### Methods

| Call | What it does |
|---|---|
| `await app.init(…)` | Start a session. Call this first. |
| `await app.login(…)` | Log in with a username and password. |
| `await app.register(…)` | Create an account by redeeming a license key. |
| `await app.license(…)` | Log in with just a license key. |
| `await app.upgrade(…)` | Redeem another key on an existing account. |
| `await app.check(…)` | Whether the session is still logged in. |
| `await app.checkBlacklist(…)` | Whether this machine's IP or HWID is blacklisted. |
| `await app.var(…)` | Read a global variable. |
| `await app.getVar(…)` | Read one of the user's variables. |
| `await app.setVar(…)` | Write one of the user's variables. |
| `await app.file(…)` | Download a file into memory. |
| `await app.webhook(…)` | Call one of your webhooks through the server. |
| `await app.log(…)` | Send a log line to your dashboard. |
| `await app.ban(…)` | Ban the current user (e.g. after detecting a debugger). |
| `await app.tamper(…)` | Report a debugger, cracking tool, hook or modified client; follow the action Warden returns. |
| `await app.fetchOnline(…)` | Usernames with a logged-in session. |
| `await app.fetchStats(…)` | User, online and key counts. |
| `await app.chatGet(…)` | The last 50 messages in a channel. |
| `await app.chatSend(…)` | Post to a channel. |
| `await app.logout(…)` | End the session. |

`file` takes a file ID from the dashboard's Files page and `var` a variable's name from its Variables page. For any other call's exact parameters, read the SDK file's own definition before using it; don't guess.

### Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/javascript: edit `main.js`, then `node main.js` (needs Node 20+).

## references/typescript.md


The JavaScript package, with types built in. Requires Node 20+. Current version: warden-auth 1.2.0.

### Install

```sh
npm install https://wardenauth.dev/packages/npm/warden-auth-1.2.0.tgz
```

Same package as JavaScript. Types are included, no @types package needed.

- `User`, `AppInfo`, `Subscription` and `ChatMessage` types are exported.

### Quick start

`main.ts`, with the seller's application ID and public key in place of the placeholders:

```typescript
import { Warden, WardenError, type User } from "warden-auth"

const app = new Warden({
  appId: "YOUR_APP_ID",
  publicKey: "YOUR_PUBLIC_KEY",
  version: "1.0",
  apiUrl: "https://wardenauth.dev/api/v1",
})

await app.init()
const user: User = await app.license(key)
console.log(`Welcome ${user.username}!`)
```

This is the minimum. Add what SKILL.md asks for: fail closed on every error, `check` on a timer, and the valuable parts fetched after sign-in.

### Errors

Failures throw `WardenError`; `e.response` holds the server's reply when it rejected the request.

### Methods

| Call | What it does |
|---|---|
| `await app.init(…)` | Start a session. Call this first. |
| `await app.login(…)` | Log in with a username and password. |
| `await app.register(…)` | Create an account by redeeming a license key. |
| `await app.license(…)` | Log in with just a license key. |
| `await app.upgrade(…)` | Redeem another key on an existing account. |
| `await app.check(…)` | Whether the session is still logged in. |
| `await app.checkBlacklist(…)` | Whether this machine's IP or HWID is blacklisted. |
| `await app.var(…)` | Read a global variable. |
| `await app.getVar(…)` | Read one of the user's variables. |
| `await app.setVar(…)` | Write one of the user's variables. |
| `await app.file(…)` | Download a file into memory. |
| `await app.webhook(…)` | Call one of your webhooks through the server. |
| `await app.log(…)` | Send a log line to your dashboard. |
| `await app.ban(…)` | Ban the current user (e.g. after detecting a debugger). |
| `await app.tamper(…)` | Report a debugger, cracking tool, hook or modified client; follow the action Warden returns. |
| `await app.fetchOnline(…)` | Usernames with a logged-in session. |
| `await app.fetchStats(…)` | User, online and key counts. |
| `await app.chatGet(…)` | The last 50 messages in a channel. |
| `await app.chatSend(…)` | Post to a channel. |
| `await app.logout(…)` | End the session. |

`file` takes a file ID from the dashboard's Files page and `var` a variable's name from its Variables page. For any other call's exact parameters, read the SDK file's own definition before using it; don't guess.

### Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/typescript: edit `main.ts`, then `npm install && npm start` (needs Node 20+).

## references/react.md


The JavaScript package in a React app. Requires Node 20+ (any bundler, e.g. Vite). Current version: warden-auth 1.2.0.

### Install

```sh
npm install https://wardenauth.dev/packages/npm/warden-auth-1.2.0.tgz
```

In the browser the HWID is a random ID kept in localStorage, so locking is per browser profile.

- Create one `Warden` instance outside your components and call `init()` once, as in the snippet.

### Quick start

`App.jsx`, with the seller's application ID and public key in place of the placeholders:

```jsx
import { useRef, useState } from "react"
import { Warden } from "warden-auth"

const app = new Warden({
  appId: "YOUR_APP_ID",
  publicKey: "YOUR_PUBLIC_KEY",
  version: "1.0",
  apiUrl: "https://wardenauth.dev/api/v1",
})

export default function App() {
  const ready = useRef(app.init())
  const [user, setUser] = useState(null)

  async function signIn(key) {
    await ready.current
    setUser(await app.license(key))
  }
  // …render a license key form that calls signIn(key)
}
```

This is the minimum. Add what SKILL.md asks for: fail closed on every error, `check` on a timer, and the valuable parts fetched after sign-in.

### Errors

Failures throw `WardenError`; `e.response` holds the server's reply when it rejected the request.

### Methods

| Call | What it does |
|---|---|
| `await app.init(…)` | Start a session. Call this first. |
| `await app.login(…)` | Log in with a username and password. |
| `await app.register(…)` | Create an account by redeeming a license key. |
| `await app.license(…)` | Log in with just a license key. |
| `await app.upgrade(…)` | Redeem another key on an existing account. |
| `await app.check(…)` | Whether the session is still logged in. |
| `await app.checkBlacklist(…)` | Whether this machine's IP or HWID is blacklisted. |
| `await app.var(…)` | Read a global variable. |
| `await app.getVar(…)` | Read one of the user's variables. |
| `await app.setVar(…)` | Write one of the user's variables. |
| `await app.file(…)` | Download a file into memory. |
| `await app.webhook(…)` | Call one of your webhooks through the server. |
| `await app.log(…)` | Send a log line to your dashboard. |
| `await app.ban(…)` | Ban the current user (e.g. after detecting a debugger). |
| `await app.tamper(…)` | Report a debugger, cracking tool, hook or modified client; follow the action Warden returns. |
| `await app.fetchOnline(…)` | Usernames with a logged-in session. |
| `await app.fetchStats(…)` | User, online and key counts. |
| `await app.chatGet(…)` | The last 50 messages in a channel. |
| `await app.chatSend(…)` | Post to a channel. |
| `await app.logout(…)` | End the session. |

`file` takes a file ID from the dashboard's Files page and `var` a variable's name from its Variables page. For any other call's exact parameters, read the SDK file's own definition before using it; don't guess.

### Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/react: edit `src/App.jsx`, then `npm install && npm run dev` (needs Node 20+ (Vite)).

## references/vue.md


The JavaScript package in a Vue app. Requires Node 20+ (any bundler, e.g. Vite). Current version: warden-auth 1.2.0.

### Install

```sh
npm install https://wardenauth.dev/packages/npm/warden-auth-1.2.0.tgz
```

In the browser the HWID is a random ID kept in localStorage, so locking is per browser profile.

- Create one `Warden` instance at module level and call `init()` once, as in the snippet.

### Quick start

`App.vue`, with the seller's application ID and public key in place of the placeholders:

```vue
<script setup>
import { ref } from "vue"
import { Warden } from "warden-auth"

const app = new Warden({
  appId: "YOUR_APP_ID",
  publicKey: "YOUR_PUBLIC_KEY",
  version: "1.0",
  apiUrl: "https://wardenauth.dev/api/v1",
})
const ready = app.init()
const user = ref(null)

async function signIn(key) {
  await ready
  user.value = await app.license(key)
}
</script>
```

This is the minimum. Add what SKILL.md asks for: fail closed on every error, `check` on a timer, and the valuable parts fetched after sign-in.

### Errors

Failures throw `WardenError`; `e.response` holds the server's reply when it rejected the request.

### Methods

| Call | What it does |
|---|---|
| `await app.init(…)` | Start a session. Call this first. |
| `await app.login(…)` | Log in with a username and password. |
| `await app.register(…)` | Create an account by redeeming a license key. |
| `await app.license(…)` | Log in with just a license key. |
| `await app.upgrade(…)` | Redeem another key on an existing account. |
| `await app.check(…)` | Whether the session is still logged in. |
| `await app.checkBlacklist(…)` | Whether this machine's IP or HWID is blacklisted. |
| `await app.var(…)` | Read a global variable. |
| `await app.getVar(…)` | Read one of the user's variables. |
| `await app.setVar(…)` | Write one of the user's variables. |
| `await app.file(…)` | Download a file into memory. |
| `await app.webhook(…)` | Call one of your webhooks through the server. |
| `await app.log(…)` | Send a log line to your dashboard. |
| `await app.ban(…)` | Ban the current user (e.g. after detecting a debugger). |
| `await app.tamper(…)` | Report a debugger, cracking tool, hook or modified client; follow the action Warden returns. |
| `await app.fetchOnline(…)` | Usernames with a logged-in session. |
| `await app.fetchStats(…)` | User, online and key counts. |
| `await app.chatGet(…)` | The last 50 messages in a channel. |
| `await app.chatSend(…)` | Post to a channel. |
| `await app.logout(…)` | End the session. |

`file` takes a file ID from the dashboard's Files page and `var` a variable's name from its Variables page. For any other call's exact parameters, read the SDK file's own definition before using it; don't guess.

### Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/vue: edit `src/App.vue`, then `npm install && npm run dev` (needs Node 20+ (Vite)).

## references/cpp.md


A single header; no dependencies on Windows. Requires Any C++17 compiler. Current version: v1.2.0.

### Install

```sh
curl -o warden.hpp https://wardenauth.dev/packages/cpp/1.2.0/warden.hpp
```

One header, C++17. No dependencies on Windows (Visual Studio links the system libraries itself; MinGW: -lwinhttp -lbcrypt). Linux/macOS: -lcurl.

- Then `#include "warden.hpp"`. On Windows it uses WinHTTP and the system random number generator; signature checks, SHA-2 and JSON are built in.
- With MinGW, link statically (`-static`) so the program doesn't pick up another MinGW's runtime DLLs.

### Quick start

`main.cpp`, with the seller's application ID and public key in place of the placeholders:

```cpp
#include <iostream>
#include "warden.hpp"

int main() {
    warden::Client app(
        "YOUR_APP_ID",
        "YOUR_PUBLIC_KEY",
        "1.0",
        "https://wardenauth.dev/api/v1");

    if (!app.init().success) return 1;

    std::string key;
    std::cout << "License key: ";
    std::getline(std::cin, key);
    auto res = app.license(key);
    if (!res.success) return 1;
    std::cout << "Welcome " << app.user.username << "\n";
}
```

This is the minimum. Add what SKILL.md asks for: fail closed on every error, `check` on a timer, and the valuable parts fetched after sign-in.

### Errors

No exceptions: calls return a `warden::Response` (`success`, `message`, `data`), and `app.last_error` holds the latest failure. Lookups such as `var()` and `file()` return `std::optional`.

### Methods

| Call | What it does |
|---|---|
| `app.init(…)` | Start a session. Call this first. |
| `app.login(…)` | Log in with a username and password. |
| `app.register_user(…)` | Create an account by redeeming a license key. |
| `app.license(…)` | Log in with just a license key. |
| `app.upgrade(…)` | Redeem another key on an existing account. |
| `app.check(…)` | Whether the session is still logged in. |
| `app.check_blacklist(…)` | Whether this machine's IP or HWID is blacklisted. |
| `app.var(…)` | Read a global variable. |
| `app.get_var(…)` | Read one of the user's variables. |
| `app.set_var(…)` | Write one of the user's variables. |
| `app.file(…)` | Download a file into memory. |
| `app.webhook(…)` | Call one of your webhooks through the server. |
| `app.log(…)` | Send a log line to your dashboard. |
| `app.ban(…)` | Ban the current user (e.g. after detecting a debugger). |
| `app.tamper(…)` | Report a debugger, cracking tool, hook or modified client; follow the action Warden returns. |
| `app.fetch_online(…)` | Usernames with a logged-in session. |
| `app.fetch_stats(…)` | User, online and key counts. |
| `app.chat_get(…)` | The last 50 messages in a channel. |
| `app.chat_send(…)` | Post to a channel. |
| `app.logout(…)` | End the session. |

`file` takes a file ID from the dashboard's Files page and `var` a variable's name from its Variables page. For any other call's exact parameters, read the SDK file's own definition before using it; don't guess.

### Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/cpp: edit `main.cpp`, then `cl /std:c++17 /EHsc main.cpp  (or g++, CMake)` (needs Any C++17 compiler).

## references/client-api.md


What each SDK call does on the server. **Don't call these endpoints directly**: use the SDK, which signs nothing secret but verifies every response (Ed25519 signature over `timestamp + "." + body`, a timestamp within 5 minutes, and the nonce it sent). This table is for understanding behaviour and errors.

`session` = needs a session from `init`; `login` = the session must also be signed in.

| Call | Parameters | Needs | Returns | What it does |
|---|---|---|---|---|
| `init` | ver, hash?, hwid? |  | sessionid, appinfo | Start a session. Checks version, file hash, pause state and blacklist. |
| `login` | username, pass, hwid | session | info | Authenticate with a username and password. Binds the HWID on first login. |
| `register` | username, pass, key, hwid, email? | session | info | Create an account by redeeming a license key, then log in. |
| `license` | key, hwid | session | info | Key-only login. The first use registers a user named after the key and locks the key to that machine's HWID. |
| `upgrade` | username, key | session |  | Redeem another key on an existing account to add or extend subscriptions. |
| `check` | — | session |  | Returns success if the session is still authenticated. |
| `checkblacklist` | hwid? |  |  | success = true if the caller's IP or HWID is blacklisted. |
| `var` | varid | session | value | Fetch a global variable. Variables can require a logged-in session. |
| `getvar` | var | login | response | Read a per-user variable. |
| `setvar` | var, data | login |  | Write a per-user variable, unless the seller marked it read-only. |
| `file` | fileid, meta? | session | name, size, sha256, version, release, notes, cachekey, contents (base64) | url | Download a file into memory. Files over 10 MB return a 60-second signed URL. meta=1 returns the details only. The sha256 is in the signed response. |
| `ticket` | fileid? | login | ticket, expires | A one-time launch ticket: valid for 2 minutes, once, on this machine. Pass it to a program you start. |
| `redeem` | ticket, hwid | session | info | Log this session in with a launch ticket. Lets a program refuse to run unless a signed-in loader started it. |
| `webhook` | webid, params?, body?, conttype? | session | response | Proxy a request to a seller-configured URL. The client can append a path or query. |
| `log` | message, pcuser? | session |  | Send a log line to the dashboard. |
| `ban` | reason? | login |  | Ban the current user and blacklist their HWID and IP, e.g. after detecting a debugger. |
| `tamper` | kind, detail?, hwid | session | action, message | Report tampering: kind is debugger, tool, hook or modified. Warden counts strikes per PC and account and answers continue, refuse or banned, following the app's tamper setting (Loader page). |
| `fetchonline` | — | session | users[] | List usernames with an authenticated session. |
| `fetchstats` | — | session | appinfo | User, online and key counts plus the current version. |
| `chatget` | channel | login | messages[] | The last 50 messages in a channel. |
| `chatsend` | channel, message | login |  | Post to a channel, subject to its slow mode. |
| `logout` | — | session |  | End the session. |

Variables, webhooks, chat and files need the app owner to be on the Developer plan or higher.

## references/seller-api.md


For the seller's **own server only** (a Discord bot, a storefront, a backend). It needs the seller key, which can create and delete keys: read it from an environment variable, never ship it in a program customers run, never commit it, and never put it in browser code. The Seller API comes with the Seller plan.

Send `Authorization: Bearer <seller key>` to `GET|POST https://wardenauth.dev/api/seller` with a `type`:

```sh
curl -X POST https://wardenauth.dev/api/seller \
  -H "Authorization: Bearer $WARDEN_SELLER_KEY" \
  -d type=info -d key="$LICENSE_KEY"
```

| type | Parameters | What it does |
|---|---|---|
| `add` | amount, level, expiry (days), mask?, note? | Generate license keys |
| `verify / info` | key | Check a key's status and who used it |
| `del / ban / unban` | key, reason?, userToo? | Manage a single key. Deleting a key a reseller bought needs a reason, which the reseller sees. |
| `fetchallkeys / fetchallusers` | — | Export keys or users |
| `deluser / banuser / unbanuser` | user, reason? | Manage a user |
| `resetuser` | user | Reset a user's HWID (and their keys) |
| `resetkey` | key | Unlock a key from its machine |
| `extend` | user, sub, expiry (days) | Add time to a subscription |
| `extendall` | expiry (days) | Add time to every user |
| `setvar / setuservar` | var, data, user?, authed?, readonly? | Write global or per-user variables |
| `fetchsubs` | — | List subscriptions |
| `blacklist` | blacktype (ip|hwid), data, reason? | Add a blacklist entry |
| `stats` | — | User, online and key counts |
| `pause / unpause` | — | Toggle the application |

If a seller key ever leaks: **Settings → Rotate seller key** in the dashboard, then update the servers that use it.
