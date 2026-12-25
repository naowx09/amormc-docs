# 📦 Commands

Copy a command from the table and paste it in chat. Press `T` to open chat. Replace anything in `<angle brackets>` with a name or number. Anything in `[square brackets]` is optional.

## 🏠 Homes and teleports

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

## 💬 Chat

| Command | What it does |
|---|---|
| `/msg <player> <message>` | Send a private message |
| `/r <message>` | Reply to the last private message |
| `/me <action>` | Do an action in chat, like `/me waves` |
| `/afk` | Mark yourself as away |
| `/list` | See who's online |
| `/ignore <player>` | Ignore someone |
| `/help` | Show the command list |

## 🎉 Fun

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
| `/patpat` | Pet a mob or player |

To stand up from sitting, laying or crawling, press sneak or run the command again.

## 🧙 Trusted role

These only work if `nicamoroh` has given you the **trusted** role. Ask if you need it.

| Command | What it does |
|---|---|
| `/fly` | Turn flying on or off |
| `/tp <player>` | Teleport to a player |
| `/tphere <player>` | Bring a player to you |
| `/tppos <x> <y> <z>` | Teleport to coordinates |
| `/tpall` | Teleport everyone to you |
| `/time set day` | Set time to day. Also `night`, `noon`, `midnight`, or a number from 0 to 24000 (0 is sunrise, 13000 is sunset) |
| `/weather clear` | Make it sunny. Also `rain` and `thunder` |

The vanilla `/teleport`, `/time` and `/weather` commands work for trusted players too.

## 🎯 Target selectors

These are handy shortcuts you put after a command instead of typing a name. They work in any command that takes a player or entity.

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

| Command | What it does |
|---|---|
| `/skin` | Change your own skin |
| `/skins` | Open the skins GUI |
| `/skin url <url>` | Change your skin from a URL |

You can also change your skin the normal way on [minecraft.net](https://www.minecraft.net) or in the launcher. SkinsRestorer just lets you do it from in game.

## 👀 HUD, armor and other extras

| Command | What it does |
|---|---|
| `/trigger ch_toggle` | Turn the coordinates HUD on or off |
| `/trigger ch_help` | Open the coordinates HUD options |
| `/trigger duraPing` | Open the durability warning settings |
| `/trigger hide_armor` | Hide your armor visually |
| `/trigger unhide_armor` | Show your armor again |
| `/trigger change_visual_armor` | Pick how each armor piece looks |
| `/pets` | Open the EnhancedPets GUI |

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
