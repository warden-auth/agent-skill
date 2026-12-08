# Warden SDK: Java

One file, standard library only. Requires Java 17+. Current version: v1.2.0.

## Install

```sh
curl -o src/main/java/warden/Warden.java --create-dirs https://wardenauth.dev/packages/java/1.2.0/Warden.java
```

Java 17+. A single file with no dependencies: put it in your source tree as package warden.

- It uses `java.net.http` and the JDK's built-in Ed25519 verifier. Then `import warden.Warden;`.
- In Maven or Gradle projects it goes in `src/main/java/warden/`, which is where the command puts it.

## Quick start

`Main.java`, with the seller's application ID and public key in place of the placeholders:

```java
import warden.Warden;

public class Main {
    public static void main(String[] args) throws Exception {
        Warden app = new Warden(
            "YOUR_APP_ID",
            "YOUR_PUBLIC_KEY",
            "1.0",
            "https://wardenauth.dev/api/v1");

        app.init();
        String key = System.console().readLine("License key: ");
        Warden.User user = app.license(key);
        System.out.println("Welcome " + user.username() + "!");
    }
}
```

This is the minimum. Add what SKILL.md asks for: fail closed on every error, `check` on a timer, and the valuable parts fetched after sign-in.

## Errors

Failures throw `Warden.WardenException`; `e.getResponse()` holds the server's reply when it rejected the request.

## Methods

| Call | What it does |
|---|---|
| `app.init(…)` | Start a session. Call this first. |
| `app.login(…)` | Log in with a username and password. |
| `app.register(…)` | Create an account by redeeming a license key. |
| `app.license(…)` | Log in with just a license key. |
| `app.upgrade(…)` | Redeem another key on an existing account. |
| `app.check(…)` | Whether the session is still logged in. |
| `app.checkBlacklist(…)` | Whether this machine's IP or HWID is blacklisted. |
| `app.var(…)` | Read a global variable. |
| `app.getVar(…)` | Read one of the user's variables. |
| `app.setVar(…)` | Write one of the user's variables. |
| `app.file(…)` | Download a file into memory. |
| `app.webhook(…)` | Call one of your webhooks through the server. |
| `app.log(…)` | Send a log line to your dashboard. |
| `app.ban(…)` | Ban the current user (e.g. after detecting a debugger). |
| `app.tamper(…)` | Report a debugger, cracking tool, hook or modified client; follow the action Warden returns. |
| `app.fetchOnline(…)` | Usernames with a logged-in session. |
| `app.fetchStats(…)` | User, online and key counts. |
| `app.chatGet(…)` | The last 50 messages in a channel. |
| `app.chatSend(…)` | Post to a channel. |
| `app.logout(…)` | End the session. |

`file` takes a file ID from the dashboard's Files page and `var` a variable's name from its Variables page. For any other call's exact parameters, read the SDK file's own definition before using it; don't guess.

## Runnable example

https://github.com/warden-auth/sdk/tree/main/examples/java: edit `Main.java`, then `java Main.java` (needs Java 22+ (or javac with Java 17+)).
