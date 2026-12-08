# Warden SDK: Rust

One module file plus four common crates. Requires Rust 1.71+. Current version: v1.3.0.

## Install

```sh
curl -o src/warden.rs https://wardenauth.dev/packages/rust/1.3.0/warden.rs
cargo add ureq@3 serde_json ed25519-dalek@2 sha2@0.10
```

Rust 1.71+. The SDK is one module file; the cargo add line pulls in its four dependencies.

- Add `mod warden;` to `main.rs`. Rust has no Ed25519 or HTTP in its standard library, so the SDK uses `ureq`, `serde_json`, `ed25519-dalek` and `sha2`.

## Quick start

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

## Errors

Methods return `Result<_, WardenError>`; `e.message` is the reason and `e.response` the server's reply, if any.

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

https://github.com/warden-auth/sdk/tree/main/examples/rust: edit `src/main.rs`, then `cargo run` (needs Rust 1.71+).
