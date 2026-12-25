# 📥 Install & Client Pack

This page walks you through installing Minecraft, linking your Microsoft account and importing our client pack. The pack is optional: vanilla Minecraft 26.4.1 can join too. It just adds shaders, voice chat, emotes, a map and a bunch of visual upgrades.

## 1. Get Prism Launcher

Prism Launcher is a free launcher that keeps your Minecraft versions, mods, resource packs and accounts in one place. It's what we use, and it makes life way easier.

1. Head to [prismlauncher.org](https://prismlauncher.org) and download it. The Windows installer (`.exe`) or the Portable version (just extract and run) both work. Pick whichever you like.
2. Open it and finish the first-time setup.
3. Stuck? The official wiki is here: [Prism Launcher Wiki](https://prismlauncher.org/wiki/).

Feel free to use another launcher if you already have a favourite, but our pack is made for Prism.

## 2. 💌 Link your Microsoft account

AmorMC runs in online-mode, so you need to own Minecraft Java and sign in with the Microsoft account that owns it. Offline accounts can't join.

1. In Prism, click **Accounts** (top-right corner) then **Manage Accounts...**
2. Click **Add Microsoft**.
3. A browser window opens. Sign in with your Microsoft account and click **Allow** when it asks.
4. Go back to Prism. You should see your Minecraft username in the list. Click it to make sure it's selected.

No account yet? Grab Minecraft Java Edition from [minecraft.net](https://www.minecraft.net).

## 3. ☕ Let Prism handle Java

Prism can grab the right Java for you. Go to **Settings → Java** and make sure **Autodetect Java version** and **Auto-download Mojang Java** are both ON. It'll download Java 25 for Minecraft 26.4.1 all by itself. If you'd rather use your own Java, install Java 25 and point Prism to it.

## 4. 📦 Import the client pack

1. Download **`AmorMC-Client-Pack-1.0.0.mrpack`** from the [latest release](https://github.com/naowx09/amormc-docs/releases/latest).
2. In Prism, click **Add Instance**, go to the **Import** tab, click **Browse** and pick the file.
3. Give it a name (like `AmorMC`) and click **OK**. The pack already contains the configs, resource packs, shader packs, settings and server address. Prism will also download the 40 mods from Modrinth for you, so this step needs internet. Wait for it to finish.
4. Click **Launch**. The first launch can take 30 to 60 seconds while shaders compile. It's not stuck, promise!

## 5. ❓ Join the server

1. In game, open **Multiplayer**. `feetnation.playit.ooo` is already in the list. If it's not, click **Add Server** and enter `feetnation.playit.ooo`. Name it whatever you want.
2. Hit **Join**. If it says you're not whitelisted, ask `nicamoroh` to add your username.

## 🎮 Controls

| Action | Key |
|---|---|
| Voice chat menu / mute | `V` / `N` |
| Emote menu | `J` |
| World map / waypoint list / new waypoint | `M` / `U` / `B` |
| Toggle shaders / pick a shader pack | `K` / `I` |
| Hold to zoom | `C` |

You can change any of these in **Options → Controls → Key Binds**. Voice chat is proximity based, so you'll hear people within about 48 blocks. Group chats work too.

## ✨ Shaders and resource packs

- **Shaders:** go to **Options → Video Settings → Shader Packs**, pick **Complementary Reimagined**, **Complementary Unbound** or **BSL**, then hit Apply.
- **Resource packs:** already turned on and sorted for you (Bare Bones 26.3 plus add-ons, Fresh Animations, the Fresh food/flower/ore/painting packs, Waystones RP and more). In **Options → Resource Packs**, things higher up override things below. Bare Bones stays at the bottom as the base textures, with the add-ons stacked above it.

## 🔧 If something looks off

| Problem | What to do |
|---|---|
| Prism says some mods or packs have "no valid version" | They're tagged for 26.4, not 26.4.1. Leave **Disable unavailable mods** unchecked and click OK. |
| `B` opens waypoints instead of emotes | Emotes are on `J` in the pack. You can change it in Controls → Emotecraft. |
| Voice chat won't connect | Make sure the Simple Voice Chat mod is on. Some networks block UDP port 15553, so voice might not work there. |
| Game crashes when you launch | Check `instances/<instance>/minecraft/logs/latest.log`, make sure Java 25 is selected in Prism, or just import the pack again. |

Want the full list of mods, shader packs and resource packs with versions? It's at the bottom of [Features & Reference](features.md). When we update the pack, the new file shows up on the releases page.
