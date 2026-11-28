# Running a Network

UniverseSuite runs on several servers behind a **Velocity** proxy using **Nexus**.

## 1. Shared database
Point every server's `plugins/UniverseCore/config.yml` at the **same** MySQL, MariaDB or PostgreSQL database. Balances, businesses, kingdoms, guilds, quests and skills are then shared across the network.

## 2. Redis + Nexus
1. Run a Redis server reachable from every backend and the proxy.
2. Install **Nexus** on every backend. In `plugins/Nexus/config.yml` give each one a unique `server-id` that **matches its name in `velocity.toml`**, and fill in `redis:`.
3. Install **NexusVelocity** on the proxy and fill in `plugins/nexusvelocity/nexus.properties` (same Redis).
4. Set the **same `secret`** in every backend's Nexus config and in `nexus.properties`. Messages are signed with it, so nothing else on Redis can move players or fake messages.

You now have network-wide `/msg` and `/r`, staff chat (`/sc`), optional global chat, `/nexus players`, `/find` and `/glist`.

## 3. Safe player data
When a player switches servers, the old server finishes saving their skills, quests and anything else registered with Nexus **before** releasing them; the new server waits for that release before loading. A crashed server counts as released after `session-stale-seconds`.

## 4. Markets on a network
- **Exchange and stocks:** their order books run in memory on **one** server. Set `exchange.host-server` (MarketForge) and `stocks.host-server` (Enterprise) to that server's `server-id`. Players on other servers are told where to trade.
- **Auction house, collection box, balances:** work on every server.
- **Server market** (if enabled): per server by default; `network.shared-stock: true` shares one market across the network.

## 5. Multiverse realities
Each server lists the realities it hosts (whole server or specific worlds). `/reality travel <id>` teleports locally or sends the player through Velocity. Inventory, ender chest, XP, vitals and money can each be shared, per reality or per group — see the [Multiverse](Multiverse.md) page.

## Checklist
- [ ] Same database on every server
- [ ] Unique `server-id` per backend, matching `velocity.toml`
- [ ] Same Redis and same `secret` everywhere
- [ ] `exchange.host-server` / `stocks.host-server` set to one server
- [ ] All UniverseSuite jars on the same release
