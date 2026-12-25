# 📦 Commands

Copy a command from the table and paste it in chat. Press `T` to open chat. Replace anything in `<angle brackets>` with a name or number. Anything in `[square brackets]` is optional.

Hover the little `?` next to a command to see where it comes from (EssentialsX, GSit, a datapack, etc). Each section has a **Who** note that tells you if everyone can use it or if it needs the **trusted** role. Nothing on this page needs op.

## 🏠 Homes and teleports

**Who can use these:** everyone. No role needed.

| Command | What it does |
|---|---|
| `/sethome [name]` <span class="src-tip" data-tip="From EssentialsX">?</span> | Save where you're standing as your home |
| `/home [name]` <span class="src-tip" data-tip="From EssentialsX">?</span> | Teleport to your home |
| `/delhome [name]` <span class="src-tip" data-tip="From EssentialsX">?</span> | Delete one of your homes |
| `/renamehome <old> <new>` <span class="src-tip" data-tip="From EssentialsX">?</span> | Rename one of your homes |
| `/spawn` <span class="src-tip" data-tip="From EssentialsX">?</span> | Teleport to world spawn |
| `/back` <span class="src-tip" data-tip="From EssentialsX">?</span> | Go back to where you were before your last teleport or death |
| `/tpa <player>` <span class="src-tip" data-tip="From EssentialsX">?</span> | Ask to teleport to another player |
| `/tpahere <player>` <span class="src-tip" data-tip="From EssentialsX">?</span> | Ask another player to teleport to you |
| `/tpaccept` <span class="src-tip" data-tip="From EssentialsX">?</span> | Accept a teleport request |
| `/tpdeny` <span class="src-tip" data-tip="From EssentialsX">?</span> | Decline a teleport request |

## 💬 Chat

**Who can use these:** everyone. No role needed.

| Command | What it does |
|---|---|
| `/msg <player> <message>` <span class="src-tip" data-tip="From EssentialsX">?</span> | Send a private message |
| `/r <message>` <span class="src-tip" data-tip="From EssentialsX">?</span> | Reply to the last private message |
| `/me <action>` <span class="src-tip" data-tip="From EssentialsX">?</span> | Do an action in chat, like `/me waves` |
| `/afk` <span class="src-tip" data-tip="From EssentialsX">?</span> | Mark yourself as away |
| `/list` <span class="src-tip" data-tip="From EssentialsX">?</span> | See who's online |
| `/ignore <player>` <span class="src-tip" data-tip="From EssentialsX">?</span> | Ignore someone |
| `/help` <span class="src-tip" data-tip="From EssentialsX">?</span> | Show the command list |

## 🎉 Fun

**Who can use these:** everyone. No role needed. Use the explosive ones kindly, no blowing up people's builds!

| Command | What it does |
|---|---|
| `/sit` <span class="src-tip" data-tip="From GSit">?</span> | Sit down where you are |
| `/lay` <span class="src-tip" data-tip="From GSit">?</span> | Lie down |
| `/crawl` <span class="src-tip" data-tip="From GSit">?</span> | Crawl on the ground |
| `/bellyflop` <span class="src-tip" data-tip="From GSit">?</span> | Belly flop onto a block |
| `/spin` <span class="src-tip" data-tip="From GSit">?</span> | Spin around! |
| `/hat` <span class="src-tip" data-tip="From EssentialsX">?</span> | Put the item in your hand on your head |
| `/fireball` <span class="src-tip" data-tip="From EssentialsX">?</span> | Throw a fireball |
| `/lightning` <span class="src-tip" data-tip="From EssentialsX">?</span> | Call lightning where you're looking |
| `/burn <player> <seconds>` <span class="src-tip" data-tip="From EssentialsX">?</span> | Set a player on fire for a bit |
| `/kittycannon` <span class="src-tip" data-tip="From EssentialsX">?</span> | Launch an exploding kitten |
| `/beezooka` <span class="src-tip" data-tip="From EssentialsX">?</span> | Shoot an exploding bee |
| `/patpat` <span class="src-tip" data-tip="From PatPat">?</span> | Pet a mob or player |

To stand up from sitting, laying or crawling, press sneak or run the command again.

## 🧙 Trusted role

**Who can use these:** only players with the **trusted** role. If a command here says you don't have permission, ask `nicamoroh` to give you the role with `/lp user <your name> parent add trusted`.

| Command | What it does |
|---|---|
| `/fly` <span class="src-tip" data-tip="From EssentialsX">?</span> | Turn flying on or off |
| `/tp <player>` <span class="src-tip" data-tip="From EssentialsX">?</span> | Teleport to a player |
| `/tphere <player>` <span class="src-tip" data-tip="From EssentialsX">?</span> | Bring a player to you |
| `/tppos <x> <y> <z>` <span class="src-tip" data-tip="From EssentialsX">?</span> | Teleport to coordinates |
| `/tpall` <span class="src-tip" data-tip="From EssentialsX">?</span> | Teleport everyone to you |
| `/time set day` <span class="src-tip" data-tip="From EssentialsX">?</span> | Set time to day. Also `night`, `noon`, `midnight`, or a number from 0 to 24000 (0 is sunrise, 13000 is sunset) |
| `/weather clear` <span class="src-tip" data-tip="From EssentialsX">?</span> | Make it sunny. Also `rain` and `thunder` |

The vanilla `/teleport`, `/time` and `/weather` commands work for trusted players too.

## 🎯 Target selectors

**Who can use these:** everyone. No role needed.

These are **vanilla Minecraft** shortcuts. You put them after a command instead of typing a name, and they work in any command that takes a player or entity (as long as you're allowed to run that command).

| Selector | Picks |
|---|---|
| `@p` | The nearest player |
| `@r` | A random player |
| `@a` | All players |
| `@e` | All entities in the world |
| `@s` | Yourself |

Examples:

| Command | What it does |
|---|---|
| `/give @p minecraft:diamond 1` | Give the nearest player a diamond |
| `/give @r minecraft:apple 1` | Give a random player an apple |
| `/say hi @a` | Say hi to everyone |
| `/tp @s 100 64 100` | Teleport yourself to those coordinates |
| `/kill @e[type=minecraft:creeper]` | Kill all loaded creepers (use carefully!) |

## 🎨 Skins

**Who can use these:** everyone. No role needed.

| Command | What it does |
|---|---|
| `/skin` <span class="src-tip" data-tip="From SkinsRestorer">?</span> | Change your own skin |
| `/skins` <span class="src-tip" data-tip="From SkinsRestorer">?</span> | Open the skins GUI |
| `/skin url <url>` <span class="src-tip" data-tip="From SkinsRestorer">?</span> | Change your skin from a URL |

You can also change your skin the normal way on [minecraft.net](https://www.minecraft.net) or in the launcher. SkinsRestorer just lets you do it from in game.

## 👀 HUD, armor and other extras

**Who can use these:** everyone. No role needed.

| Command | What it does |
|---|---|
| `/trigger ch_toggle` <span class="src-tip" data-tip="From the Coordinates HUD datapack">?</span> | Turn the coordinates HUD on or off |
| `/trigger ch_help` <span class="src-tip" data-tip="From the Coordinates HUD datapack">?</span> | Open the coordinates HUD options |
| `/trigger duraPing` <span class="src-tip" data-tip="From the Durability Ping datapack">?</span> | Open the durability warning settings |
| `/trigger hide_armor` <span class="src-tip" data-tip="From the Skinful datapack">?</span> | Hide your armor visually |
| `/trigger unhide_armor` <span class="src-tip" data-tip="From the Skinful datapack">?</span> | Show your armor again |
| `/trigger change_visual_armor` <span class="src-tip" data-tip="From the Skinful datapack">?</span> | Pick how each armor piece looks |
| `/pets` <span class="src-tip" data-tip="From EnhancedPets">?</span> | Open the EnhancedPets GUI |

## 🧭 Other things you can do

- **Waystones:** find one in a village, interact with it to activate it, then use it to travel to other waystones you've found. You can craft one too, see the recipe on the [Features](features.md) page.
- **Graves:** when you die your items go into a grave. Go back and break it to get everything back.
- **Crops:** right-click fully grown crops to harvest and replant them.
- **Sleep:** sleep in a bed to skip the night.
- **Pets:** right-click creatures (or Shift + right click) to pet them. EnhancedPets adds extra pet features, see `/pets`.
- **Voice chat:** press `V` to open the menu, `N` to mute. You need the mod (it's in the client pack). People can hear you from about 48 blocks away.
- **Emotes:** press `J` to open the emote wheel. You need the mod.
- **Map:** `M` opens the world map, `U` opens waypoints, `B` makes a new waypoint.
- **Shaders:** `K` toggles them, `I` picks a shader pack.
