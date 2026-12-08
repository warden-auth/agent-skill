# Warden Client API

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
