# Warden Seller API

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
