# Server Plugins & Datapacks

Reference list of everything running on the server (Paper **26.4.1** build 90, Java 25, Debian 13). Keep this table updated whenever a plugin or datapack is added/removed — it's both the players' feature list and your fallback record.

## Plugins

All jars live in `/home/amormc/minecraft/plugins/`. Configs live in `plugins/<PluginName>/` unless noted.

| Plugin | Version | What it does | Config / notes |
|---|---|---|---|
| **EssentialsX** | 2.22.1 | Homes, TPA, spawn, warps, kits, back, afk, messages — `/sethome`, `/home`, `/tpa`, `/spawn`, `/back`… | `plugins/Essentials/config.yml` (home limits, cooldowns) |
| **EssentialsXChat** | 2.22.1 | Chat formatting (prefixes via LuckPerms) | `plugins/Essentials/config.yml` (chat section) |
| **EssentialsXSpawn** | 2.22.1 | `/spawn` command + spawn behaviour | `plugins/Essentials/spawn.yml` |
| **GSit** | 3.9.0 | `/sit`, `/lay`, `/crawl`, sit on stairs/slabs | `plugins/GSit/config.yml` |
| **AxGraves** | 1.34.0 | Death graves holding your items | `plugins/AxGraves/` |
| **HarvestMaster** | 1.0.7 | Right-click mature crops to harvest & replant | `plugins/HarvestMaster/` |
| **Sleep** | 4.5.2 | Sleep to skip the night (replaces Sleeper; no 26.4 build) | `plugins/Sleep/` or in-game settings |
| **BlueMap** | 5.31-paper | Live 3D web map on port `8100` | `plugins/BlueMap/core.conf` (`accept-download: true`), maps/render data in `plugins/BlueMap/` |
| **LuckPerms** | 5.5.95 | Permissions, groups, prefixes | `plugins/LuckPerms/`, editable via `/lp` |
| **Vault** | 1.7.3 | Bridge between Essentials economy and LuckPerms permissions | `plugins/Vault/` |
| **Simple Voice Chat** | 2.6.28 | Proximity voice chat, server side | `plugins/voicechat/voicechat-server.properties` → `port=15553`, `voice_host=listened-combustion.tun.ply.gg:15553`, `max_voice_distance=48` |
| **Emotecraft** | 3.6.0-b182 (Paper 26.1–26.4) | Server side of emotes/dances | `plugins/emotecraft/` |
| **EnhancedPets** | 1.4.1 | Enhanced pet handling/taming | `plugins/EnhancedPets/` |
| **PatPat** | 1.0.1 | Right-click creatures to pet them | `plugins/PatPat/` |

### Waiting for 26.4 builds (not installed yet)

| Plugin | Latest known | Notes |
|---|---|---|
| CoreProtect (CE) | 25.0 (Paper ≤ 26.3) | Block logging / rollback / anti-grief — install when 26.4 build appears |
| TimberZ | 1.3.0 (≤ 26.2) | Tree-felling |
| spark | Paper build pending | Performance profiler (`/spark profiler`) |

### Removed from old server (not reinstalled)

DeluxeHub, PlotSquared, Multiverse suite, Quests, FancyHolograms, MailBox, EvenMoreFish, DiscordSRV, TAB, AdvancedServerList, SkinsRestorer (not needed with `online-mode=true`), ViaVersion/ViaBackwards, Pl3xMap (duplicate map), MyPet (paid v4; replaced by EnhancedPets), WorldEdit, cosmetic plugins.

## Datapacks (13 + built-ins)

All in `/home/amormc/minecraft/world/datapacks/`. Built-ins `vanilla` and `paper` plus Sleep's plugin pack also count as data packs; total enabled = 16.

| Datapack | Version | Source | What it does |
|---|---|---|---|
| Durability Ping | v1.1.20 (MC 26.4) | Vanilla Tweaks | Warning when a tool hits ≤10% durability; `/trigger duraPing` |
| Nether Portal Coords | v1.1.19 (MC 26.4) | Vanilla Tweaks | Shows matching coords in the other dimension when entering portals |
| Painting Picker | v1.1.6 (MC 26.4) | Vanilla Tweaks | Stonecutter lets you pick a painting variant |
| More Mob Heads | v2.21.0 (MC 26.4) | Vanilla Tweaks | Small chance for mobs to drop their head |
| Player Head Drops | v1.1.19 (MC 26.4) | Vanilla Tweaks | Killing a player drops their head with killer name |
| All Mob Heads | V12.3 | Modrinth (`amh`) | Adds heads for many more mobs |
| Haul | v2.0.1 | Modrinth (`haul-data-pack`) | Bulk move contents into/from shulker boxes/bundles |
| KawaMood's Waystones | V3.6.2 | Modrinth (`waystones-data-pack`) | Waystone fast-travel system — needs Villages addon + command blocks |
| Waystones in Villages | 3.0.1 | Modrinth (`waystones-in-villages`) | Generates waystones in villages |
| Skinful | v2.1 | Modrinth (`skinful`) | Hide armor pieces visually |
| Vanilla Refresh | 1.4.33 | Modrinth (`vanilla-refresh`) | Ambience/visual vanilla tweaks (patched: unused `archived` function folder removed) |
| Spawn Animations | 1.11.7 (datapack build) | Modrinth (`spawn-animations`) | Mob spawn animations |
| Dynamic Lights | v1.4.7 (CreepermeYT) | Modrinth (`dynamic-lights-creepermeyt`) | Held light sources light up surroundings |

**Skipped for now:** OmniCut, PuffPack (no 26.4 build on Modrinth). **Old 1.21.x datapacks** for these are in the old world archive on D:.

## Key server settings (`server.properties`)

| Setting | Value |
|---|---|
| `online-mode` | `true` |
| `white-list` / `enforce-whitelist` | `true` / `true` |
| `difficulty` / `gamemode` | `normal` / `survival` |
| `max-players` | `20` |
| `view-distance` / `simulation-distance` | `10` / `10` |
| `enable-command-block` | `true` (needed for KawaMood's Waystones on servers) |
| `function-permission-level` | `3` (needed by Sleep datapack functions) |
| `motd` | `AmorMC Survival` |
| `server-icon.png` | Green character icon (64×64) |

Whitelist: `nicamoroh`, `kiabugboi`, `kzgbrl`, `Delunbear`, `skymapper`, `fluffehwuffeh` · Ops: `nicamoroh`, `fluffehwuffeh`.

## Addresses & tunnels (playit.gg)

| Purpose | Address | Forwards to |
|---|---|---|
| Minecraft (TCP+UDP) | `feetnation.playit.ooo` (SRV) / `feetnation.playit.ooo:57284` | `127.0.0.1:25565` |
| Voice chat (UDP) | `listened-combustion.tun.ply.gg:15553` | `127.0.0.1:15553` |
| LAN | `192.168.68.60:25565` | — |
| BlueMap | `http://192.168.68.60:8100` | LAN only |
