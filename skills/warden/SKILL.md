---
name: warden
description: Add Warden licensing (license keys, logins, HWID lock, subscriptions, files and variables delivered after sign-in) to a program, or work on code that already uses Warden. Use when the user mentions Warden, wardenauth.dev, warden-auth, license keys or key auth for their app, or moving from KeyAuth.
---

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
