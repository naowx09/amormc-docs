# Features & Reference

Here's what you can do in game, plus the full lists of plugins, datapacks and client mods so you can check what version we're on.

## In game

| Thing | How it works |
|---|---|
| Homes and teleports | `/sethome [name]`, `/home [name]`, `/delhome`, `/tpa <player>`, `/tpahere <player>`, `/tpaccept`, `/spawn`, `/back`, `/afk` |
| Sitting | `/sit`, `/lay`, `/crawl` |
| Death graves | When you die your stuff goes into a grave. Go back and break it to get everything out. |
| Waystones | Find one in a village and interact with it to activate it. Then you can teleport between any waystones you've found. New ones show up in new chunks. |
| Crops | Right-click fully grown crops to harvest and replant them. |
| Sleep | Sleep in a bed to skip the night. |
| Coords on screen | The Coordinates HUD datapack shows your XYZ and the time on the action bar, right above your health bar. Run `/trigger ch_toggle` to turn it on or off, and `/trigger ch_help` for the options. |
| Pets | EnhancedPets adds extra pet stuff. You can also right-click creatures to pet them. |
| Voice chat | Press `V`. You need the mod for this, it's in the pack. You can hear people about 48 blocks away, and group chats work too. |
| Emotes | Press `J`. You need the mod, and only other modded players will see your emote. |

There are also some datapack extras: a durability warning at 10% (`/trigger duraPing`), nether portal coords in chat, painting picker (use a stonecutter on a painting), extra mob and player heads, Haul for moving stuff in bulk, Skinful to hide armor, spawn animations and dynamic lights.

And the modpack adds Xaero's map, Jade, AppleSkin, Zoomify, shader packs and a bunch of visual and sound mods. Full list is below.

## Roles

There's one extra role so far, **trusted**. Ask `nicamoroh` if you want it added to your name. It lets you:

- Fly: `/fly`
- Teleport: `/tp`, `/tphere`, `/tppos` (the vanilla `/teleport` command works too)
- Change the time: `/time set day`, `/time add ...`
- Change the weather: `/weather clear`, `/weather rain`

Everyone still has the normal commands (homes, `/tpa`, `/spawn`, `/back`, `/sit` and so on). More roles can be made later if we need them.

## Server plugins

| Plugin | Version | What it does |
|---|---|---|
| EssentialsX (+ Chat, + Spawn) | 2.22.1 | Homes, TPA, spawn, warps, chat, afk |
| GSit | 3.9.0 | `/sit`, `/lay`, `/crawl` |
| AxGraves | 1.34.0 | Death graves |
| HarvestMaster | 1.0.7 | Right-click harvest and replant |
| Sleep | 4.5.2 | Skip the night by sleeping |
| BlueMap | 5.31-paper | Live web map at [amor-server.tail1bfdb8.ts.net](https://amor-server.tail1bfdb8.ts.net/) |
| LuckPerms + Vault | 5.5.95 / 1.7.3 | Permissions and economy bridge |
| Simple Voice Chat | 2.6.28 | Server side of voice chat (UDP 15553) |
| Emotecraft | 3.6.0-b182 | Server side of emotes |
| EnhancedPets | 1.4.1 | Pets |
| PatPat | 1.0.1 | Petting creatures |

Still waiting for 26.4 builds: CoreProtect (rollback and grief logging), TimberZ (tree felling) and spark (profiler). We'll add them when they update.

## Datapacks

Coordinates HUD 1.2.20, Durability Ping 1.1.20, Nether Portal Coords 1.1.19, Painting Picker 1.1.6, More Mob Heads 2.21.0, Player Head Drops 1.1.19, All Mob Heads V12.3, Haul 2.0.1, KawaMood's Waystones V3.6.2 plus Waystones in Villages 3.0.1, Skinful 2.1, Vanilla Refresh 1.4.33, Spawn Animations 1.11.7, Dynamic Lights 1.4.7.

## Client pack contents

### Shader packs

Complementary Reimagined r5.10.1, Complementary Unbound r5.10.1, BSL v10.1.10.

### Resource packs (15)

Bare Bones 26.3, Bare Bones Better Leaves 1.5, Fresh Animations 1.11.3, Fresh Animations Extensions 1.10.3, AL's Piglins Revamped + FA 2.0, Fresh Flowers & Plants 1.5.1, Fresh Food 1.3.9, Fresh Music Discs 1.5, Fresh Ores & Ingots 1.5, Fresh Paintings 1.2.5, Animated Items 1.7.1, Nautilus 3D 26.4, Enchantment Outlines 2.0.1, Motschen's Better Leaves 9.6, Waystones RP 2.11.

### Mods (40)

- **Core stuff:** Fabric API 0.170.1+26.4.1, Mod Menu 22.0.0-rc.3, Cloth Config 26.4.173, YACL 3.9.12, Fabric Language Kotlin 1.14.4, Placeholder API 3.3.0
- **Server features:** Simple Voice Chat 2.6.28+26.4.1, Emotecraft 3.6.0-b182, Player Animation Library 1.3.1
- **Performance and graphics:** Sodium 0.9.4, Iris 1.12.5, Sodium Extra 0.9.10, Reese's Sodium Options 2.2.9, Lithium 0.27.1, FerriteCore 9.0.0, EntityCulling 1.12.3, ImmediatelyFast 1.18.1, BadOptimizations 3.0.2, Dynamic FPS 3.11.11, Distant Horizons 3.5.0
- **Visuals and QoL:** Xaero's Minimap 26.6.4, Xaero's World Map 1.47.5, Jade 26.4.3, AppleSkin 3.0.10, Zoomify 2.17.2, Mouse Tweaks 2.32, Continuity 3.0.1, Entity Model Features 3.3.16, Entity Texture Features 7.2.10, LambDynamicLights 4.14.1, Sound Physics Remastered 1.5.5, Presence Footsteps 1.15.0, Visuality 0.8.0, Particle Rain 4.0.5, Cool Rain 1.4.0, 3D Skin Layers 1.12.0, Not Enough Animations 1.12.8, Chat Heads 1.3.5, Chat Animation 1.3.7, Armor Stand Arms 2.7.3
