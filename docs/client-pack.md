# Client Pack

Optional Prism Launcher modpack for AmorMC: **Minecraft 26.4.1 + Fabric Loader 0.20.1** with 40 client mods, shader packs, resource packs and the server pre-added. Vanilla 26.4.1 works too — this only adds client-side polish.

## Download & install

1. Download **`AmorMC-Client-Pack-1.0.0.mrpack`** from the [latest release](https://github.com/naowx09/amormc-docs/releases/latest).
2. Prism Launcher → **Add Instance → Import** → select the `.mrpack` → confirm and wait for it to download the mods from Modrinth.
3. Launch the instance → **Multiplayer** → `feetnation.playit.ooo` is already there.
4. Ask `nicamoroh` to whitelist your username if you haven't yet.

First launch/join can take 30–60 s while shaders compile — that's normal.

## Controls

| Action | Key |
|---|---|
| Voice chat menu / mute | `V` / `N` |
| Emote menu | `J` |
| World map / waypoints / new waypoint | `M` / `U` / `B` |
| Toggle shaders / shader menu | `K` / `I` |
| Zoom (hold) | `C` |

Rebind anything in **Options → Controls → Key Binds**. Voice chat is proximity (~48 blocks); group chats are on.

## Shaders & resource packs

- **Shaders:** Options → Video Settings → **Shader Packs** → pick *Complementary Reimagined*, *Complementary Unbound* or *BSL* → Apply.
- **Resource packs:** already enabled and sorted (Bare Bones 26.3 + add-ons, Fresh Animations, Fresh Flowers/Food/Discs/Ores/Paintings, Waystones RP and more). In Options → Resource Packs, higher = overrides lower; keep Bare Bones near the top.

## Common issues

| Problem | Fix |
|---|---|
| Prism warns some mods/packs have "no valid version" | They're tagged 26.4, not 26.4.1. Leave **Disable unavailable mods** unchecked → OK. |
| `B` opens waypoints, not emotes | Emotes are on `J` in the pack; change in Controls → Emotecraft. |
| Voice chat shows not connected | Make sure the Simple Voice Chat mod is enabled; some networks block UDP 15553. |
| Crash on launch | Check `instances/<instance>/minecraft/logs/latest.log`; update Java in Prism to 25; re-import the pack. |

Full version lists of mods, resource packs and shaders: [Features & Reference](features.md#client-pack-contents). For pack updates see the [Changelog](changelog.md).
