# Client Modpack

The **AmorMC Client Pack** is a ready-to-import Prism Launcher modpack that sets up everything on the client side: shaders, voice chat, emotes, visual/QoL mods, the server's resource packs and the server address.

> Vanilla Minecraft 26.4.1 can join too — the modpack is optional. It only adds client-side stuff (no content mods), so vanilla players see the same world.

## Download

- **Latest release:** [github.com/naowx09/amormc-docs/releases/latest](https://github.com/naowx09/amormc-docs/releases/latest)
- File: **`AmorMC-Client-Pack-1.0.0.mrpack`** (~100 MB; mods are downloaded from Modrinth when you import)

It's a **Modrinth pack (`.mrpack`)**, so it works in **Prism Launcher** and the **Modrinth App**. (We recommend Prism.)

## Import into Prism Launcher

1. Open Prism Launcher → **Add Instance** → **Import** tab.
2. Click **Browse** and select `AmorMC-Client-Pack-1.0.0.mrpack`.
3. Give it a name (e.g. *AmorMC*), confirm, and wait while Prism downloads Minecraft 26.4.1, Fabric Loader 0.20.1, Java 25, the 40 mods and the bundled overrides.
4. Select the new instance and press **Launch**.
5. In-game: **Multiplayer** — `feetnation.playit.ooo` is already in the list. Click it and join (you must be whitelisted).

> First launch can take 30–60 seconds while shaders compile — a `Timed out while waiting for the client to load chunks, letting the player in anyway` line in the log is normal the first time.

## What's inside

| Category | Contents |
|---|---|
| **Loader** | Minecraft 26.4.1 · Fabric Loader 0.20.1 · Fabric API 0.170.1 · Java 25 |
| **Shaders** | Sodium 0.9.4 + Iris 1.12.5 · shader packs: Complementary Reimagined r5.10.1, Complementary Unbound r5.10.1, BSL v10.1.10 |
| **Server features** | Simple Voice Chat 2.6.28 · Emotecraft 3.6.0-b182 + Player Animation Library 1.3.1 |
| **Performance** | Lithium, FerriteCore, EntityCulling, ImmediatelyFast, BadOptimizations, Dynamic FPS, Sodium Extra, Reese's Sodium Options |
| **Visuals/QoL** | Xaero's Minimap + World Map, Jade, AppleSkin, Zoomify, Mouse Tweaks, Continuity, Entity Texture/Model Features, LambDynamicLights, Sound Physics Remastered, Presence Footsteps, Visuality, Particle Rain, Cool Rain, 3D Skin Layers, Chat Heads, Chat Animation, Armor Stand Arms, Not Enough Animations, Distant Horizons |
| **Resource packs** | Bare Bones 26.3 + add-ons, Fresh Animations + Extensions, Fresh Flowers/Food/Music Discs/Ores/Paintings, AL's Piglins Revamped, Better Leaves (×2), Animated Items, Nautilus 3D, Enchantment Outlines, Waystones RP 2.11 |
| **Settings** | Resource packs pre-sorted and enabled, shader packs present, keybinds set, server pre-added, mod configs included |

Full version tables: [Client Mods & Packs](client-mods.md).

## Controls (defaults in the pack)

| Action | Key |
|---|---|
| Voice chat menu | `V` |
| Mute / unmute voice | `N` |
| Emote menu | `J` (moved from `B` to avoid clash with Xaero's new-waypoint key) |
| World map (Xaero's) | `M` |
| Waypoint list | `U` |
| New waypoint | `B` |
| Minimap settings | `Y` |
| Toggle shaders | `K` |
| Shader pack selection | `I` |
| Zoom | `C` (hold) |

All keys can be changed in **Options → Controls → Key Binds**.

## Shaders

1. **Options → Video Settings → Shader Packs** (Iris).
2. Pick **Complementary Reimagined** (bright, vanilla-friendly), **Complementary Unbound** (more dramatic) or **BSL** (classic cinematic).
3. Click **Apply** / **Done**. Tune in **Shader Pack Settings** if it's heavy on your PC.
4. If FPS drops, try *Complementary Reimagined* with lower settings, or turn shaders off with `K`.

## Resource packs

The pack enables a big pile of resource packs (see the table above). In **Options → Resource Packs** the order matters — **Bare Bones 26.3** sits near the top, then its add-ons, then the Fresh/other packs. Higher = overrides lower.

- Fresh Animations needs **Entity Model Features** + **Entity Texture Features** (both included).
- Some packs may show a yellow "made for an older version" warning in Prism/update checks — harmless when they were built for 26.4 and you're on 26.4.1.
- The **Waystones RP 2.11** pack is for the server's waystone datapack.

## Troubleshooting

| Problem | Fix |
|---|---|
| Prism says *no valid version found for this resource* when checking updates | Harmless: the mod/pack is tagged for 26.4, not 26.4.1. Leave **Disable unavailable mods** unchecked and click OK. |
| Game hangs on "Joining world" the first time | Shader compilation; wait 30–60 s. |
| `B` doesn't open emotes | It's bound to Xaero's new waypoint. Emotes are on `J` (or rebind under Controls → Emotecraft). |
| Voice chat not connecting | Make sure Simple Voice Chat mod is enabled; check `V` menu shows the server; if your network blocks UDP 15553, voice won't work though the game will. |
| Crashes on launch | Check the log at `instances/<pack>/minecraft/logs/latest.log` or `crash-reports/`; re-import the pack; make sure Java 25 is selected. |
| Want to add your own mods | Clone the instance first. Client-only visual/QoL mods are generally safe; content mods (new blocks/items) **will not work** on this Paper server. |

## Updating the pack later

When the server updates (plugins, datapacks, Minecraft), we'll publish a new release (e.g. `AmorMC-Client-Pack-1.1.0.mrpack`) and note it in the [Changelog](changelog.md). To update: import the new `.mrpack` as a fresh instance, or replace the `mods` folder from the new pack — keep your old instance until you've confirmed the new one works.
