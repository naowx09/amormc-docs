# 🎒 Client Pack

The client pack is optional but highly recommended. It adds shaders, voice chat, emotes, a map, a coordinate and day HUD, building and inventory tools and a bunch of visual upgrades on top of vanilla Minecraft 26.4.1.  
It's made for Prism Launcher, so if you haven't set that up yet go to [Install Minecraft](install-minecraft.md) first.

Want to know what each mod does? See [Overview](features.md).

Current version: **v1.4.4** (52 mods, 26 resource packs, 3 shader packs).

## 📥 Download and import the client pack

1. Download `AmorMC-Client-Pack-1.4.4.mrpack` from the [latest release](https://github.com/naowx09/amormc-docs/releases/latest).
2. In Prism, click **Add Instance**, go to the **Import** tab, click **Browse** and pick the file.
3. Give it a name (like `AmorMC`) and click **OK**. The pack contains the configs, resource packs, shader packs, settings and server address. Prism will also download the 52 mods (from Modrinth and CurseForge) for you.
4. Click **Launch**. The first launch can take 30 to 60 seconds while shaders compile. Just wait for it to load.

## 🪠 Join the server

1. In game, open **Multiplayer**. `feetnation.playit.ooo` should already be in the list. If it's not, click **Add Server** and enter `feetnation.playit.ooo`. Name it whatever you want.
2. Hit **Join**. If it says you're not whitelisted, ask `nicamoroh` to add your username.

## 🕹️ Controls

| Action | Key |
|---|---|
| Voice chat menu / mute | `V` / `N` |
| Emote menu | `J` |
| World map / waypoint list / new waypoint / minimap settings | `M` / `U` / `B` / `Y` |
| My Action Bar settings / hide or show | `'` / backtick key (left of `1`) |
| Build Buddy tool wheel / hide ghosts | `[` / `;` |
| Build Buddy lessons / auto-place | `F7` / `F8` |
| Sort inventory or container (Tidy Pockets) | Middle-click |
| Pat a mob or player (PatPat) | Shift + right-click |
| Shoulder Surfing third-person camera / switch shoulder / free look | `F5` / `O` / hold Left Alt |
| Toggle shaders / pick a shader pack | `K` / `I` |
| Hold to zoom | `C` |

You can change any of these in **Options → Controls → Key Binds**. Voice chat is proximity based, so you'll hear people within about 48 blocks. You can make group chats too. Shoulder Surfing camera settings are in **Mod Menu**.

## ✨ Shaders and resource packs

- **Shaders:** go to **Options → Video Settings → Shader Packs**, pick **Complementary Reimagined**, **Complementary Unbound** or **BSL**, then hit Apply. BSL is selected by default, and all three packs come with trailer-style settings already saved.
- **Resource packs:** already turned on and sorted for you (Bare Bones 26.3 plus add-ons, Fresh Animations with Player Extension, Bare Bones x Fresh Animations, eating animations, the Fresh food/flower/ore/painting packs, Waystones RP and more).  
  In **Options → Resource Packs**, things higher up override things below. Bare Bones stays at the bottom as the base textures, with the add-ons stacked above it. **Bare Bones Eating Animations 2.1.1** sits at the very top, and **Icons v1.14** just below it. Bare Bones x Fresh Animations sits above Fresh Animations and below Fresh Animations Extensions so the extension models keep their own textures. Packs that have options (Icons, Animated Items and the Fresh packs) have settings buttons in the Resource Packs screen from Respackopts.

## 🔧 If something looks off

| Problem | What to do |
|---|---|
| Prism says some mods or packs have "no valid version" | They're tagged for 26.4, not 26.4.1. Leave **Disable unavailable mods** unchecked and click OK. |
| `B` opens waypoints instead of emotes | Emotes are on `J` in the pack. You can change it in Controls → Emotecraft. |
| Voice chat won't connect | Make sure the Simple Voice Chat mod is on. Some networks block UDP port 15553, so voice might not work there. Otherwise use the discord voice chat. |
| Game crashes when you launch | Check `instances/<instance>/minecraft/logs/latest.log`, make sure Java 25 is selected in Prism, or just import the pack again. |
| Distant Horizons says "G1 Garbage collector detected" | It's just a heads-up that Java's default collector can cause small FPS stutters with Distant Horizons. If your game feels choppy, open Prism's instance settings, go to Java, tick **Override Java arguments**, add `-XX:+UseZGC` and give Minecraft 4 GB or more. If nothing stutters, ignore it. |

When we update the pack, the new file shows up on the releases page and the list below gets updated.

## 📦 Pack contents

Everything in the current release (v1.4.4). Want to know what each mod does? See [Overview](features.md).

### Shader packs

```
Complementary Reimagined r5.10.1
Complementary Unbound r5.10.1
BSL v10.1.10
```

### Resource packs (26)

These are in load order, top to bottom, same as the in-game Resource Packs screen. Packs higher up override the ones below them.

```
1. Bare Bones Eating Animations 2.1.1
2. Icons v1.14
3. Waystones RP 2.11
4. Animated Items 1.7.1
5. Better Fresher 3D Books 1.5.1
6. Fresh Food
7. Fresh Ores & Ingots
8. Fresh Music Discs
9. Fresh Paintings
10. Fresh Flowers & Plants
11. crops-3d
12. Weskerson's 3D Items
13. Enchantment Outlines 2.0.1
14. AL's Zombies Revamped + FA 1.4.1
15. AL's Skeletons Revamped + FA 2.0
16. AL's Enderman Revamped + FA 2.0
17. AL's Piglins Revamped + FA 2.0
18. Bare Bones x FA+Player 1.0
19. Bare Bones x Fresh Animations Patch 1.2
20. Fresh Animations: Player Extension 1.1
21. Fresh Animations Extensions 1.10.3
22. Bare Bones x Fresh Animations 1.10.4
23. Fresh Animations 1.11.3
24. Bare Bones Better Leaves 1.5
25. Motschen's Better Leaves 9.6
26. Bare Bones 26.3
```

### Mods (52)

- **Core stuff:** Fabric API 0.170.1+26.4.1, Mod Menu 22.0.0-rc.3, Cloth Config 26.4.173, YACL 3.9.12, Fabric Language Kotlin 1.14.4, Placeholder API 3.3.0, Respackopts 26.4.1, LibJF 26.4.3, Forge Config API Port 26.4.4
- **Server features:** Simple Voice Chat 2.6.28+26.4.1, Emotecraft 3.6.0-b182, Player Animation Library 1.3.1
- **Performance and graphics:** Sodium 0.9.4, Iris 1.12.5, Sodium Extra 0.9.10, Reese's Sodium Options 2.2.9, Lithium 0.27.1, FerriteCore 9.0.0, EntityCulling 1.12.3, ImmediatelyFast 1.18.1, BadOptimizations 3.0.2, Dynamic FPS 3.11.11, Distant Horizons 3.5.0
- **Visuals and QoL:** My Action Bar: Enhanced 26.4.1.1, Xaero's Minimap 26.6.4, Xaero's World Map 1.47.5, Jade 26.4.3, AppleSkin 3.0.10, Zoomify 2.17.2, Mouse Tweaks 2.32, Continuity 3.0.1, Entity Model Features 3.3.16, Entity Texture Features 7.2.10, LambDynamicLights 4.14.1, Sound Physics Remastered 1.5.5, Presence Footsteps 1.15.0, Visuality 0.8.0, Particle Rain 4.0.5, Cool Rain 1.4.0, 3D Skin Layers 1.12.0, Not Enough Animations 1.12.8, PatPat 1.3.3, Shoulder Surfing Reloaded 5.4.1, Chat Heads 1.3.5, Chat Animation 1.3.7, Armor Stand Arms 2.7.3, Snappy Blocks 1.1.1, Tidy Pockets 1.4.2, Let it Snow! 0.1.7, Popping Leaves 0.2.1, Build Buddy 0.0.99, Having a Blast 1.0.0
