# Features & Commands

AmorMC is a survival server with lightweight QoL datapacks/plugins. Below is what changed from vanilla and the commands you'll actually use.

## Survival essentials (EssentialsX)

| Command | What it does |
|---|---|
| `/sethome [name]` | Save your current location as a home |
| `/home [name]` | Teleport to your home |
| `/delhome [name]` | Delete a home |
| `/tpa <player>` | Ask to teleport **to** another player |
| `/tpahere <player>` | Ask another player to teleport **to you** |
| `/tpaccept` / `/tpdeny` | Accept/decline a teleport request |
| `/spawn` | Teleport to the world spawn |
| `/back` | Return to your previous location (after teleport/death) |
| `/afk` | Mark yourself away |
| `/msg <player> <message>` | Private message (`/r` to reply) |
| `/list` | Who's online |

Home count limits, cooldowns and warmups are configured in `plugins/Essentials/config.yml` (admins). If a command says you don't have permission, ask an admin.

## Sitting & poses (GSit)

- `/sit` — sit where you are (or click a stair/slab/seat)
- `/lay` — lie down
- `/crawl` — crawl
- Stand up by sneaking/pressing the same key again.
- Also works by **right-clicking** stairs, slabs, carpets or beds where supported.

## Death graves (AxGraves)

When you die, your items are stored in a **grave** where you died instead of scattering. Return to the grave and break/interact with it to collect everything. (If you die again before collecting it, a new grave is made.)

## Waystones (KawaMood's Waystones)

- Waystones generate in **villages** (and are craftable late-game).
- Walk up and **interact** to activate a waystone you've discovered.
- Use the waystone interface to **teleport between discovered waystones** (free / XP cost depends on config; admin can adjust).
- The **Waystones RP 2.11** resource pack (included in the modpack) makes them look right.
- New waystones appear in newly generated chunks; existing terrain won't gain them.

## Small QoL features

| Feature | Source | How it works |
|---|---|---|
| **Right-click harvest** | HarvestMaster | Right-click fully grown crops to harvest and replant automatically |
| **Sleep** | Sleep plugin | Sleep in a bed to skip the night — the plugin handles how many players need to sleep |
| **Tree felling** | *TimberZ* — waiting for a 26.4 build | Not active yet |
| **Rollback / grief protection** | *CoreProtect* — waiting for a 26.4 build | Not active yet |
| **Durability Ping** | Vanilla Tweaks datapack | You get a warning sound/message when a tool drops to 10% durability (`/trigger duraPing` to configure) |
| **Nether Portal Coords** | Vanilla Tweaks datapack | Entering a portal shows the matching coordinates in the other dimension in chat |
| **Painting Picker** | Vanilla Tweaks datapack | Use a **stonecutter** on a painting to choose its variant |
| **Mob heads** | More Mob Heads + All Mob Heads | Mobs drop their head rarely; `AllMobHeads` adds many more |
| **Player head drops** | Vanilla Tweaks datapack | Killing a player drops their head with the killer's name |
| **Haul** | Haul datapack | Move items in bulk between shulker boxes/bundles and your inventory — see the *Haul* page on Modrinth for how to use it |
| **Skinful** | Skinful datapack | Visually hide armor pieces — see the *Skinful* page on Modrinth for the trigger/item usage |
| **Spawn Animations** | Spawn Animations datapack | Mobs play their spawn animation when they appear |
| **Dynamic Lights** | Dynamic Lights datapack | Holding a torch/light sources lights up the area around you |
| **Vanilla Refresh** | Vanilla Refresh datapack | A pile of small ambience and visual vanilla tweaks |
| **Sitting pets & petting** | PatPat | Right-click creatures to pet them (`/patpat` if configured) |
| **Enhanced pets** | EnhancedPets | Improves taming/caring for wolves, cats and other pets — see the *EnhancedPets* page on Modrinth for its commands/features |

## Voice chat (Simple Voice Chat)

- **Proximity voice** — normal speech is heard within **48 blocks**; whispering travels ~24 blocks.
- Press `V` to open the voice chat menu (mic activation, group chats, volumes). `N` mutes/unmutes by default.
- **Group chats** are enabled: create a group and invite players for unlimited-range chat.
- You need the **Simple Voice Chat mod** on your client (included in the modpack). Vanilla clients can still play — they just can't hear or talk.
- Voice goes over UDP port **15553** through playit.gg — if voice doesn't connect but the game does, tell an admin.

## Emotes (Emotecraft)

- Open the emote wheel with `J` (set in the modpack to avoid the `B` key conflict with Xaero's waypoint key).
- Keys can be changed in **Options → Controls → Key Binds** (category *Emotecraft*).
- Only players with the mod see your emotes; vanilla players just see you stand there.
- `B` = create a new waypoint; `U` = waypoint list (Xaero's Minimap).

## Map & screen QoL (modpack only)

- **Xaero's Minimap + World Map:** `M` world map, `U` waypoint list, `B` new waypoint, `Y` minimap settings.
- **Jade:** shows the block/entity you're looking at at the top of the screen.
- **Zoom:** `C` (hold) — rebind under Controls → Zoomify.
- **Shaders:** `K` toggles them, `I` opens the shader pack selection; or use **Options → Video Settings → Shader Packs**.
- **Chat:** player heads appear next to chat messages (Chat Heads) and chat animates in (Chat Animation).

## BlueMap (web map)

Open `http://192.168.68.60:8100` in a browser on the home network to see a live 3D overview of the world. It updates as chunks are explored.

## Admin/owner

The owner (`nicamoroh`) and moderators can use `/whitelist add <name>`, `/op`, `/kick`, `/ban`, `/time set`, etc. Ask them in chat if you need something.
