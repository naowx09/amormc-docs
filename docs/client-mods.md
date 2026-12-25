# Client Mods, Resource Packs & Shaders

Everything installed in the **AmorMC Client Pack** (frozen 25 Dec 2026, Minecraft **26.4.1**, Fabric Loader **0.20.1**, Java 25).

## Mods (40)

### Loader / library

| Mod | Version | Why |
|---|---|---|
| Fabric API | 0.170.1+26.4.1 | Base API nearly every Fabric mod needs |
| Mod Menu | 22.0.0-rc.3 | In-game mod list & config buttons |
| Cloth Config | 26.4.173 | Config library used by some mods |
| Yet Another Config Lib (YACL) | 3.9.12+26.4 | Config library used by some mods |
| Fabric Language Kotlin | 1.14.4 | Runtime required by Voice Chat/other mods |
| Placeholder API | 3.3.0+26.4 | Text placeholder library used by chat mods |

### Server features

| Mod | Version | Why |
|---|---|---|
| Simple Voice Chat | 2.6.28+26.4.1 | Proximity voice chat — matches the server plugin exactly |
| Emotecraft | 3.6.0-b.build.182 | Emotes/dances — matches the server plugin |
| Player Animation Library | 1.3.1+mc.26.x | Required by Emotecraft |

### Rendering & performance

| Mod | Version | Why |
|---|---|---|
| Sodium | 0.9.4+mc26.4 | Rendering engine — big FPS boost |
| Iris Shaders | 1.12.5+mc26.4.1 | Loads shader packs with Sodium |
| Sodium Extra | 0.9.10+mc26.4.1 | Extra video settings |
| Reese's Sodium Options | 2.2.9+mc26.4 | Better Sodium settings screen |
| Lithium | 0.27.1+mc26.4 | Game-logic optimisation |
| FerriteCore | 9.0.0 | Lower memory usage |
| EntityCulling | 1.12.3 | Skips rendering hidden entities |
| ImmediatelyFast | 1.18.1+26.4.1 | Faster immediate-mode rendering |
| BadOptimizations | 3.0.2 | Small client FPS/startup gains |
| Dynamic FPS | 3.11.11 | Lowers FPS when the window is unfocused |
| Distant Horizons | 3.5.0-26.4.1 | Level-of-detail distant terrain |

### Visuals & QoL

| Mod | Version | Why |
|---|---|---|
| Xaero's Minimap | 26.6.4 | Minimap, waypoints, radar |
| Xaero's World Map | 1.47.5 | Full-screen world map |
| Jade | 26.4.3 | "What am I looking at" tooltip |
| AppleSkin | 3.0.10 | Hunger/saturation info |
| Zoomify | 2.17.2 | Hold-to-zoom |
| Mouse Tweaks | 2.32 | Better inventory dragging |
| Continuity | 3.0.1+26.3 | Connected textures |
| Entity Model Features | 3.3.16 | Custom entity models (needed by Fresh Animations) |
| Entity Texture Features | 7.2.10 | Emissive/random entity textures + Fresh Animations support |
| LambDynamicLights | 4.14.1 | Dynamic light from held items |
| Sound Physics Remastered | 1.5.5+26.4.1 | Realistic reverb/occlusion for sounds |
| Presence Footsteps | 1.15.0+26.4 | Better footstep sounds |
| Visuality | 0.8.0+26.4 | Particles (crystals, slime, etc.) |
| Particle Rain | 4.0.5+26.4 | Rain/splash particle effects |
| Cool Rain | 1.4.0-26.4 | Rain atmosphere tweaks |
| 3D Skin Layers | 1.12.0 | 3D outer skin layer |
| Chat Heads | 1.3.5 | Player faces in chat |
| Chat Animation | 1.3.7 | Animated chat messages |
| Armor Stand Arms | 2.7.3 | Armor stands can hold items/pose |
| Not Enough Animations | 1.12.8 | More first/third-person animations |

## Shader packs (3)

| Pack | Version | Style |
|---|---|---|
| Complementary Reimagined | r5.10.1 | Balanced, bright, vanilla-friendly — recommended starting point |
| Complementary Unbound | r5.10.1 | More dramatic lighting/cinematics |
| BSL | v10.1.10 | Classic soft, colourful shader |

Select in-game: **Options → Video Settings → Shader Packs**.

## Resource packs (15)

### Enabled in the pack

| Pack | Version / build | Notes |
|---|---|---|
| Bare Bones 26.3 | 26.3 | Base texture pack (from the Bare Bones Discord, latest 26.x) |
| Bare Bones Better Leaves | 1.5 | Make leaves fuller, Bare Bones style |
| Fresh Animations | 1.11.3 | Animated mobs; requires EMF + ETF (included) |
| Fresh Animations: Extensions | 1.10.3 | Extra animation support |
| AL's Piglins Revamped + FA | 2.0 | Piglin visuals compatible with Fresh Animations |
| Fresh Flowers and Plants | 1.5.1 | Better flowers & foliage |
| Fresh Food | 1.3.9 | Better food textures |
| Fresh Music Discs | 1.5 | Disc textures |
| Fresh Ores and Ingots | 1.5 | Ore/ingot textures |
| Fresh Paintings | 1.2.5 | Painting textures |
| Animated Items | 1.7.1 (26.4) | Animated item textures |
| Nautilus 3D | 26.4 | 3D items/weapons |
| Enchantment Outlines | 2.0.1 | Glowing enchant glints |
| Motschen's Better Leaves | 9.6 | Full leaves (optional alternative to the Bare Bones leaf add-on) |
| Waystones RP | 2.11 | Textures for the server's waystones datapack |

The pack ordering places Bare Bones first (highest priority), then its add-ons, then the rest.

### Not carried over (waiting for 26.4 builds or manual)

AL's Creepers/Zombies/Skeletons/Enderman Revamped, Bucket Buddies, Whimsy/Whimscape, Enchant Icons, Tools & Utils, Faithless, F8thful, Stay True, Recolourful Containers, Icons, MineOS, xali's Potions, PuffPack, MobCrates, MushroomsPlus and the old Bare Bones add-ons from 1.21.x — they can be added later when updated or copied from the old instance (they're still on `E:\...\Minecraft\PrismLauncher\instances`).

## Notes

- **Frozen for now:** no new mods until the next pack version. When Minecraft/Paper/plugins update, this table + the pack get bumped and recorded in the [Changelog](changelog.md).
- **Client-only rule:** every mod here is client-side or works with a Paper server. Don't add content mods (new blocks/items/mobs) expecting them to work — the server is Paper and vanilla-compatible.
- **Update warnings:** Prism may warn that a few 26.4-tagged mods/packs (CoolRain, Player Animation Library, Fresh packs, etc.) have no version for 26.4.1. That's expected; they still run. Leave *Disable unavailable mods* unchecked.
