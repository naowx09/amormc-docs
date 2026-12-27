# 🧭 Features

Here's what's on the server and what the client pack adds. Looking for every command in one place? They're on the [Commands](commands.md) page with copy buttons. Other useful links? Check [Resources](resources.md).

## ✨ What's on the server

A quick tour of the plugins and datapacks that change how the server plays.

### 🪵 Waystones

There are [Waystones](https://modrinth.com/datapack/waystones-data-pack) scattered around the world and villages usually have one. Walk up to a Waystone (if you can find one) and interact with it to activate it. Once you've found a few, you can use them to teleport between each other.

You can also craft your own Waystone. Here's the crafting recipe:

![Waystone crafting recipe](assets/waystones-crafting.png)

The Waystones resource pack is already included in the client pack.

[KawaMood's Waystones](https://modrinth.com/datapack/waystones-data-pack) 3.6.2 + [Waystones in Villages](https://modrinth.com/datapack/waystones-in-villages) 3.0.1

### 🪦 Graves

When you die, your items stay in a grave where you died instead of dropping on the ground. Go back and break the grave to get everything back.

[AxGraves](https://modrinth.com/plugin/axgraves) 1.34.0

### 🌾 Crops

Right-click fully grown crops to harvest and replant them in one go.

[HarvestMaster](https://modrinth.com/plugin/harvestmaster) 1.0.7

### 📦 Carrying things

Sneak + right-click with empty hands to pick up chests, furnaces and other blocks with their contents inside, plus animals and other players. Right-click to put them down.

| Action | How |
|---|---|
| Pick up a block or mob | Sneak + right-click with empty hands |
| Put it down | Right-click |
| Stack animals | Sneak + right-click another animal while carrying one |

Chests, barrels, furnaces, hoppers, shulker boxes, brewing stands, lecterns, campfires, jukeboxes, beehives, signs and banners keep their items, names and text. Beds, doors, portals, command blocks and spawners can't be picked up. Hostile mobs are op only.

Carrying heavy things slows you down. If you die while carrying something, it gets placed where you died.

[SimpleCarryOn](https://modrinth.com/plugin/simplecarryon) 1.0.2

### 🐾 Pets

EnhancedPets adds a whole GUI for your vanilla pets (wolves, cats, parrots, horses and more). Shift + double right-click one of your own pets to open its GUI.

**How to get a pet**

| Pet | How to get it |
|---|---|
| Wolf | Feed it bones until hearts appear |
| Cat | Feed it raw cod or raw salmon. Cats spawn in villages and swamp huts. Ocelots do not turn into cats here |
| Parrot | Feed it seeds. Parrots spawn in jungles |
| Horse, donkey, mule or llama | Mount with an empty hand until hearts appear. Feeding them their favourite food speeds it up |
| Happy Ghast | Place a Dried Ghast block and keep it waterlogged for about 20 minutes. The baby Happy Ghast joins your pets when it hatches. Feed it snowballs to grow it, then use a harness to ride it |
| Other mobs | Put a lead on a mob that is not normally tameable, bring it near you and use the adoption offer in `/pets` |

**How to get a lead**

| Method | How |
|---|---|
| Craft | Put 5 string in a crafting table to make 2 leads |
| Loot | Find leads in woodland mansion chests, ancient city chests or suspicious gravel at trail ruins |
| Wandering trader | Take the leads off a wandering trader's trader llamas with shears, or put the llamas in a boat or minecart |

**Pet commands**

| Command | What it does |
|---|---|
| `/pets` | Open the EnhancedPets GUI. Aliases: `/pet`, `/mypets` and `/ep` |
| `/pets store` | Open the GUI to store an active pet |
| `/pets withdraw` | Open the stored pets GUI to bring one back out |
| `/pets station [radius]` | Station all your pets where you're standing, with an optional guard radius |
| `/pets unstation` | Release all your pets from their stations |
| `/pets target <player>` | Send all your pets after a player |
| `/pets target mob` | Send all your pets after the mob you're looking at |
| `/pets untarget` | Clear the target for all your pets |

If a pet you tamed earlier is missing, click the Compass **Scan for My Pets** button in the pet GUI. Dead pets stay in the GUI and can be revived with a Nether Star in your main hand.

PatPat lets you right-click creatures to pet them. Shift + right-click with empty hands is used by SimpleCarryOn to pick things up, so use a normal right-click to pet.

[EnhancedPets](https://modrinth.com/plugin/enhancedpets) 1.4.1 + [PatPat](https://modrinth.com/plugin/patpat) 1.0.1

### 🏠 Homes, teleports and chat

Set up to 3 homes, teleport to spawn or back to where you were, ask to teleport to friends, send private messages, go AFK and more. Trusted players also get flying, teleport and time/weather commands.

| Command | What it does |
|---|---|
| `/sethome [name]` | Save where you're standing as your home |
| `/home [name]` | Teleport to your home |
| `/delhome [name]` | Delete one of your homes |
| `/renamehome <old> <new>` | Rename one of your homes |
| `/spawn` | Teleport to world spawn |
| `/back` | Go back to where you were before your last teleport or death |
| `/tpa <player>` | Ask to teleport to another player |
| `/tpahere <player>` | Ask another player to teleport to you |
| `/tpaccept` | Accept a teleport request |
| `/tpdeny` | Decline a teleport request |
| `/msg <player> <message>` | Send a private message |
| `/r <message>` | Reply to the last private message |
| `/me <action>` | Do an action in chat, like `/me waves` |
| `/afk` | Mark yourself as away |
| `/list` | See who's online |
| `/ignore <player>` | Ignore someone |
| `/help` | Show the command list |

[EssentialsX](https://modrinth.com/plugin/essentialsx) 2.22.1 (+ Chat, + Spawn)

### 🧘 Sitting and fun

Sit, lay, crawl, bellyflop and spin anywhere, plus fun commands to mess around with.

| Command | What it does |
|---|---|
| `/sit` | Sit down where you are |
| `/lay` | Lie down |
| `/crawl` | Crawl on the ground |
| `/bellyflop` | Belly flop onto a block |
| `/spin` | Spin around! |
| `/hat` | Put the item in your hand on your head |
| `/fireball` | Throw a fireball |
| `/lightning` | Call lightning where you're looking |
| `/burn <player> <seconds>` | Set a player on fire for a bit |
| `/kittycannon` | Launch an exploding kitten |
| `/beezooka` | Shoot an exploding bee |

[GSit](https://modrinth.com/plugin/gsit) 3.9.0 + [EssentialsX](https://modrinth.com/plugin/essentialsx) 2.22.1

### 🎨 Skins

Change your own skin in game, or change it the normal way on minecraft.net or in the launcher.

| Command | What it does |
|---|---|
| `/skin` | Change your own skin |
| `/skins` | Open the skins GUI |
| `/skin url <url>` | Change your skin from a URL |

[SkinsRestorer](https://modrinth.com/plugin/skinsrestorer) 15.12.7

### 🌐 Live map

View the world in your browser at [https://amor-server.tail1bfdb8.ts.net/](https://amor-server.tail1bfdb8.ts.net/).

[BlueMap](https://modrinth.com/plugin/bluemap) 5.31

### 🧙 Roles

There's one extra role, **trusted**. Ask `nicamoroh` if you want it. Everything else in the player sections of the Commands page is open to everyone. Admin commands are op only.

| Role | Commands |
|---|---|
| Trusted | `/fly`, `/tp <player>`, `/tphere <player>`, `/tppos <x> <y> <z>`, `/time set day`, `/weather clear` |

[LuckPerms](https://modrinth.com/plugin/luckperms) 5.5.95 + [Vault](https://www.spigotmc.org/resources/vault.34315/) 1.7.3

### 📅 Vanilla Refresh extras

Vanilla Refresh adds a day counter at the start of each day, a mob health display, readable clocks and compass hints, recovery coordinates and more.

| Command | What it does |
|---|---|
| `/function vanilla_refresh:_settings` | Turn Vanilla Refresh features on or off |

[Vanilla Refresh](https://modrinth.com/datapack/vanilla-refresh) 1.4.33

### 💬 Discord

Join our Discord here: [discord.gg/nwcshQEh9b](https://discord.gg/nwcshQEh9b). It's for chat, server status and console. `#feet-nation` is linked to Minecraft chat, `#toe-bot` posts when the server starts and stops, and `#mc-console` shows the server console.

| Command | What it does |
|---|---|
| `/discord` | Show the Discord invite and command help |
| `/discord link` | Get a 4-digit code, then DM it to the Allay bot on Discord to link your account |
| `/discord linked` | See which Discord account you're linked to |
| `/discord unlink` | Unlink your Discord account |

[DiscordSRV](https://modrinth.com/plugin/discordsrv) 1.30.6

### 🎙️ Voice chat

Proximity voice chat. You need the mod, which is in the client pack. People can hear you from about 48 blocks away, and you can make group chats too.

| Action | Key |
|---|---|
| Open the voice chat menu | `V` |
| Mute | `N` |

[Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) 2.6.28

### 🎭 Emotes

Use the emote wheel to pick an emote. You need the mod, which is in the client pack.

| Action | Key |
|---|---|
| Open the emote wheel | `J` |

[Emotecraft](https://modrinth.com/plugin/emotecraft) 3.6.0-b182

### ✨ Other server extras

| Extra | What it does | Commands and how |
|---|---|---|
| Sleep 4.5.2 | One player can sleep to skip the night, and the hotbar shows who is sleeping | Sleep in a bed |
| Durability Ping 1.1.20 | Get a ping when a tool drops to 10% durability | `/trigger duraPing` |
| Nether Portal Coords 1.1.19 | Shows the matching portal coordinates in chat | Automatic |
| Painting Picker 1.1.6 | Pick the painting you want | Use a stonecutter |
| More Mob Heads 2.21.0, Player Head Drops 1.1.19 and All Mob Heads V12.3 | Extra mob and player heads | Automatic |
| Skinful 2.1 | Hide or change how armor looks | `/trigger hide_armor`, `/trigger unhide_armor`, `/trigger change_visual_armor` |
| Spawn Animations 1.11.7 | Mobs play a spawn animation | Automatic |
| Dynamic Lights 1.4.7 | Light sources light up the area around you | Automatic |

## 🎒 Client pack mods

Want to know what the client pack adds? Here's what each mod does and how to use it. Install steps and the full mod list are on the [Client Pack](client-pack.md) page.

### 📊 My Action Bar: Enhanced

Shows your coordinates, facing direction, day count, time and weather in one small bar. It sits at the bottom above the hotbar and fades out when the server shows action bar messages like the day counter or durability warnings.

| Action | Key |
|---|---|
| Open settings | `'` or Mod Menu > My Action Bar |
| Hide or show the bar | Backtick key (the key left of `1`) |

[My Action Bar: Enhanced](https://modrinth.com/mod/my-action-bar-enchanced) 26.4.1.1

### 🗺️ Xaero's Minimap

Shows a small map in the corner with nearby players, mobs and waypoints.

| Action | Key |
|---|---|
| Open minimap settings | `Y` |
| Make a new waypoint | `B` |

[Xaero's Minimap](https://modrinth.com/mod/xaeros-minimap) 26.6.4

### 🌍 Xaero's World Map

Full-screen map that fills in as you explore. Death points show on the map too.

| Action | Key |
|---|---|
| Open the world map | `M` |
| Open the waypoint list | `U` |

[Xaero's World Map](https://modrinth.com/mod/xaeros-world-map) 1.47.5

### 🖱️ Mouse Tweaks

Makes inventory work faster. Drag stacks across slots, right-click drag to split items, scroll over slots to move items, and shift-drag whole rows. No setup needed.

[Mouse Tweaks](https://modrinth.com/mod/mouse-tweaks) 2.32

### 🧹 Tidy Pockets

Sorts your inventory and containers, refills your hotbar, and adds container buttons for deposit, restock and search.

| Action | Key |
|---|---|
| Sort your inventory or a container | Middle-click |
| Deposit matching items into nearby storage | `Z` |
| Lock a slot | Alt-click |

[Tidy Pockets](https://www.curseforge.com/minecraft/mc-mods/tidy-pockets) 1.4.2

### 🧱 Build Buddy

Shows a blueprint as a ghost build in your world and guides you block by block. It runs on your client only. Auto-placing is off by default and asks first on a server.

| Action | Key |
|---|---|
| Open the tool wheel | `[` |
| Show or hide ghosts | `;` |
| Undo | `,` |
| Redo | `.` |
| Mirror the build | `-` |
| Paste the build (creative) | `=` |
| Smart pick | `\` |
| Open the short lessons | `F7` |
| Toggle auto-placing | `F8` |
| Layer up or down | `Page Up` / `Page Down` |
| Remove the placement | `Delete` |

[Build Buddy](https://www.curseforge.com/minecraft/mc-mods/profets-build-buddy) 0.0.99

### 🔎 Zoomify

Hold `C` to zoom. Scroll while zoomed to change how far, and it works with the spyglass too.

| Action | Key |
|---|---|
| Zoom | Hold `C` (scroll while zoomed) |

[Zoomify](https://modrinth.com/mod/zoomify) 2.17.2

### 🎙️ Simple Voice Chat

Proximity voice chat. You need the mod, which is in the pack.

| Action | Key |
|---|---|
| Open the voice chat menu | `V` |
| Mute | `N` |

[Simple Voice Chat](https://modrinth.com/mod/simple-voice-chat) 2.6.28+26.4.1

### 🕺 Emotecraft

Pick an emote and dance. You need the mod, which is in the pack.

| Action | Key |
|---|---|
| Open the emote wheel | `J` |

[Emotecraft](https://modrinth.com/mod/emotecraft) 3.6.0-b182

### 👀 HUD info, visuals and ambience

- [Jade](https://modrinth.com/mod/jade): shows what block, mob or container you're looking at and its details.
- [AppleSkin](https://modrinth.com/mod/appleskin): shows hunger and saturation on the hunger bar, food values in tooltips, and how much food will heal.
- [Iris](https://modrinth.com/mod/iris): loads shader packs.
- [Continuity](https://modrinth.com/mod/continuity): connected textures for glass, bookshelves and more.
- [Entity Model Features](https://modrinth.com/mod/entity-model-features) and [Entity Texture Features](https://modrinth.com/mod/entitytexturefeatures): extra entity models and textures used by Fresh Animations and the Fresh packs.
- [LambDynamicLights](https://modrinth.com/mod/lambdynamiclights): held light sources light up the area around you.
- [Visuality](https://modrinth.com/mod/visuality): extra particles for slimes, charge, souls, water, hits, shiny armor and ores.
- [Distant Horizons](https://modrinth.com/mod/distanthorizons): renders distant terrain as simplified LODs so you can see much farther.
- [Snappy Blocks](https://www.curseforge.com/minecraft/mc-mods/snappy-blocks): bouncy block break, place and pickup effects.
- [Popping Leaves](https://www.curseforge.com/minecraft/mc-mods/popping-leaves): leaves pop away in a wave when a tree is cut down.
- [Let It Snow](https://www.curseforge.com/minecraft/mc-mods/let-it-snow): snow layers, icicles, footprints, breath, blizzard and aurora effects.
- [Having a Blast](https://www.curseforge.com/minecraft/mc-mods/having-a-blast): bigger explosion and debris effects.
- [Particle Rain](https://modrinth.com/mod/particle-rain) and [Cool Rain](https://modrinth.com/mod/coolrain): rain splash particles, plus extra rain and thunder sounds.
- [Presence Footsteps](https://modrinth.com/mod/presence-footsteps): more detailed footsteps.
- [Sound Physics Remastered](https://modrinth.com/mod/sound-physics-remastered): echoes, muffling and reverb for sounds.
- [3D Skin Layers](https://modrinth.com/mod/3dskinlayers): renders your outer skin layer in 3D.
- [Not Enough Animations](https://modrinth.com/mod/not-enough-animations): improves first-person and third-person animations.
- [Armor Stand Arms](https://modrinth.com/mod/armor-stand-arms): gives armor stands arms.
- [Chat Heads](https://modrinth.com/mod/chat-heads) and [Chat Animation](https://modrinth.com/mod/chatanimation): player heads and smooth chat animations.
- [Respackopts](https://modrinth.com/mod/respackopts): settings buttons for resource packs like Icons and the Fresh packs.

| Shader action | Key |
|---|---|
| Toggle shaders | `K` |
| Choose a shader pack | `I` |

### ⚡ Performance mods

- [Sodium](https://modrinth.com/mod/sodium), [Sodium Extra](https://modrinth.com/mod/sodium-extra) and [Reese's Sodium Options](https://modrinth.com/mod/reeses-sodium-options): the rendering engine, extra video settings and the settings screen for them.
- [Lithium](https://modrinth.com/mod/lithium): speeds up game logic.
- [FerriteCore](https://modrinth.com/mod/ferrite-core): lowers memory use.
- [ImmediatelyFast](https://modrinth.com/mod/immediatelyfast): speeds up immediate-mode rendering.
- [BadOptimizations](https://modrinth.com/mod/badoptimizations): small general performance tweaks.
- [Dynamic FPS](https://modrinth.com/mod/dynamic-fps): lowers FPS when the game window is not focused.
- [EntityCulling](https://modrinth.com/mod/entityculling): stops drawing entities you cannot see.

### 🔧 Libraries and dependencies

- [Fabric API](https://modrinth.com/mod/fabric-api): the base library most Fabric mods need.
- [Cloth Config](https://modrinth.com/mod/cloth-config) and [YACL](https://modrinth.com/mod/yacl): config screens used by other mods.
- [Fabric Language Kotlin](https://modrinth.com/mod/fabric-language-kotlin): Kotlin runtime used by Emotecraft.
- [Placeholder API](https://modrinth.com/mod/placeholder-api): placeholder support for server mods.
- [LibJF](https://modrinth.com/mod/libjf): shared library used by several Profet mods.
- [Mod Menu](https://modrinth.com/mod/modmenu): the mod list and config buttons in game.
- [Player Animation Library](https://modrinth.com/mod/player-animation-library): player animations used by Emotecraft.
