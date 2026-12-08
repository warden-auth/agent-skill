# Warden SDK: Lua

One file with its own crypto and JSON. Requires Lua 5.3 or 5.4. Current version: v1.2.0.

## Install

```sh
curl -o warden.lua https://wardenauth.dev/packages/lua/1.2.0/warden.lua
```

Lua 5.3 or 5.4, no rocks needed. Uses LuaSocket if installed, otherwise the curl command; hosts with their own HTTP can pass an http function.

- Then `local warden = require("warden")`. SHA-2, Ed25519 and JSON are built in.
- Game engines and mod frameworks: pass `http = function(url, body, headers) return status, headers, body end` to `warden.new`.

## Quick start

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

## Errors

Failures raise a `warden.Error` table (`tostring(err)` gives the message, `err.response` the server's reply). Call through `pcall`.

## Methods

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

## Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/lua: edit `main.lua`, then `lua main.lua` (needs Lua 5.3+ and curl (or LuaSocket)).
