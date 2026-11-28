# Troubleshooting

**A module says "failed" in `/universe modules`.** The reason is shown next to it. Common ones:
- *required module(s) not enabled* — install the plugin it needs (e.g. MarketForge for Enterprise).
- *needs UniverseCore with API 1.1 or newer* — update `UniverseCore.jar` to the same release as your modules.
- *config.yml has errors* — the console lists each bad setting with its path. Fix them and restart (or `/<plugin> reload`).

**Players can't use a command ("You don't have permission").** Check the plugin's page for the permission. Everything players normally need is granted by default; if you use a permissions plugin with negated defaults, grant them explicitly.

**The sidebar doesn't show.** It's Paper-only (Folia has no scoreboard API). Check `scoreboard.enabled` in UniverseCore's config, and that the player hasn't turned it off with `/sidebar`.

**"The exchange runs on the … server".** On a network, the exchange and stock market run on one server (`exchange.host-server` / `stocks.host-server`). Trade there, or clear the setting on a single server.

**Items from the exchange or auction house didn't arrive.** They're in the collection box: `/ex collect` or `/ah collect`. Items are delivered automatically when the player is online and has room; overflow drops at their feet.

**A dungeon or instance is stuck.** `/wf instances` lists active instances with their owner and age; `/wf release <id>` frees one. Instances older than `instance-grid.max-age-minutes` are released automatically.

**Database errors on startup with MySQL.** Check host, port, name, user and password in UniverseCore's config and that the database exists. `/universe health` shows ping, pool usage and queue sizes.

**Reporting a bug.** Open an issue at https://github.com/Crew-co/UniverseSuiteDocs/issues with your server software and version, the list of UniverseSuite plugins and versions, the full error from the console, and the steps to reproduce it.
