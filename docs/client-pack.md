# Client Pack

This is our ready-made Prism Launcher pack. It sets up Minecraft 26.4.1 with Fabric, 40 client mods, shader packs, resource packs and the server already in your list. It's optional though. Vanilla 26.4.1 still joins fine if you don't care about shaders or voice chat.

## How to install

1. Grab `AmorMC-Client-Pack-1.0.0.mrpack` from the [latest release](https://github.com/naowx09/amormc-docs/releases/latest).
2. Open Prism Launcher, click **Add Instance**, go to the **Import** tab, pick the file and confirm. Let it download everything (the mods come from Modrinth, so it needs internet).
3. Start the instance and open **Multiplayer**. `feetnation.playit.ooo` is already in the list.
4. If you can't join yet, ask `nicamoroh` to whitelist your username.

The first launch and first join can take 30 to 60 seconds while shaders compile. It's not stuck.

## Controls

| Action | Key |
|---|---|
| Voice chat menu / mute | `V` / `N` |
| Emote menu | `J` |
| World map / waypoint list / new waypoint | `M` / `U` / `B` |
| Toggle shaders / pick a shader pack | `K` / `I` |
| Hold to zoom | `C` |

You can change any of these in **Options → Controls → Key Binds**. Voice chat is proximity based, so you'll hear people within about 48 blocks. Group chats work too.

## Shaders and resource packs

- **Shaders:** go to Options → Video Settings → **Shader Packs**, pick **Complementary Reimagined**, **Complementary Unbound** or **BSL**, then hit Apply.
- **Resource packs:** already turned on and sorted for you (Bare Bones 26.3 plus add-ons, Fresh Animations, the Fresh food/flower/ore/painting packs, Waystones RP and more). In Options → Resource Packs, things higher up override things below. Keep Bare Bones near the top.

## If something looks off

| Problem | What to do |
|---|---|
| Prism says some mods or packs have "no valid version" | They're tagged for 26.4, not 26.4.1. Leave **Disable unavailable mods** unchecked and click OK. |
| `B` opens waypoints instead of emotes | Emotes are on `J` in the pack. You can change it in Controls → Emotecraft. |
| Voice chat won't connect | Make sure the Simple Voice Chat mod is on. Some networks block UDP port 15553, so voice might not work there. |
| Game crashes when you launch | Check `instances/<instance>/minecraft/logs/latest.log`, make sure Java 25 is selected in Prism, or just import the pack again. |

Want the full list of mods, shader packs and resource packs with versions? It's at the bottom of [Features & Reference](features.md#client-pack-contents). When we update the pack, the new file shows up on the releases page.
