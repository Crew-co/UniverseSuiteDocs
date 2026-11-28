![Nexus](https://raw.githubusercontent.com/Crew-co/UniverseSuiteDocs/main/docs/branding/banners/nexus.png)

Connect UniverseSuite servers behind Velocity: signed Redis messaging, server presence, safe player-data handoff between servers, network /msg, staff and global chat, broadcasts and alert relay.

> **Part of [UniverseSuite](https://crew-co.github.io/UniverseSuiteDocs).** Needs [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/) (free). Install only the plugins you want — they connect automatically.

## Features

- **Safe handoff** — When a player switches servers, their data is saved before the next server loads it — no rollbacks or dupes.
- **Signed messaging** — Redis pub/sub with HMAC signatures, so nothing else on Redis can impersonate your servers.
- **Network chat** — `/msg` and `/r` across servers, staff chat `/sc`, optional global chat.
- **Presence** — `/nexus players` and `/find` show who's online where.

## Requirements

- Paper 1.16.5 through 26.x (Paper), 1.19.4+ (Folia)
- Java 8+ (whatever your server version needs)
- [UniverseCore](https://crew-co.github.io/UniverseSuiteDocs/UniverseCore/)

## Quick start

1. Point every server's UniverseCore at the same MySQL/MariaDB/Postgres database.
2. Run Redis, install Nexus on every backend with a unique `server-id`, and NexusVelocity on the proxy.
3. Set the same `secret` everywhere.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/nexus` (/network) | Network tools | `nexus.admin` |
| `/msg` (/tell, /w, /whisper, /m, /pm) | Private message anyone on the network | `nexus.msg` |
| `/reply` (/r) | Reply to your last private message | `nexus.msg` |
| `/staffchat` (/sc) | Talk to staff on every server | `nexus.staffchat` |

Every subcommand, permission and config option is in the **[full guide](https://crew-co.github.io/UniverseSuiteDocs/Nexus/)**.

## Links

- [Guide](https://crew-co.github.io/UniverseSuiteDocs/Nexus/) · [All UniverseSuite plugins](https://crew-co.github.io/UniverseSuiteDocs) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues)

Free to use on any server. All rights reserved — see the [licence](https://github.com/Crew-co/UniverseSuiteDocs/blob/main/LICENSE).
