# Getting Started

## 1. Requirements
- **Paper** 1.16.5 or newer (including 26.x), or **Folia** 1.19.4+. Java 8+ on 1.16.5, whatever Java your server version needs above that. Plain Spigot is not supported.
- **Java 21** or newer (Java 25 on 26.x)
- Nothing else: database drivers are downloaded by the server on first start.

## 2. Install
1. Download **UniverseCore** — every other plugin needs it.
2. Download the modules you want (see the table below). Some need others: for example **Enterprise** and **Kingdoms** need **MarketForge**, and **Rift** needs **WorldForge** and **MythicEncounters**.
3. Put all the jars in `plugins/` and start the server once. Each plugin writes a commented `config.yml`.
4. Run `/universe` in-game (or `/universe modules` in console). Everything should say **enabled**. If a module failed, the reason is shown right there.

> Keep every UniverseSuite jar on the same release. A module built for a newer UniverseCore refuses to start and tells you to update `UniverseCore.jar`.

## 3. Pick your modules

| You want… | Install |
|---|---|
| An economy players run themselves | UniverseCore, MarketForge |
| Player companies, wages, chest shops, a stock market | + Enterprise |
| Nations, wars and land | + Kingdoms (and GuildCore for guilds that serve kingdoms) |
| RPG progression | Ascension, Relics, QuestWeaver |
| Bosses and dungeons | MythicEncounters, WorldForge, Rift |
| A living world | LivingWorld, WorldPulse |
| Several connected servers | Nexus (+ NexusVelocity on the proxy), Multiverse |
| Moderation and automation | Sentinel, Automata |

Every example in the default configs works immediately — the example dungeon, bosses, NPCs, quests and rules are all generated for you, so you can try things before customising.

## 4. Database
SQLite is used by default and needs no setup. For a network or a big server, edit `plugins/UniverseCore/config.yml`:

```yaml
database:
  type: mysql        # mysql, mariadb or postgres
  host: localhost
  port: 3306
  name: universe
  user: universe
  password: change-me
```

All plugins share this one connection pool. Tables are created and upgraded automatically.

## 5. Configure
- Each plugin's options are in `plugins/<Plugin>/config.yml`, with comments on every setting.
- Reload with `/<plugin> reload` (for example `/wf reload`, `/season reload`). All errors are listed together, and a broken config keeps the previous settings instead of half-applying.
- Players who need permissions by default already have them. Staff permissions are listed on each plugin's page and in [Permissions](Permissions.md).

## 6. The sidebar
UniverseCore draws a per-player scoreboard from `scoreboard:` in its config, using [placeholders](Placeholders.md) from every installed plugin (`{balance}`, `{kingdom}`, `{season}`, `{temperature}`…). Players toggle it with `/sidebar`. (Paper only — Folia has no scoreboard API.)

## Next
- [Economy Guide](Economy-Guide.md) if you run MarketForge/Enterprise
- [Running a Network](Networks.md) if you have more than one server
