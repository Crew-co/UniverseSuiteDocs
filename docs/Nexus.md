![Nexus](branding/banners/nexus.png)

# Nexus

> Connect UniverseSuite servers behind Velocity: signed Redis messaging, server presence, safe player-data handoff between servers, network /msg, staff and global chat, broadcasts and alert relay.

## Features

- **Safe handoff.** When a player switches servers, their data is saved before the next server loads it — no rollbacks or dupes.
- **Signed messaging.** Redis pub/sub with HMAC signatures, so nothing else on Redis can impersonate your servers.
- **Network chat.** `/msg` and `/r` across servers, staff chat `/sc`, optional global chat.
- **Presence.** `/nexus players` and `/find` show who's online where.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)

## Getting started

1. Point every server's UniverseCore at the same MySQL/MariaDB/Postgres database.
2. Run Redis, install Nexus on every backend with a unique `server-id`, and NexusVelocity on the proxy.
3. Set the same `secret` everywhere.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/nexus` (/network) | Network tools | `nexus.admin` |
| `/nexus status` | Redis, signing and message health | `nexus.admin` |
| `/nexus players` | Everyone online across the network | `nexus.admin` |
| `/nexus find <player>` | Which server a player is on | `nexus.admin` |
| `/nexus send <player> <server>` | Send a player to another server | `nexus.admin` |
| `/nexus broadcast <message>` | Message every server | `nexus.admin` |
| `/msg` (/tell, /w, /whisper, /m, /pm) | Private message anyone on the network | `nexus.msg` |
| `/reply` (/r) | Reply to your last private message | `nexus.msg` |
| `/staffchat` (/sc) | Talk to staff on every server | `nexus.staffchat` |

## Permissions

| Permission | Default | Grants |
|---|---|---|
| `nexus.admin` | op | /nexus network tools |
| `nexus.msg` | everyone | Private messages across the network |
| `nexus.staffchat` | op | Read and send staff chat |

## Configuration

Generated at `plugins/Nexus/config.yml` on first start. Every option is commented. Errors are listed together at startup and on reload, and a bad reload keeps the previous settings.

??? example "Default config.yml"

    ```yaml
    # Nexus — cross-server layer for a UniverseSuite network (Velocity + MariaDB/MySQL + Redis).
    #
    # Requirements:
    #  1. Every server's UniverseCore points at the SAME MySQL/MariaDB/Postgres database.
    #  2. Every server (and the Velocity proxy, with NexusVelocity) points at the same Redis.
    #  3. server-id is unique per server and matches the server name in velocity.toml.
    debug: false

    server-id: change-me
    tags: []            # free-form labels shown in /nexus, e.g. [survival, prime]

    redis:
      host: localhost
      port: 6379
      password: ""
      database: 0
      ssl: false

    # Shared secret (same on every server AND in NexusVelocity's nexus.properties). Messages are
    # signed with it, so someone who reaches your Redis can't fake broadcasts or move players.
    # Generate one with e.g. `openssl rand -hex 24`.
    secret: ""

    heartbeat-seconds: 5
    # A server that stops heartbeating this long is treated as crashed: its player sessions are released.
    session-stale-seconds: 30
    relay-security-alerts: true

    chat:
      global: false            # relay public chat to every server (guild/kingdom chat stays private)
      format: "<dark_gray>[<gray>{server}</gray>]</dark_gray> <white>{player}</white><gray>: {message}"

    messaging:
      enabled: true            # /msg and /r find the player on any server (nexus.msg, default for everyone)

    staff-chat:
      enabled: true            # /sc, for players with nexus.staffchat
      format: "<dark_red>[Staff]</dark_red> <gray>{server}</gray> <white>{player}</white><gray>: {message}"

    network-join-messages: false   # "X joined the network" once per login (not on server switches)
    ```

---
Part of [UniverseSuite](index.md) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues) · All rights reserved
