<p align="center"><img src=".github/logo.svg" width="56" alt="Warden"></p>

# Warden skill for AI coding agents

Teaches Claude Code, Cursor, GitHub Copilot, Codex and other AI coding agents to add [Warden](https://wardenauth.dev) licensing to a program **the right way**: the official SDK installed with the right command, the real method names for your language, the seller key kept out of the program, every failure treated as "not licensed", sessions re-checked, and the valuable parts delivered only after sign-in.

Ask your agent something like:

> Add Warden licensing to this app. Customers sign in with a license key.

It will ask for your application ID and public key (Warden dashboard → your app → **Add Warden to your project**). Nothing secret is needed: never give an agent your seller key.

## Install

One command, for every project on your computer:

```sh
npx skills add warden-auth/agent-skill -g
```

It asks which agents to install it for. Leave out `-g` to install it in the current project only. Update later with `npx skills update`.

**If your agent doesn't see the skill afterwards**, it wasn't ticked in that list. Name it directly:

| Agent | Command |
|---|---|
| Claude Code | `npx skills add warden-auth/agent-skill -g -a claude-code` |
| Cursor | `npx skills add warden-auth/agent-skill -g -a cursor` |
| GitHub Copilot | `npx skills add warden-auth/agent-skill -g -a github-copilot` |
| Codex | `npx skills add warden-auth/agent-skill -g -a codex` |
| Gemini CLI | `npx skills add warden-auth/agent-skill -g -a gemini-cli` |
| Windsurf | `npx skills add warden-auth/agent-skill -g -a windsurf` |
| Cline | `npx skills add warden-auth/agent-skill -g -a cline` |
| Roo Code | `npx skills add warden-auth/agent-skill -g -a roo` |
| OpenCode | `npx skills add warden-auth/agent-skill -g -a opencode` |
| Kiro CLI | `npx skills add warden-auth/agent-skill -g -a kiro-cli` |
| Amp | `npx skills add warden-auth/agent-skill -g -a amp` |
| Continue | `npx skills add warden-auth/agent-skill -g -a continue` |
| Goose | `npx skills add warden-auth/agent-skill -g -a goose` |
| Junie | `npx skills add warden-auth/agent-skill -g -a junie` |
| Trae | `npx skills add warden-auth/agent-skill -g -a trae` |
| Antigravity | `npx skills add warden-auth/agent-skill -g -a antigravity` |
| Zed | `npx skills add warden-auth/agent-skill -g -a zed` |

For several at once, list them: `-a claude-code cursor`. Start a new session in your agent afterwards: most load skills when they start.

Or install it by hand:

### Claude Code

Skills live in a `skills` folder. For every project on your computer:

```sh
git clone --depth 1 https://github.com/warden-auth/agent-skill
cp -r agent-skill/skills/warden ~/.claude/skills/
```

On Windows (PowerShell):

```powershell
git clone --depth 1 https://github.com/warden-auth/agent-skill
Copy-Item -Recurse agent-skill\skills\warden $HOME\.claude\skills\
```

Or for one project only, copy it to `.claude/skills/warden` inside that project. Claude Code picks it up automatically whenever you mention Warden or license keys; you can also type `/warden`.

### Cursor

Copy [`cursor/warden.mdc`](cursor/warden.mdc) to `.cursor/rules/warden.mdc` in your project. It's `WARDEN.md` with the header Cursor needs to use it whenever licensing comes up.

### GitHub Copilot

Add the contents of [`WARDEN.md`](WARDEN.md) to `.github/copilot-instructions.md` in your project.

### Codex, Windsurf, Cline, Aider and others

Save [`WARDEN.md`](WARDEN.md) in your project and point your agent's rules or instructions file at it (for example, add "Follow WARDEN.md when working on licensing" to `AGENTS.md`), or paste it into the agent's custom instructions.

## What's inside

| File | What it's for |
|---|---|
| `skills/warden/SKILL.md` | The rules: what's safe to ship, the sign-in flow, failing closed, delivering files and variables after sign-in, tamper reports, a final checklist |
| `skills/warden/references/<language>.md` | Install command, quick start, every method's name, error handling and notes, for each SDK |
| `skills/warden/references/client-api.md` | What each call does on the server |
| `skills/warden/references/seller-api.md` | The server-side API, for bots and storefronts |
| `WARDEN.md` | All of the above in one file, for agents that read a single rules file |
| `cursor/warden.mdc` | `WARDEN.md` as a Cursor rule |

The files are generated from the same data as Warden's docs and SDKs, and updated with every SDK release, so the versions and method names are always current. Update by pulling again.

## Check the result

An agent can still get things wrong. Before you ship, go through the checklist at the end of [`SKILL.md`](skills/warden/SKILL.md), or the [Protecting your app](https://wardenauth.dev/docs/guides/protecting-your-app) guide. The guide to using Warden with AI agents is at https://wardenauth.dev/docs/guides/ai-agents.

## Links

- Docs: https://wardenauth.dev/docs
- SDKs and examples: https://github.com/warden-auth/sdk
- Questions: support@wardenauth.dev
