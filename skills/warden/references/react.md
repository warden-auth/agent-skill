# Warden SDK: React

The JavaScript package in a React app. Requires Node 20+ (any bundler, e.g. Vite). Current version: warden-auth 1.2.0.

## Install

```sh
npm install https://wardenauth.dev/packages/npm/warden-auth-1.2.0.tgz
```

In the browser the HWID is a random ID kept in localStorage, so locking is per browser profile.

- Create one `Warden` instance outside your components and call `init()` once, as in the snippet.

## Quick start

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

## Errors

Failures throw `WardenError`; `e.response` holds the server's reply when it rejected the request.

## Methods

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

## Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/react: edit `src/App.jsx`, then `npm install && npm run dev` (needs Node 20+ (Vite)).
