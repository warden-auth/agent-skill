# Warden SDK: Perl

One module, core Perl only. Requires Perl 5.20+. Current version: v1.2.0.

## Install

```sh
curl -o WardenAuth.pm https://wardenauth.dev/packages/perl/1.2.0/WardenAuth.pm
cpanm CryptX IO::Socket::SSL
```

Perl 5.20+, core modules only. CryptX is optional but makes signature checks instant; IO::Socket::SSL is needed for https.

- Then `use lib '.'; use WardenAuth;`.
- Without `CryptX`, a pure-Perl verifier checks signatures, which takes about half a second per request.

## Quick start

`main.pl`, with the seller's application ID and public key in place of the placeholders:

```perl
use strict;
use warnings;
use lib '.';
use WardenAuth;

my $app = WardenAuth->new(
    app_id     => 'YOUR_APP_ID',
    public_key => 'YOUR_PUBLIC_KEY',
    version    => '1.0',
    api_url    => 'https://wardenauth.dev/api/v1',
);

$app->init;
print 'License key: ';
chomp(my $key = <STDIN>);
my $user = $app->license($key);
print "Welcome $user->{username}!\n";
```

This is the minimum. Add what SKILL.md asks for: fail closed on every error, `check` on a timer, and the valuable parts fetched after sign-in.

## Errors

Failures die with a `WardenAuth::Error` (`$@->message`, `$@->response`). Wrap calls in `eval { ... }`.

## Methods

| Call | What it does |
|---|---|
| `$app->init(…)` | Start a session. Call this first. |
| `$app->login(…)` | Log in with a username and password. |
| `$app->register(…)` | Create an account by redeeming a license key. |
| `$app->license(…)` | Log in with just a license key. |
| `$app->upgrade(…)` | Redeem another key on an existing account. |
| `$app->check(…)` | Whether the session is still logged in. |
| `$app->check_blacklist(…)` | Whether this machine's IP or HWID is blacklisted. |
| `$app->var(…)` | Read a global variable. |
| `$app->get_var(…)` | Read one of the user's variables. |
| `$app->set_var(…)` | Write one of the user's variables. |
| `$app->file(…)` | Download a file into memory. |
| `$app->webhook(…)` | Call one of your webhooks through the server. |
| `$app->log(…)` | Send a log line to your dashboard. |
| `$app->ban(…)` | Ban the current user (e.g. after detecting a debugger). |
| `$app->tamper(…)` | Report a debugger, cracking tool, hook or modified client; follow the action Warden returns. |
| `$app->fetch_online(…)` | Usernames with a logged-in session. |
| `$app->fetch_stats(…)` | User, online and key counts. |
| `$app->chat_get(…)` | The last 50 messages in a channel. |
| `$app->chat_send(…)` | Post to a channel. |
| `$app->logout(…)` | End the session. |

`file` takes a file ID from the dashboard's Files page and `var` a variable's name from its Variables page. For any other call's exact parameters, read the SDK file's own definition before using it; don't guess.

## Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/perl: edit `main.pl`, then `perl main.pl` (needs Perl 5.20+).
