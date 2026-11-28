# UniverseSuite 1.0.0 — Upload Kit

Everything you need to publish the suite on **Modrinth**, **SpigotMC** and **GitHub**: icons, banners, ready-to-paste store descriptions, copy-paste field values and the full guides.

## What's in here

```
START-HERE.md              this checklist
RELEASE_NOTES.md           text for the GitHub release / version changelogs
LICENSE.txt                the UniverseSuite licence (free to use, all rights reserved)
Plugins/
  01-UniverseCore/         one folder per plugin, numbered in upload order
    UPLOAD.txt             every field for Modrinth and Spigot, ready to copy
    icon-512.png           Modrinth icon
    icon-256.png           GitHub / general use
    icon-128.png           SpigotMC icon
    icon-96.png            small uses (Discord, lists)
    icon.svg               editable source
    banner.png             1920x480 — Modrinth gallery "featured" image
    modrinth-description.md     paste into Modrinth > Description
    spigot-description.bbcode   paste into Spigot's editor in BBCode mode
    guide-<Plugin>.md      the plugin's full guide (also on the docs website)
  02-MarketForge/ ...
Suite-Overview/            banner + overview page for a Modrinth collection / Spigot overview post
Guides/                    every guide on the website: Getting Started, Economy, Networks, Placeholders,
                           Permissions, Developers, Troubleshooting + one page per plugin
```

## Before you start (once)

The code repo (Crew-co/UniverseSuite) stays **private**. Everything players see lives in the public repo **Crew-co/UniverseSuiteDocs**: the guides website, the banner images the store pages load, Issues and the jar downloads. This kit is on its `upload-kit` branch.

1. **Make sure the docs repo is published.** The store descriptions load their images from `raw.githubusercontent.com/Crew-co/UniverseSuiteDocs/main/docs/branding/...` and link to the guides at `crew-co.github.io/UniverseSuiteDocs`, so check both open in a browser before you paste a description. (They update automatically on every push to the code repo; `release/publish-docs.sh` does it by hand.)
2. **Get the jars.** Either:
   - **GitHub release (recommended):** `git tag v1.0.0` then `git push origin v1.0.0`. The *Release* workflow builds every jar and publishes the release **on the public docs repo** (with `universe-api-1.0.0.jar` for addon developers). Download the jars from that release page.
   - **Local build:** `./gradlew build collectJars` — every jar ends up in `build/suite/`.
4. Accounts: a Modrinth account and a SpigotMC account. SpigotMC requires an account with a few forum posts before you can post resources.

## Upload order

Upload in this order so a plugin's dependencies already exist when you link them. You can do Modrinth and Spigot side by side.

| # | Plugin | Needs | Modrinth categories | Spigot category |
|---|---|---|---|---|
| 01 | **UniverseCore** | — | library, management | Libraries / APIs |
| 02 | **WorldForge** | UniverseCore | management, world-generation | World Management |
| 03 | **MarketForge** | UniverseCore | economy | Economy |
| 04 | **Ascension** | UniverseCore | game-mechanics, equipment | Mechanics |
| 05 | **Enterprise** | UniverseCore, MarketForge | economy, social | Economy |
| 06 | **Relics** | UniverseCore | equipment, adventure | Mechanics |
| 07 | **QuestWeaver** | UniverseCore | adventure, game-mechanics | Mechanics |
| 08 | **GuildCore** | UniverseCore | social, game-mechanics | Mechanics |
| 09 | **MythicEncounters** | UniverseCore | mobs, adventure | Fun |
| 10 | **Rift** | UniverseCore, WorldForge, MythicEncounters | adventure, minigame | Game Mode |
| 11 | **LivingWorld** | UniverseCore | adventure, social | Fun |
| 12 | **Kingdoms** | UniverseCore, MarketForge | social, game-mechanics, management | Mechanics |
| 13 | **WorldPulse** | UniverseCore | game-mechanics, world-generation | Mechanics |
| 14 | **Multiverse** | UniverseCore | transportation, management | World Management |
| 15 | **Sentinel** | UniverseCore | management, utility | Admin Tools |
| 16 | **Automata** | UniverseCore | utility, management | Tools and Utilities |
| 17 | **Nexus** | UniverseCore | utility, social | Tools and Utilities |
| 18 | **NexusVelocity** | — | utility | Tools and Utilities |

## Modrinth — for each plugin

Open `Plugins/NN-Name/UPLOAD.txt` next to the browser.

1. **Create a project** (top right "+" → *New project*) → type **Plugin** → *Name*, *Slug*, *Summary* from UPLOAD.txt → *Visibility: Public*.
2. **Settings → General:** upload `icon-512.png`. **Settings → License:** *All Rights Reserved* (custom licence URL optional: the docs repo's LICENSE). **Settings → Environment:** client *Unsupported*, server *Required*.
3. **Description:** paste `modrinth-description.md` (Modrinth uses Markdown, so paste it as-is).
4. **Gallery:** upload `banner.png`, title it with the plugin name, tick *Featured*.
5. **Tags:** the categories from UPLOAD.txt. **Links:** Issues and Wiki from UPLOAD.txt; leave Source empty (Discord if you have one).
6. **Versions → Create version:** drop in the jar. Version number `1.0.0`, channel *Release*, changelog from `RELEASE_NOTES.md`.
   - **Loaders:** Paper **and** Folia (NexusVelocity: Velocity).
   - **Game versions:** tick all of: 1.16.5, 1.17, 1.17.1, 1.18, 1.18.1, 1.18.2, 1.19, 1.19.1, 1.19.2, 1.19.3, 1.19.4, 1.20, 1.20.1, 1.20.2, 1.20.3, 1.20.4, 1.20.5, 1.20.6, 1.21, 1.21.1, 1.21.2, 1.21.3, 1.21.4, 1.21.5, 1.21.6, 1.21.7, 1.21.8, 1.21.9, 1.21.10, 1.21.11, 26.1, 26.1.1, 26.1.2. Untick "show snapshots".
   - **Dependencies:** add the plugins listed under *Needs first* as **Required** (and *Works with* as **Optional**) once their projects exist.
7. **Submit for review.** Modrinth's moderators check new projects; it usually takes a day or two. You can upload the rest while you wait.

**Suite overview:** Modrinth needs a file in every project, so instead of an empty "UniverseSuite" project, create a **Collection** (your profile → *Collections* → *New*), name it *UniverseSuite*, use `Suite-Overview/icon-512.png`, paste a short summary, and add all 18 projects.

## SpigotMC — for each plugin

1. **Resources → Post Resource** → *Category* from UPLOAD.txt (NexusVelocity goes under *BungeeCord – Proxy* resources, as Spigot has no Velocity section; say so in the tag line).
2. **Title**, **Tag line**, **Version string** `1.0.0` from UPLOAD.txt.
3. **Upload a file:** the jar. (Or *External download* → link the jar on the docs repo's release page if a jar is over Spigot's size limit.)
4. **Icon:** `icon-128.png`.
5. **Description:** click the `[ ]` button to switch the editor to BBCode, paste `spigot-description.bbcode`, switch back to preview to check it.
6. **Native Minecraft version:** 1.16. **Tested versions:** tick 1.16 through 1.21 (and newer ones Spigot lists).
7. **Source code:** leave empty — the suite is closed source. Put the guide link in *Documentation* if the form asks.
8. **Post.** Spigot sometimes holds new resources for approval; check your alerts.

**Suite overview (optional):** post one more resource "UniverseSuite" with *External download* pointing at the docs repo's release page, using `Suite-Overview/spigot-description.bbcode`, `Suite-Overview/icon-512.png` (resize/crop to 128 if asked) and the suite banner.

## GitHub release

The tag in *Before you start* creates it on the public docs repo (and a copy on the private repo). Check that every jar is attached, the text matches `RELEASE_NOTES.md`, and tick *Set as the latest release*. Optionally upload this kit's `banner.png`s as release images.

## After everything is published

1. Put each project's Modrinth/Spigot URL into `release/plugins.yml` under the plugin's `links:` and run `python3 release/generate.py`; the store pages then link to each other on the same site. Paste the updated descriptions back into each project.
2. Rebuild this kit any time with:
   ```bash
   python3 release/icons.py && python3 release/banners.py && python3 release/generate.py && python3 release/kit.py
   ```

## Updating a plugin later

1. Bump `version` in `gradle.properties`, write the changes in `release/guides/RELEASE_NOTES.md`, run `generate.py`, commit, tag `vX.Y.Z`, push.
2. Modrinth: *Versions → Create version* with the new jar (same loaders/game versions). Spigot: *Post Update* with the new jar and the changelog.

## Licence reminders (all rights reserved)

- Players may use the plugins free on any server, including servers that make money; they may not re-upload or sell them.
- Only CrewCo's own Modrinth, Spigot and docs-repo pages are official. If you find a re-upload, report it to that site as a copyright/licence violation.
- Addon developers compile against `universe-api-<version>.jar` and can release addons under any licence.
