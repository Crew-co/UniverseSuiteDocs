# For Developers

UniverseSuite itself is closed source, but the **UniverseSuite API** is published so you can write addons that hook into it. Addons are yours: you can release them under any licence you like.

## Getting the API
Each [release](https://github.com/Crew-co/UniverseSuiteDocs/releases) has a `universe-api-<version>.jar` attached. Put it in your project (e.g. `libs/`) and compile against it — never shade it, UniverseCore provides it at runtime.

```kotlin
// build.gradle.kts
dependencies {
    compileOnly(files("libs/universe-api-1.0.0.jar"))
}
```

Questions, API requests and bug reports: https://github.com/Crew-co/UniverseSuiteDocs/issues

## Writing an addon
Depend on `universe-api` (compile-only; UniverseCore provides it at runtime) and extend `UniverseModulePlugin`:

```kotlin
class MyAddon : UniverseModulePlugin() {
    override val moduleId = "myaddon"
    override val requiredApi = "1.2"

    override fun enableModule() {
        migrate(Migration(1, "tables") { d -> listOf("CREATE TABLE IF NOT EXISTS my_data (...)") })
        val eco = universe.services.get<EconomyService>()          // null if MarketForge isn't installed
        commands.register(MyCommand(this))
        listen(MyListener(this))
    }
}
```

`plugin.yml`: `depend: [UniverseCore]`.

## Services
`universe.services.get<T>()` — soft integrations just null-check.

| Service | Provided by |
|---|---|
| `EconomyService` | MarketForge |
| `ProgressionService` | Ascension |
| `WorldService` | WorldForge |
| `EncounterService` | MythicEncounters |
| `NpcService` | LivingWorld |
| `QuestService`, `RelicService` | QuestWeaver, Relics |
| `GuildService`, `KingdomService` | GuildCore, Kingdoms |
| `WorldPulseService` | WorldPulse |
| `MultiverseService` | Multiverse |
| `NetworkService` | Nexus |
| `SecurityService` | Sentinel |
| `PlaceholderService` | UniverseCore |

## Events
In `com.crewco.universe.api.event`: economy transactions, skill XP (cancellable) and level-ups, encounter defeated, rift completed, quest completed, NPC dialogue actions, security alerts, season change, world events, temperature state, guild charter/disband, kingdom war, reality change, network messages. Events pick the correct async flag automatically; don't assume which thread a listener runs on.

## Shared tools
- **Data:** `universe.database.async { c -> … }` / `transaction { … }` return `CompletableFuture`s; versioned migrations per module.
- **Audit:** `universe.audit.record(AuditEntry(...))` — batched; Sentinel and Automata (`audit <module:action>` trigger) consume it.
- **Market engine:** `com.crewco.universe.api.market.OrderBook` — a pure price-time-priority order book (limit and immediate-or-cancel orders, self-trade prevention, depth). MarketForge's exchange and Enterprise's stocks both use it.
- **GUI, commands, schedulers:** `Menu`/`PagedMenu`, annotation commands (`@Command`, `@Subcommand`), Folia-aware `Schedulers` (`entity`, `region`, `global`, `async`).

## API versioning
UniverseCore reports API `1.2`. A module declares `requiredApi`; the major must match and the minor must not be newer than the core's. API changes are additive only — existing classes and methods are never renamed or removed within a major version.

## Folia rules
Touch entities on their entity scheduler, blocks on their region scheduler, world-wide state on the global scheduler, and never block a region thread on I/O. Move players with `teleportAsync`.
