# AmorMC Changelog

This file is for us, it's not part of the docs site.

## 27 Dec 2026

- Docs: synced the latest Notion wording. Home page title is now Feet Nation (was Start Here), with the new welcome line, "Dipping your smelly toes" heading and intro, and the Feet Nation link labels on Install Minecraft and Features. Sidebar and Previous/Next labels now say Feet Nation.
- Docs: added an Admin link to the Admin Runbook in the public sidebar, under a new Admin section below Server.

## 26 Dec 2026

- Docs: reworked the default **Win95 Blue** theme to match classic Windows 95: teal desktop, beveled gray windows, navy title bar with window controls, W95FA pixel font (SIL OFL, `docs/assets/fonts/w95fa-LICENSE.txt`), navy headings, sunken fields and tables, raised gray buttons and classic blue underlined links.
- Docs: Win95 Blue now wraps each page section (H1 and every H2) in its own separate classic window on the teal desktop, with the Previous/Next buttons in a separate taskbar-style bar below. Other themes are unaffected (`win-section` uses `display: contents` outside Win95).
- Docs: added a fourth theme, **DS Menu**, inspired by the Nintendo DS home menu. Gray 32px DS square grid with 2px scanline bands behind the page, white grid sidebar, LCD scanline overlay, NitroDS pixel font, slate top bar, chunky dark-bordered panels, and dithered DS button textures on the sidebar tiles, section headers, page buttons and theme picker with DS colours (blue, orange, green, purple, yellow, slate). Available in the theme picker on the public docs and the admin runbook.
- Disabled the Haul datapack (`Haul-v2.0.1.zip` moved to `/home/amormc/minecraft/disabled-datapacks/`) because it conflicted with SimpleCarryOn: both used sneak + right-click with empty hands on filled containers. SimpleCarryOn replaces it and handles every container Haul did, plus more. Removed Haul from the Features page and Notion.
- Installed SimpleCarryOn 1.0.2 and tested it on Paper 26.4.1. Players sneak + right-click with empty hands to pick up blocks, chests with contents, animals and players, right-click to place, and sneak + right-click another animal to stack them. Everyone can use it by default; hostile mobs and `/carryon reload` are op only, spawners are disabled. Added it to Start Here, Features, Commands and the Admin Runbook, and mirrored the public pages to Notion.
- Server list styling: the MOTD in `server.properties` is now "Welcome to Feet Nation, may your feet always smell!" in a per-letter rainbow. The client pack's server entry name is now `§d§lFeet §a§lNation` (colored Feet Nation). Added a Client Pack FAQ row about the Distant Horizons G1 garbage collector warning and `-XX:+UseZGC`. Client pack v1.3.0 (48 mods, 21 resource packs, 3 shader packs) carries the colored server name; existing players need to re-add the server to see it.
- Client pack v1.2.0: 48 mods, 21 resource packs, 3 shader packs. Added the Icons v1.14 resource pack at the very top of the load order, plus Respackopts 26.4.1 and LibJF 26.4.3 so Icons, Animated Items and the Fresh packs get settings buttons. Updated the Client Pack page and mirrored it to Notion.
- Client pack v1.1.0: 46 mods, 20 resource packs, 3 shader packs. Added Profet's Snappy Blocks 1.1.1, Tidy Pockets 1.4.2, Let it Snow! 0.1.7, Popping Leaves 0.2.1, Build Buddy 0.0.99 and Having a Blast 1.0.0 (CurseForge-only, downloaded from the CurseForge CDN on import). Updated the Client Pack page (resource pack load order, counts and mods list) and mirrored it to Notion.
- Installed SkinsRestorer 15.12.7. `/skin`, `/skins` and `/skin url` are back.
- Gave everyone the fun commands: `/hat`, `/fireball`, `/lightning`, `/burn`, `/kittycannon`, `/beezooka` (plus GSit's `/bellyflop` and `/spin`).
- Docs: rewrote the pages in the friendly Feet Nation tone. Added a full Prism Launcher + Microsoft account + client pack walkthrough, the waystone crafting recipe picture from the old Notion, target selectors (`@p`, `@r`, `@a`, `@e`, `@s`), skins, weather/time and fun commands.
- Added a Commands page with copy-paste tables. Sidebar is now flat (no auto sub-headings) and grouped into Play (Start Here, Client Pack, Commands) and Server (Features & Reference). Commands have hover source tooltips, a "Who can use these" note per section, and Lucide copy buttons.
- Docs: resource pack list on Features is now an ordered list showing load order (top overrides bottom).
- Docs: Target selectors are now marked as op-only examples with the `minecraft:` prefix (plain `/give`, `/kill`, `/tp` go to EssentialsX and take player names). Removed `/tpall` from the trusted list because the role doesn't have `essentials.tpall`. Fixed the trusted note about `/teleport`, `/time` and `/weather`.
- Docs: Moved Target selectors into a new Admin commands (op only) section at the bottom of the Commands page and added the Notion admin table (op, gamemode, give, invisible item frame, anvil, seed, setspawn, setworldspawn, spawnpoint, locate, kill, god, Vanilla Refresh settings, waystone manager, waystone give, waystone reorder). Waystone types updated to all 10 in the datapack.
- Server fix: EssentialsX commands are op-only unless granted, so `default` players couldn't use `/home`, `/sethome`, `/tpa`, `/spawn`, `/back`, `/msg`, etc. Granted `default` the player commands (`essentials.home`, `sethome`, `sethome.multiple`, `delhome`, `renamehome`, `spawn`, `back`, `back.ondeath`, `tpa`, `tpahere`, `tpaccept`, `tpdeny`, `tpacancel`, `msg`, `me`, `afk`, `list`, `ignore`, `help`) plus `patpat.pet` and `skinsrestorer.player`. Default still doesn't have `/fly`, `/give`, `/god`, `/gamemode` or `/kill`. Updated the admin runbook.
- Docs: added a Pets section on the Commands page with the real EnhancedPets 1.4.1 commands (`/pets`, `/pets store`, `/pets withdraw`, `/pets station [radius]`, `/pets unstation`, `/pets target <player|mob>`, `/pets untarget`, aliases `/pet`, `/mypets`, `/ep`). Added `/pets reload` and `/petadmin <player>` to Admin commands. The old Notion pet table was mostly MyPet, which isn't installed on this server.
- Docs: added a Useful resources section on Features & Reference from the old Notion (Map, Building, Commands, Aesthetics). Updated the BlueMap link to the Tailscale Funnel URL, dropped the HuskHomes commands link (not installed), and replaced the old UUID converter link because it timed out with minecraftuuid.com.
- Docs: removed Docsify's clickable heading anchors. Headings are plain text now, and their IDs are still there so `?id=` section links still scroll.
- Docs: added a third theme, **VHS Blue**: flat VCR blue screen, white pixel text (VT323 body, Silkscreen headings), light gray title and highlight bars, white outline boxes. Available in the theme picker on the docs and the admin runbook.
- Docs: VHS Blue tweaks: added a subtle CRT scanline overlay across the page and switched the blue from `#000db5` to a calmer, deeper `#121f78`.
- Docs: reorganized the Admin Runbook. Day-to-day things come first (quick start, connecting, everyday commands, roles, in-game admin tools), then files, plugins, datapacks, backups and troubleshooting. Plainer wording, and the heavy permission and server details moved to the bottom as reference. Updated the admin sidebar to match.
- Docs: split the public docs into 6 pages. Install & Client Pack is now Install Minecraft (Prism, Microsoft account, Java) and Client Pack (download, import, controls, shaders, FAQ, full pack contents). Features & Reference is now Features (server features, roles, plugins, datapacks) and Resources (useful links). Updated the sidebar, prev/next page links and the admin runbook's client pack note.
- Installed DiscordSRV 1.30.6 with the existing **Allay** Discord bot. `#feet-nation` relays Minecraft chat, `#toe-bot` gets server started/stopped messages, `#mc-console` mirrors the console and runs admin console commands. Account linking uses `/discord link` (DM the 4-digit code to Allay). Bot token lives only in `plugins/DiscordSRV/config.yml`. Created a permanent invite for `#feet-nation` (`https://discord.gg/nwcshQEh9b`) and set it as `DiscordInviteLink`.
- Docs: added Discord sections to Start Here, Commands (`/discord`, `/discord link`, `/discord linked`, `/discord unlink`, `/discord broadcast`), Features (DiscordSRV plugin row and feature bullet) and the admin runbook (Discord bridge notes). Mirrored the changes to the Notion mirror.
- Created the `trusted` role in LuckPerms (fly, teleport, time, weather). Give it to someone with `/lp user <name> parent add trusted`. Documented on the Features page and in the admin runbook.
- BlueMap now has a permanent public link: https://amor-server.tail1bfdb8.ts.net/ (Tailscale Funnel). The link is on the docs Home page and Features page. The Cloudflare quick tunnel was removed.
- Removed the LAN address and LAN map link from the public Home page.
- Moved the Admin Runbook to its own unlisted page at `/admin/`. It's no longer linked from the public docs.
- Added the Coordinates HUD datapack (Vanilla Tweaks 1.2.20, MC 26.4). Your XYZ and the time show above your health bar again.
- Docs have a flat retro look now, with two themes: Win95 Blue (default) and Classic Mac. The theme picker is at the bottom of the sidebar.
- Rewrote the docs in normal casual language and got rid of all the em dashes.
- Cut the site down to 4 pages: Home, Client Pack, Features & Reference, Admin Runbook. The changelog is no longer on the site.

## 25 Dec 2026

- Fresh start. New Paper 26.4.1 server on fresh Debian 13 on the SSD. Old AMP server archived on D:.
- Plugins: EssentialsX + Chat + Spawn, GSit, AxGraves, HarvestMaster, Sleep, BlueMap, LuckPerms, Vault, Simple Voice Chat, Emotecraft, EnhancedPets, PatPat.
- Datapacks: Durability Ping, Nether Portal Coords, Painting Picker, More Mob Heads, Player Head Drops, All Mob Heads, Haul, KawaMood's Waystones + Waystones in Villages, Skinful, Vanilla Refresh, Spawn Animations, Dynamic Lights.
- Public address: `feetnation.playit.ooo`. Voice chat goes over UDP 15553.
- Client pack v1.0.0: 40 Fabric mods, 3 shader packs, 15 resource packs, configs and the server already added.
- Added the green guy server icon, docs site, admin runbook and daily backups at 04:00 (keeps 7).
