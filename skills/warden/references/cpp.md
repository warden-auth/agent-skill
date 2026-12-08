# Warden SDK: C++

A single header; no dependencies on Windows. Requires Any C++17 compiler. Current version: v1.2.0.

## Install

```sh
curl -o warden.hpp https://wardenauth.dev/packages/cpp/1.2.0/warden.hpp
```

One header, C++17. No dependencies on Windows (Visual Studio links the system libraries itself; MinGW: -lwinhttp -lbcrypt). Linux/macOS: -lcurl.

- Then `#include "warden.hpp"`. On Windows it uses WinHTTP and the system random number generator; signature checks, SHA-2 and JSON are built in.
- With MinGW, link statically (`-static`) so the program doesn't pick up another MinGW's runtime DLLs.

## Quick start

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

## Errors

No exceptions: calls return a `warden::Response` (`success`, `message`, `data`), and `app.last_error` holds the latest failure. Lookups such as `var()` and `file()` return `std::optional`.

## Methods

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

## Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/cpp: edit `main.cpp`, then `cl /std:c++17 /EHsc main.cpp  (or g++, CMake)` (needs Any C++17 compiler).
