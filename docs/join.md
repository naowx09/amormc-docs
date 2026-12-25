# How to Join AmorMC

## 1. You need

- **Minecraft: Java Edition** on PC, version **26.4.1** (the launcher's latest release).
- A **whitelisted username** — ask `nicamoroh` (the server owner) to whitelist your Minecraft username. Only whitelisted players can join.
- An internet connection. The server is reached through **playit.gg**, so no port forwarding is needed on your side.

## 2. Add the server

In Minecraft: **Multiplayer → Add Server** (or Direct Connection):

| Field | Value |
|---|---|
| **Server Address** | `feetnation.playit.ooo` |
| **Server Name** | `AmorMC` (anything you like) |

Because playit.gg publishes an SRV record, the port is found automatically. If your client ever fails to connect with the short address, use the explicit form:

```
feetnation.playit.ooo:57284
```

When you're on the same home network as the server PC, you can also use:

```
192.168.68.60:25565
```

## 3. Optional: install the client modpack

Vanilla 26.4.1 works fine. If you'd like **shaders, proximity voice chat, emotes, a nicer map and visual mods**, download our ready-made Prism modpack:

1. Go to the [latest release](https://github.com/naowx09/amormc-docs/releases/latest) and download `AmorMC-Client-Pack-1.0.0.mrpack`.
2. In **Prism Launcher**: *Add Instance → Import → select the `.mrpack`*, confirm, and wait for it to download the mods.
3. Launch the instance — the server is already in your multiplayer list.

Full details, controls and troubleshooting: [Client Modpack](client-modpack.md).

> Using a different launcher or setting things up manually? See [Client Mods & Packs](client-mods.md).

## 4. First-join checklist

- **Voice chat:** if you use the modpack, press `V` to open the voice chat menu; `N` mutes/unmutes. You should hear players within ~48 blocks.
- **Emotes:** press `J` (in the modpack; the default `B` clashes with Xaero's new-waypoint key). Type `/emote` if available, or check **Options → Controls → Key Binds → Emotecraft**.
- **Map:** `M` opens the Xaero world map; `U` opens the waypoint list; `B` places a waypoint.
- **Shaders:** **Options → Video Settings → Shader Packs** and pick *Complementary Reimagined*, *Complementary Unbound* or *BSL*.
- **Waystones:** look for waystones in villages; discover them and use them to fast-travel. The matching resource pack is already enabled in the modpack.

## 5. Rules & etiquette

- **Be kind.** No harassment, no slurs, no bigotry.
- **No griefing or stealing.** Build with respect; ask before building right next to someone.
- **PvP is opt-in.** Don't kill players who haven't agreed to it.
- **Don't share the address publicly.** It's whitelist-only; invite friends through the owner.
- **No cheating / hacked clients / x-ray / duping.** Minimaps, shaders and performance mods are fine.
- **Report bugs** to `nicamoroh` (or in the group chat) with what you were doing and roughly when.

## 6. If you can't connect

1. Check you're on **26.4.1** and your username is **whitelisted** (exact spelling, case-sensitive).
2. Try the full address `feetnation.playit.ooo:57284`.
3. Try the same-house address `192.168.68.60:25565` if you're on the home network.
4. Check `https://playit.gg` isn't blocked on your network / try another connection.
5. Still stuck? Message the owner — they can check the server log with `mc log`.
