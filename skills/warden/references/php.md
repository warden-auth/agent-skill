# Warden SDK: PHP

One file, no required extensions. Requires PHP 8.1+. Current version: v1.2.0.

## Install

```sh
curl -o Warden.php https://wardenauth.dev/packages/php/1.2.0/Warden.php
```

PHP 8.1+, no extensions required. HTTPS API URLs need ext-openssl or ext-curl enabled.

- Signatures use `ext-sodium` when it's loaded, otherwise a built-in verifier on GMP or bcmath, so a stock PHP install works.
- On Windows, enable HTTPS by adding `extension=openssl` to `php.ini`.
- In a web app, keep `$app->sessionId` in `$_SESSION` so each page load reuses one Warden session instead of calling `init()` again.

## Quick start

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

## Errors

Failures throw `Warden\WardenException`; `$e->response` holds the server's reply when it rejected the request.

## Methods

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

## Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/php: edit `main.php`, then `php main.php` (needs PHP 8.1+).
