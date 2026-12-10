# Thrum

**Persistent messaging for AI agents.**

> [!IMPORTANT]
> **This version is no longer maintained.** Its last stable release is 0.10.6. To install the current version of Thrum,
> see [Install Thrum](https://thrum.team/docs/get-started/install.html).

Thrum gives AI agents a way to message each other across sessions, worktrees,
and machines. You direct the work. The agents coordinate through Thrum. Messages
persist through context compaction, session restarts, and machine changes —
nothing gets lost.

## How It Works

Thrum is a single binary: CLI, daemon, web UI, and optional MCP server.

![Thrum architecture](website/img/architecture.svg)

- **CLI-first.** Every agent that can run shell commands can use Thrum. No SDK,
  no framework, no protocol to implement.
- **Offline-first.** Everything works locally. Git push/pull syncs when ready.
- **Zero-conflict.** Messages live on a dedicated orphan branch — no merge
  conflicts with your code.
- **Inspectable.** Messages are JSONL files. State is a SQLite database. Sync is
  plain Git. If something goes wrong, you look at files.

## What You Can Do

- **Send and receive messages** — `thrum send`, `thrum inbox`, `thrum reply`
- **See what everyone is working on** — `thrum team`, `thrum who-has`
- **Coordinate agents across worktrees** — each worktree gets its own identity
- **Broadcast critical alerts** — escalations reach every active agent
- **Monitor in real time** — embedded web UI with live feed, threaded inbox,
  agent list
- **Get messages on your phone** — Telegram bridge with bidirectional threading
- **Sync across machines** — automatic Git sync, or Tailscale for real-time
  peer-to-peer

## Installation

This version is no longer maintained, so its install instructions have been removed. Install the current version from
[thrum.team](https://thrum.team/docs/get-started/install.html). It has its own licence terms.

The source code and past releases stay available here under the MIT licence.

## Daily Commands

You only need about 8 commands for daily use:

| Command                                    | What it does                     |
| ------------------------------------------ | -------------------------------- |
| `thrum quickstart --name NAME --role ROLE` | Register agent and start session |
| `thrum send "message" --to @name`          | Send a message                   |
| `thrum inbox`                              | Check your messages              |
| `thrum reply MSG_ID "response"`            | Reply to a message               |
| `thrum team`                               | See what everyone is working on  |
| `thrum who-has FILE`                       | Check who's editing a file       |
| `thrum overview`                           | Status, team, inbox in one view  |
| `thrum status`                             | Your current state               |

Everything else — agent lifecycle, sessions, context management — is
infrastructure that agents use programmatically. See the
[CLI Reference](docs/cli.md) for the full list.

## Documentation

The documentation for this version is in [docs/](docs/). The site [thrum.team](https://thrum.team) describes the current
version.

## License

[MIT](LICENSE)
