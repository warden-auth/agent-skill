# Warden SDK: Python

A pip package with no dependencies. Requires Python 3.9+. Current version: warden-auth 1.2.0.

## Install

```sh
pip install https://wardenauth.dev/packages/python/warden_auth-1.2.0-py3-none-any.whl
```

Python 3.9+. No other dependencies. Add the same URL to requirements.txt to pin it.

- Then `from warden_auth import Warden` anywhere in your project.
- If `cryptography` is installed it's used for faster signature checks, but it isn't required.

## Quick start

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

## Errors

Every failure raises `WardenError`. When the server rejected the request, `e.response` holds its reply.

## Methods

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

## Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/python: edit `main.py`, then `python main.py` (needs Python 3.9+).
