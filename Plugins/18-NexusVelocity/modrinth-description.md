![NexusVelocity](https://raw.githubusercontent.com/Crew-co/UniverseSuiteDocs/main/docs/branding/banners/nexusvelocity.png)

The Velocity proxy side of Nexus: moves players between servers on request, network-wide /glist and /find, signed with the same secret as your backends.

## Features

- **Server sends** — Backends ask the proxy to move players (Multiverse travel, dungeons, `/nexus send`).
- **Network commands** — `/glist` and `/find`.
- **Signed** — Verifies the HMAC secret shared with Nexus.

## Requirements

- Velocity 3.3+
- Redis
- Nexus on your backend servers

## Quick start

1. Put `NexusVelocity.jar` in the proxy's `plugins/` and start it once.
2. Fill in Redis and `secret` in `plugins/nexusvelocity/nexus.properties`.

## Links

- [Guide](https://crew-co.github.io/UniverseSuiteDocs/NexusVelocity/) · [All UniverseSuite plugins](https://crew-co.github.io/UniverseSuiteDocs) · [Report a bug](https://github.com/Crew-co/UniverseSuiteDocs/issues)

Free to use on any server. All rights reserved — see the [licence](https://github.com/Crew-co/UniverseSuiteDocs/blob/main/LICENSE).
