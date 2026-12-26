# 🎒 Client Pack

The client pack is optional. It adds shaders, voice chat, emotes, a map and a bunch of visual upgrades on top of vanilla Minecraft 26.4.1. It's made for Prism Launcher, so if you haven't set that up yet, do [Install Minecraft](install-minecraft.md) first.

Current version: **v1.1.0** (46 mods, 20 resource packs, 3 shader packs).

## 📥 Download and import the client pack

1. Download **`AmorMC-Client-Pack-1.1.0.mrpack`** from the [latest release](https://github.com/naowx09/amormc-docs/releases/latest).
2. In Prism, click **Add Instance**, go to the **Import** tab, click **Browse** and pick the file.
3. Give it a name (like `AmorMC`) and click **OK**. The pack already contains the configs, resource packs, shader packs, settings and server address. Prism will also download the 46 mods (from Modrinth and CurseForge) for you, so this step needs internet. Wait for it to finish.
4. Click **Launch**. The first launch can take 30 to 60 seconds while shaders compile. It's not stuck, promise!

## 🪠 Join the server

1. In game, open **Multiplayer**. `feetnation.playit.ooo` is already in the list. If it's not, click **Add Server** and enter `feetnation.playit.ooo`. Name it whatever you want.
2. Hit **Join**. If it says you're not whitelisted, ask `nicamoroh` to add your username.

## 🕹️ Controls

| Action | Key |
|---|---|
| Voice chat menu / mute | `V` / `N` |
| Emote menu | `J` |
| World map / waypoint list / new waypoint | `M` / `U` / `B` |
| Toggle shaders / pick a shader pack | `K` / `I` |
| Hold to zoom | `C` |

You can change any of these in **Options → Controls → Key Binds**. Voice chat is proximity based, so you'll hear people within about 48 blocks. Group chats work too.

## ✨ Shaders and resource packs

- **Shaders:** go to **Options → Video Settings → Shader Packs**, pick **Complementary Reimagined**, **Complementary Unbound** or **BSL**, then hit Apply.
- **Resource packs:** already turned on and sorted for you (Bare Bones 26.3 plus add-ons, Fresh Animations, the Fresh food/flower/ore/painting packs, Waystones RP and more). In **Options → Resource Packs**, things higher up override things below. Bare Bones stays at the bottom as the base textures, with the add-ons stacked above it.

## 🔧 If something looks off

| Problem | What to do |
|---|---|
| Prism says some mods or packs have "no valid version" | They're tagged for 26.4, not 26.4.1. Leave **Disable unavailable mods** unchecked and click OK. |
| `B` opens waypoints instead of emotes | Emotes are on `J` in the pack. You can change it in Controls → Emotecraft. |
| Voice chat won't connect | Make sure the Simple Voice Chat mod is on. Some networks block UDP port 15553, so voice might not work there. |
| Game crashes when you launch | Check `instances/<instance>/minecraft/logs/latest.log`, make sure Java 25 is selected in Prism, or just import the pack again. |

When we update the pack, the new file shows up on the releases page and the list below gets updated.

## 📦 Pack contents

Everything in the current release (v1.1.0).

### Shader packs

Complementary Reimagined r5.10.1, Complementary Unbound r5.10.1, BSL v10.1.10.

### Resource packs (20)

These are in load order, top to bottom, same as the in-game Resource Packs screen. Packs higher up override the ones below them.

1. Waystones RP 2.11
2. Animated Items 1.7.1
3. Better Fresher 3D Books 1.5.1
4. Fresh Food
5. Fresh Ores & Ingots
6. Fresh Music Discs
7. Fresh Paintings
8. Fresh Flowers & Plants
9. crops-3d
10. Weskerson's 3D Items
11. Enchantment Outlines 2.0.1
12. AL's Zombies Revamped + FA 1.4.1
13. AL's Skeletons Revamped + FA 2.0
14. AL's Enderman Revamped + FA 2.0
15. AL's Piglins Revamped + FA 2.0
16. Fresh Animations Extensions 1.10.3
17. Fresh Animations 1.11.3
18. Bare Bones Better Leaves 1.5
19. Motschen's Better Leaves 9.6
20. Bare Bones 26.3

### Mods (46)

- **Core stuff:** Fabric API 0.170.1+26.4.1, Mod Menu 22.0.0-rc.3, Cloth Config 26.4.173, YACL 3.9.12, Fabric Language Kotlin 1.14.4, Placeholder API 3.3.0
- **Server features:** Simple Voice Chat 2.6.28+26.4.1, Emotecraft 3.6.0-b182, Player Animation Library 1.3.1
- **Performance and graphics:** Sodium 0.9.4, Iris 1.12.5, Sodium Extra 0.9.10, Reese's Sodium Options 2.2.9, Lithium 0.27.1, FerriteCore 9.0.0, EntityCulling 1.12.3, ImmediatelyFast 1.18.1, BadOptimizations 3.0.2, Dynamic FPS 3.11.11, Distant Horizons 3.5.0
- **Visuals and QoL:** Xaero's Minimap 26.6.4, Xaero's World Map 1.47.5, Jade 26.4.3, AppleSkin 3.0.10, Zoomify 2.17.2, Mouse Tweaks 2.32, Continuity 3.0.1, Entity Model Features 3.3.16, Entity Texture Features 7.2.10, LambDynamicLights 4.14.1, Sound Physics Remastered 1.5.5, Presence Footsteps 1.15.0, Visuality 0.8.0, Particle Rain 4.0.5, Cool Rain 1.4.0, 3D Skin Layers 1.12.0, Not Enough Animations 1.12.8, Chat Heads 1.3.5, Chat Animation 1.3.7, Armor Stand Arms 2.7.3, Snappy Blocks 1.1.1, Tidy Pockets 1.4.2, Let it Snow! 0.1.7, Popping Leaves 0.2.1, Build Buddy 0.0.99, Having a Blast 1.0.0
