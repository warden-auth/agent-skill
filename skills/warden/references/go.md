# Warden SDK: Go

One file, standard library only. Requires Go 1.21+. Current version: v1.4.1.

## Install

```sh
curl -o warden/warden.go --create-dirs https://wardenauth.dev/packages/go/1.4.1/warden.go
```

Go 1.21+, standard library only. Run it in your module folder, then import it as <module>/warden (the module name is in go.mod).

## Quick start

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

## Errors

Methods return an `error` (a `*warden.Error`); `warden.AsError(err)` gives its `.Message` and the server's `.Response`.

## Methods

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

## Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/go: edit `main.go`, then `go run .` (needs Go 1.21+).
