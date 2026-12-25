# Changelog

All notable changes to the server and client pack. Newest first. Add an entry every time something on the server or in the client pack changes.

## 2026-12-25 — Fresh start (v1.0.0)

**New server (from scratch):**
- Debian 13.8 reinstalled on the 128 GB SSD; old failing 1 TB HDD removed
- Paper **26.4.1** build 90 + Java 25, plain systemd service + `mc` helper (AMP retired)
- Plugins: EssentialsX + Chat + Spawn 2.22.1, GSit 3.9.0, AxGraves 1.34.0, HarvestMaster 1.0.7, Sleep 4.5.2, BlueMap 5.31-paper, LuckPerms 5.5.95, Vault 1.7.3, Simple Voice Chat 2.6.28, Emotecraft 3.6.0-b182, EnhancedPets 1.4.1, PatPat 1.0.1
- Datapacks: Durability Ping 1.1.20, Nether Portal Coords 1.1.19, Painting Picker 1.1.6, More Mob Heads 2.21.0, Player Head Drops 1.1.19, All Mob Heads V12.3, Haul 2.0.1, KawaMood's Waystones V3.6.2 + Waystones in Villages 3.0.1, Skinful 2.1, Vanilla Refresh 1.4.33 (patched), Spawn Animations 1.11.7, Dynamic Lights 1.4.7
- Fresh survival world; whitelist restored (online-mode now `true`)
- playit.gg tunnel: custom domain **`feetnation.playit.ooo`** → `127.0.0.1:25565`; voice tunnel UDP 15553
- Daily backup timer at 04:00 (keeps 7) + manual `mc backup`
- Server icon: green character

**Client pack v1.0.0 (frozen):**
- Minecraft 26.4.1 + Fabric Loader 0.20.1, 40 client mods (Sodium/Iris shaders, Simple Voice Chat, Emotecraft + Player Animation Library, performance & visual/QoL mods, Distant Horizons, etc.)
- Shader packs: Complementary Reimagined r5.10.1, Complementary Unbound r5.10.1, BSL v10.1.10
- Resource packs: Bare Bones 26.3 + add-ons, Fresh Animations + Extensions, Fresh series (Flowers/Food/Music Discs/Ores/Paintings), AL's Piglins Revamped, Motschen's Better Leaves, Animated Items, Nautilus 3D, Enchantment Outlines, Waystones RP 2.11
- Emote key moved to `J` (away from Xaero's waypoint `B`); server pre-added

**Docs / infra:**
- GitHub Pages documentation (Docsify) + admin runbook
- Tools: Tabby + WinSCP + SSHFS `M:` drive

**Retired / archived:**
- Old AMP server (Paper 1.21.10, 54 plugins, old worlds & backups) archived to `D:\Backups\Minecraft-Server\2026-12-25\amormc-backup-2026-12-25.tar` (20.65 GB)

---

### How to add an entry

Add a `## YYYY-MM-DD — short title` section at the top and list what changed (server, plugins/datapacks, client pack, docs). If the client pack changes, bump its version and note the new release file.
