# Sonarr

[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4)](Directory.Build.props)
[![Language](https://img.shields.io/badge/C%23-.NET%2010-239120)](Sonarr.slnx)
[![Tests](https://img.shields.io/badge/tests-1%2C340%20automated-brightgreen)](tests/)
[![License: MIT](https://img.shields.io/github/license/HauLTCE/Sonarr)](LICENSE)

Sonarr is a Discord bot built for one community. It holds a conversation in a consistent personality, plays music in voice channels, tracks activity levels, and gives moderators the usual tools. It is written in C# on .NET 10.

Every single line Sonarr sends was typed out by a person ahead of time and stored in YAML files under `persona/`—roughly 3,800 authored lines. A small local embedding model converts incoming messages into vectors so "I'm knackered" finds the same authored reply as "I'm exhausted" and long-term recall matches by meaning rather than exact keywords. The model reads; it never writes. That keeps the personality from drifting, costs nothing per message, and runs comfortably on a modest four-core machine with 8 GB of RAM and no GPU.

| Capability | What it covers |
| --- | --- |
| **Chat** | Mention it and it replies in character, tracks its own mood, remembers facts about you between conversations, recalls older episodes, and adapts to how much history you share. |
| **Music** | Lavalink-backed player with queue, playlists, audio filters, now-playing, per-server stats, and recovery when dragged between voice channels mid-song. |
| **Levels** | Experience points for chatting with anti-spam cooldowns, streaks, role rewards, and leaderboards. |
| **Moderation** | Warn, mute, kick, and ban with a searchable case log, restart-safe temporary bans, bulk message purge, audit trail, permission pre-flight checks, and private moderator threads. |
| **Utility** | Reminders, birthdays, events with RSVP, scheduled messages, quote board, and milestones. |
| **Privacy** | One command shows everything stored about you, exports it, or deletes it. The bot does not log what people say—only counts, timestamps, and its own replies—enforced by a database-column test. |

Across those areas, Sonarr ships **98 slash commands** (86 distinct names) in **28 command modules**. Discord is the only user-facing entry point: there is no website or web API, enforced by an architecture test.

## Get started

You need the **.NET 10 SDK**, **Docker**, and a bot token from the [Discord Developer Portal](https://discord.com/developers/applications).

```sh
git clone https://github.com/HauLTCE/Sonarr.git
cd Sonarr

cp .env.example .env          # fill in the six required values below
docker compose up -d          # starts PostgreSQL (pgvector) and Redis on localhost only
sh scripts/fetch-model.sh     # downloads the local embedding model (~90 MB, optional)
dotnet run --project src/Sonarr.Bot
```

Six values in `.env` are required at startup (the bot validates all configuration up front rather than failing mid-run):

| Key | Purpose |
| --- | --- |
| `DISCORD_TOKEN` | Bot token from the Discord Developer Portal. |
| `PG_CONNECTION` & `POSTGRES_PASSWORD` | PostgreSQL connection string and password (keep the password identical in both). |
| `LAVALINK_PASSWORD` & `LAVALINK_URI` | Lavalink audio engine credentials and URI (validated at startup even without music). |
| `ADMIN_USER_IDS` | Comma-separated Discord user IDs allowed to change global settings. |

Notes for local development:

- Set `DISCORD_DEV_GUILD_ID` to your test server ID so slash commands register immediately instead of waiting for global propagation.
- `docker compose up -d` starts PostgreSQL and Redis only (bound to localhost) to keep first-time setup light; the full production stack with Lavalink lives in `deploy/`.
- Skipping `scripts/fetch-model.sh` still lets the bot run, falling back to exact/anticipated phrasings without semantic matching.

Run the full automated test suite (no Discord token or database required for core logic):

```sh
dotnet test
```

## What's new

- **Panacea (`sonarr health`):** A 10-check operator doctor that inspects disk space, `.env` keys, PostgreSQL, pending schema migrations, Redis, Lavalink, the persona files, the embedding model, nightly backups, and the bot's systemd unit—remediating safe failures automatically or running read-only with `--check`.
- **Five new Iris CLI verbs:** Added `logs`, `backups`, `persona`, `episodes`, and `health` alongside `stats`, `chat`, `set`, `get`, and `guilds`, plus host-install fallback paths (`/opt/sonarr/persona` and embedding model fallback).
- **Complete persona routing:** Routed the remaining orphan reply pools (topic, social, games, coverage, disruptive, user-behaviour judgement, and wrong-name intents), added families, opening insults, and tier-guarded knowledge, and closed the routing ratchet.

## Example

Run the self-healing health doctor from a dev checkout or a deployed server:

```sh
dotnet run --project src/Sonarr.Iris -- health     # development machine
sonarr health                                      # server install
sonarr health --check                              # read-only canary mode for cron
```

Panacea starts stopped containers, applies pending migrations, fetches a missing or truncated embedding model, takes a fresh verified backup dump, reclaims Docker build cache, and starts a stopped service—while deliberately refusing to:

- **Rewrite authored persona files** (a persona error is a human authoring bug).
- **Restart a crashlooping service** (it points at the journal instead of masking the crash).
- **Delete backups or logs to free disk** (it only clears rebuildable caches).
- **Guess a rejected password or credential.**

Common operator commands:

```sh
# List servers in the database
sonarr guilds

# Toggle a feature globally or set a per-server config key
sonarr set sleep false
sonarr set xp_multiplier 2 --guild 123456789012345678
sonarr get --guild 123456789012345678

# Inspect one person's recorded facts and episodes (one-shot, pipe-friendly)
sonarr chat -u someuser --days 14 --no-follow

# Validate persona YAML files before restarting the bot
sonarr persona
```

## Compatibility and advanced use

### Operator CLI reference (`sonarr` / `Sonarr.Iris`)

`sonarr` talks directly to PostgreSQL, Redis, and local files—never to Discord—so it works even while the bot is stopped. On a development machine, prefix commands with `dotnet run --project src/Sonarr.Iris --`.

Global usage: `sonarr help [VERB]`, `-h` / `--help`, `version` / `--version`, and common flag `--guild ID` (defaults to `SONARR_GUILD` in `.env`, or `0` for global). Exit codes: `0` success, `1` runtime failure, `2` invalid command line.

| Command | Flags & defaults | What it does |
| --- | --- | --- |
| `sonarr stats` | `--guild ID`, `--days N` (default `30`, max `400`) | Stored command usage, hourly activity series, and new-member growth. |
| `sonarr chat` | `-u`/`--user NAME` (handle or ID), `--guild ID`, `--days N` (`7`), `--limit N` (`50`), `--follow` (default) / `--no-follow`, `--interval N` (`3`s) | Shows one person's registers, tier, stored facts, and recorded episodes. |
| `sonarr set KEY VALUE` | `--guild ID` (`0` = global for feature toggles; required for config keys) | Sets feature toggles (`sleep`, `midday`, `lunch`, etc.) or per-server config keys. |
| `sonarr get [KEY]` | `--guild ID` | Prints all toggles/config keys with their source (server, global, default), or one key (exits `1` if unset). |
| `sonarr guilds` | *(none)* | Lists every server in `core.guild` with ID, name, join date, and member count. |
| `sonarr logs` | `--lines N` (`50`), `--errors` (warning+ scan with stacks), `--follow` (2s poll), `--dir PATH` (default `./logs`, then binary dir) | Reads the bot's rolling log files on disk. |
| `sonarr episodes` | `--guild ID`, `--days N` (`7`), `--limit N` (`50`) | Prints the bot's recent authored replies across a server, oldest first. |
| `sonarr persona` | `--dir PATH` (default `PERSONA_PATH`, then `persona/`) | Runs the bot's exact persona validator (warnings pass; errors exit `1`). |
| `sonarr backups` | `--verify` (shape-check all dumps), `--dir PATH` (default `BACKUP_PATH`, else `/root/backups/sonarr`) | Inspects nightly dumps, retention pruning, and restorability (exits `1` if missing, corrupt, or >2 days old). |
| `sonarr health` | `--check` (examine only, no remediation) | Runs Panacea's 10-check self-healing doctor across infrastructure, persona, model, backups, and service. |

### Architecture & repository layout

```text
src/Sonarr.Domain          Core domain vocabulary (users, cases, episodes)
src/Sonarr.Elaine          Chat engine — pure C# stdlib logic, no Discord/DB/network
src/Sonarr.Application     Feature logic and use cases
src/Sonarr.Infrastructure  PostgreSQL/pgvector, Redis, embedding model, Lavalink audio
src/Sonarr.Bot             Discord gateway host, slash commands, and background jobs
src/Sonarr.Iris            Operator CLI (`sonarr`) and shared logging
src/Sonarr.Migrator        One-off importer for legacy bot data
persona/                   Human-authored reply pools (YAML)
tests/                     1,340 automated tests (Application, Elaine, Iris)
deploy/                    Server setup (`install-host.sh`, `deploy.sh`, `docker-compose.yml`, `sonarr.service`, `RESTORE.md`)
scripts/                   Helper scripts (`fetch-model.sh`, `extract-chat-turns.py`, `lavalink-playback-probe.py`)
```

Architecture tests enforce one-way layer dependencies (Discord calls Application, never the reverse) and keep `Sonarr.Elaine` strictly dependency-free with warnings-as-errors enabled so the entire personality suite runs in a couple of seconds without external services.

**Note on internal names:** Users only ever see **Sonarr**. Internally, **Elaine** is the chat engine, **Iris** is the operator CLI and logging layer, and **Panacea** is the health doctor behind `sonarr health`.

## Keep the next update rolling

If `Sonarr` inspired your own bot architecture or you want to help keep the next update rolling, you can support the project here:

[https://paypal.me/HauLTCE](https://paypal.me/HauLTCE)

## License

Recommended GitHub license: **[MIT License](LICENSE)** — free to use, modify, and integrate in personal or community projects.
