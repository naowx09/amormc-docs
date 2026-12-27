# Admin Runbook

This is the private admin page for AmorMC. It's linked from the public docs sidebar, but not locked. Open it directly at `https://naowx09.github.io/amormc-docs/admin/`.

You don't need to know Linux to use this page. Most jobs are one command you can copy and paste. Keep passwords, SSH keys and the playit secret out of this page and out of the repo.

The sidebar is split into four groups: **Start here** for the basics, **Players & server** for roles, tools, files, plugins and datapacks, **Upkeep** for backups, updates, fixes and security, and **Reference** for links, facts and the full permission list.

## Quick start

The server is a small PC at home that runs without a monitor. You talk to it from your own PC over SSH (a text window into that PC).

1. **Connect:** open Tabby and click the **AmorMC server** profile, or open PowerShell and run `ssh amormc@192.168.68.60`. Your key logs you in, so there's no password.
2. **Check it's up:** `mc status`. You want `active (running)` and port `25565` listening.
3. **Put the game to sleep:** `mc stop`. It saves the world and shuts down nicely. Anyone online gets disconnected.
4. **Boot it again:** `mc start`. Wait about 30 seconds, then run `mc status` or watch `mc log`.
5. **Watch the log:** `mc log`. Press Ctrl+C to stop watching. The server keeps running.
6. **Back up before big changes:** `mc backup`.

You can also run `mc` commands straight from PowerShell, for example `ssh amormc@192.168.68.60 "mc status"`. The short forms below are for after you've SSH'd in.

| Command | What it does |
|---|---|
| `mc status` | Shows if the server is running and listening on port 25565 |
| `mc start` | Starts the server |
| `mc stop` | Saves and stops it nicely (waits up to 60 seconds) |
| `mc restart` | Stops, then starts |
| `mc log` | Shows the live log (Ctrl+C stops watching) |
| `mc console` | Lets you type console commands one after another (Ctrl+C exits) |
| `mc cmd "..."` | Sends one console command, for example `mc cmd "list"` |
| `mc backup` | Makes a backup right now |
| `map-url` | Prints the public map link |

Start, stop and restart use `sudo` behind the scenes. `amormc` can use sudo without a password because of `/etc/sudoers.d/90-amormc-setup`. Delete that file if you'd rather type your password, but then `mc start` and `mc stop` will ask for it.

### Turn the server PC off and on

Use this when you want to shut down the whole PC, not just Minecraft. From Tabby or PowerShell over SSH:

```bash
mc stop
```

Wait for it to finish saving and stopping the server, then run:

```bash
sudo poweroff
```

Your SSH session closes as the PC powers off. That is normal. Running `mc stop` first saves the world cleanly; `mc backup` before it is optional if you want a fresh backup.

To turn the PC back on, press the power button on the server PC. It cannot be started remotely unless Wake-on-LAN or a smart plug is set up. If you only want to restart Minecraft and leave the PC running, use `mc restart` instead.

## Connecting to the server

- **Tabby (easiest):** open the `AmorMC server` profile. It uses the key at `C:\Users\nicho\.ssh\id_ed25519`. Right-click the tab and pick WinSCP when you want to move files.
- **PowerShell:** run `ssh amormc@192.168.68.60`.
- **WinSCP:** connect to `192.168.68.60`, port 22, user `amormc`, with the same key or your server password. The server folder is `/home/amormc/minecraft`.
- **File Explorer:** the SSHFS-Win Manager mounts the server folder as `M:`.
- **If SSH is down:** plug a monitor and keyboard into the server PC and log in as `amormc` with the password you set when you installed Debian. If the network is down, check the Ethernet cable is in the `enp1s0` port and check the router.

## Everyday commands

Use `mc cmd "..."` from SSH for one command, or type the same command in game chat as an op. Replace anything in `<angle brackets>` with the real name, without the angle brackets.

| Job | Command |
|---|---|
| See who's online | `mc cmd "list"` |
| See who's whitelisted | `cat /home/amormc/minecraft/whitelist.json` |
| Let a friend join | `mc cmd "whitelist add <username>"` |
| Remove someone from the whitelist | `mc cmd "whitelist remove <username>"` |
| Make someone an op | `mc cmd "op <username>"` |
| Remove op | `mc cmd "deop <username>"` |
| Kick someone | `mc cmd "kick <username> <reason>"` |
| Ban someone | `mc cmd "ban <username> <reason>"` |
| Save the world right now | `mc cmd "save-all flush"` |
| Send a message to everyone | `mc cmd "say Restarting in 5 minutes"` |
| Run any other server command | `mc cmd "<command>"` |

- Use the exact Minecraft username, capitals included.
- "Not whitelisted" means add them to the whitelist. "Failed to verify username" usually means they don't own Minecraft Java. The server is online-mode, so real accounts only.
- Op means full power. Only op people you trust. The current ops are `nicamoroh` and `fluffehwuffeh`.
- Don't edit `whitelist.json` or `ops.json` by hand. Use the commands so the server updates them properly.

## Roles and permissions

Roles are handled by LuckPerms. Every player is in the `default` role automatically. Ops are separate. There's one extra role called `trusted`.

In plain words:

- **default (everyone):** homes (up to 3), `/spawn`, `/back`, `/tpa`, `/tpahere`, `/tpaccept`, `/tpdeny`, chat commands (`/msg`, `/r`, `/me`, `/afk`, `/list`, `/ignore`, `/help`), `/skin`, `/pets`, `/sit` and the fun commands (`/hat`, `/fireball`, `/lightning`, `/burn`, `/kittycannon`, `/beezooka`, `/bellyflop`, `/spin`).
- **trusted:** everything in default, plus `/fly`, `/tp`, `/tphere`, `/tppos`, `/time` and `/weather`.
- **ops:** everything, including the admin commands.

Give or take away the trusted role. From SSH, run:

```bash
mc cmd "lp user <username> parent add trusted"      # give trusted
mc cmd "lp user <username> parent remove trusted"   # take it away
mc cmd "lp user <username> info"                    # see someone's roles
```

In game chat as an op, type the same without `mc cmd`, with a leading slash, like `/lp user Steve parent add trusted`.

Good to know:

- EssentialsX commands are locked to ops unless their permission is given to a role. That's why `default` has all the player commands listed above. If you give everyone a new EssentialsX command later, grant its permission to `default` with `mc cmd "lp group default permission set <node> true"`.
- Prefer clicking to typing? Run `/lp editor` in game as an op and open the web link it prints.
- The full permission lists and handy node names are at the bottom of this page, under Permission reference.

## In-game admin tools

These are for ops in game chat.

**Waystones:**

- Give someone the waystone manager role: `/tag <player> add pk.waystones.manager`
- Give yourself a waystone: `/function pk_waystones:cmd/give/waystone/<type>`

  Types: `andesite`, `copper`, `deepslate`, `mossy`, `nether`, `prismarine`, `quartz`, `red_sand`, `sand`, `tuff`.
- Reorder the waystone menu: `/function pk_waystones:cmd/database/waystones/reorder {ids:[4,2,1,3]}`

  That example puts waystones 4, 2, 1 and 3 first and leaves the rest after.
- Waystones teleport with `minecraft:tp` inside the datapack because Paper's plain `/tp` loses `@s` inside functions. The patched line is in `blocks/waystone/use/gui/triggers/tp/group_tp.mcfunction`. If you update KawaMood's Waystones, reapply that one-line change (`run tp @s` to `run minecraft:tp @s`) to the new zip or teleporting breaks again. Backups: `backups/pk_waystones_V.3.6.2_mc_26.3.zip.bak-20261227-minecrafttp` and `plugins/Essentials/config.yml.bak-20261227-tp`.
- EssentialsX's `tp` command is disabled in `plugins/Essentials/config.yml` (`disabled-commands: - tp`) so it does not take over `/tp`.

**Pets:**

- `/petadmin <player>` opens another player's pet GUI.
- `/pets reload` reloads the EnhancedPets config.

**Chunky (chunk pre-generation):**

- `/chunky world <world>` picks the world (`world`, `world_nether` or `world_the_end`).
- `/chunky center <x> <z>` sets the center point, `/chunky radius <blocks>` sets the radius, then `/chunky start` begins.
- `/chunky pause` and `/chunky continue` pause or resume, `/chunky cancel` stops, and `/chunky progress` shows progress, rate and ETA.
- Chunky only generates chunks. It does not keep chunks loaded after players leave an area.

**Other admin commands:** `/op`, `/gamemode`, `/give`, `/anvil`, `/seed`, `/setspawn`, `/setworldspawn`, `/spawnpoint`, `/locate`, `/kill`, `/god`, `/function vanilla_refresh:_settings` and the invisible item frame command. The full copy-paste table is in the Admin commands section of the public [Guide page](https://naowx09.github.io/amormc-docs/#/commands).

**Selectors and `minecraft:`:** plain `/give` and `/kill` go to EssentialsX, which wants player names. For `@p`, `@r`, `@a`, `@e` or `@s`, use the vanilla version with the `minecraft:` prefix, like `/minecraft:give @p minecraft:diamond 1` or `/minecraft:kill @e[type=minecraft:creeper]`. `/tp` is vanilla now and works with selectors too. From SSH the console has no location, so use a name: `mc cmd "minecraft:give Steve diamond 1"`.

## Where the files are

Everything lives in `/home/amormc/minecraft` on the server. Use WinSCP or the `M:` drive to move files.

| Path | What it is |
|---|---|
| `/home/amormc/minecraft` | The server folder |
| `plugins/` | Plugin `.jar` files and each plugin's settings folder |
| `world/` | The main world. Datapacks go in `world/datapacks/` |
| `world_nether/`, `world_the_end/` | The Nether and the End |
| `logs/latest.log` | Log for the current session |
| `console.log` | Full server output, including crashes from before `latest.log` exists |
| `backups/` | Automatic and manual backups |
| `server.properties` | Main server settings |
| `paper.jar` | The server program itself |
| `jvm.args` | Java memory flags (`-Xms4G -Xmx8G` plus Aikar flags) |
| `eula.txt`, `server-icon.png` | Mojang's EULA and the server icon |
| `/usr/local/bin/mc` | The `mc` helper command |
| `/etc/systemd/system/` | Service files: `minecraft.service`, `playit.service`, `minecraft-backup.service`, `minecraft-backup.timer` |

Don't delete `console.in`. That's how `mc cmd` talks to the console.

## Plugins

Plugins are `.jar` files in `plugins/` that add features to the server. Each one also gets its own settings folder in there.

**Add a plugin:**

1. Find it on Modrinth, Hangar or SpigotMC. It must support Paper and Minecraft 26.4.x. A 26.4 build is usually fine on 26.4.1. Something that only goes up to 26.3 is not a safe bet. Check the page for dependencies too (Vault, LuckPerms, ProtocolLib and so on).
2. Run `mc backup`.
3. Run `mc stop`.
4. Drop the `.jar` into `/home/amormc/minecraft/plugins/` with WinSCP or `M:`. Don't rename it.
5. Run `mc start`, then `mc log`. You want to see `[PluginName] Enabling PluginName vX.Y` with no errors. Words like `Error`, `Exception`, `UnsupportedClassVersion` or `InvalidPluginException` mean the wrong version or a missing dependency. Remove the jar and start again.
6. Change settings in `plugins/<PluginName>/` if you need to, then run `mc restart`.
7. Test in game. Write the plugin, version and what it does into `docs/features.md`, and add a note to `CHANGELOG.md`.

**Update a plugin:** run `mc backup`, `mc stop`, upload the new jar, delete the old jar (two versions of the same plugin will fight), `mc start`, check `mc log`, test. If it breaks, put the old jar back and restore the old config from your backup if needed.

**Remove a plugin:** `mc stop`, delete its jar (and its settings folder if you want), `mc start`, then update the docs.

## Datapacks

Datapacks are zip files in `/home/amormc/minecraft/world/datapacks/` that add vanilla-style features.

- **Add or update:** run `mc backup`, copy the zip in (remove the old version when updating), `mc restart`, check `mc log` for `Failed to load function` errors, then run `mc cmd "datapack list"`.
- Some datapacks only show up in newly generated chunks (Waystones in Villages is one), so old areas might not change.
- Use `mc restart` instead of `mc cmd "reload"` when you add new zips. A restart is safer.
- If a datapack errors on startup, the log names the broken function. Remove that zip and update it.
- Keep `enable-command-block=true` in `server.properties` for KawaMood's Waystones, and `function-permission-level=3` for Sleep. Both are already set.

## Backups and restoring

**Automatic:** every day at 04:00 the server writes a backup to `/home/amormc/minecraft/backups/` named `backup-YYYYmmdd-HHMMSS.tar.gz`. It has the worlds, plugins, configs, `server.properties`, eula, ops and whitelist, but not BlueMap. It keeps the newest 7.

**Manual:** run `mc backup`. It's safe to run while the server is on.

**Off the server:** every so often, copy the `backups` folder to `D:\Backups\Minecraft-Server\<date>\` with WinSCP or `M:`. A backup on the same SSD won't help if the disk dies.

**Restore a backup:**

1. Run `mc stop`.
2. Move the broken worlds out of the way:
   ```bash
   cd /home/amormc/minecraft
   mv world world.broken-$(date +%Y%m%d-%H%M)
   mv world_nether world_nether.broken-$(date +%Y%m%d-%H%M)
   mv world_the_end world_the_end.broken-$(date +%Y%m%d-%H%M)
   ```
3. Extract the backup you want:
   ```bash
   tar -xzf backups/backup-YYYYmmdd-HHMMSS.tar.gz -C /home/amormc/minecraft
   ```
4. Run `mc start`, then `mc log`.
5. Check it in game. Once you're happy, delete the `world.broken-*` folders to free space.

Look inside an archive before restoring it with `tar -tzf backups/<file> | head`. If only one config broke, pull just that file: `tar -xzf backups/<file> plugins/Essentials/config.yml -C /home/amormc/minecraft`.

**Older files on your PC (`D:\Backups\Minecraft-Server`):**

- `amormc-backup-2026-12-25.tar` (20.65 GB): the old AMP world, 54 plugins and old backups
- `reinstall-bundle-2026-12-25.tar.gz` (384 MB): the old server and playit restore bundle
- `backup-20261225-*.tar.gz`: early backups of the fresh world

## When something breaks

Don't guess. Check these in order:

1. Is the server PC on and online? From your PC run `ping 192.168.68.60`, then try to connect with SSH.
2. Is Minecraft running? Run `mc status`. You want `active (running)` and port `25565` listening.
3. Read the log: `mc log`. For more lines, run `tail -n 120 /home/amormc/minecraft/logs/latest.log`. If the server died before writing `latest.log`, check `console.log` instead.
4. Find the errors:
   ```bash
   grep -iE "error|exception|failed|caused by" /home/amormc/minecraft/logs/latest.log | tail -30
   ```
5. Check space and memory: `df -h /` for disk, `free -h` for RAM, `uptime` for load.
6. Check the playit tunnel: `systemctl status playit --no-pager | tail -15`.
7. Try `mc restart`. If the problem comes back, it wasn't a random glitch.

### If friends can't connect but you can (restart playit)

Do this when the Minecraft server is working, but the public address `feetnation.playit.ooo` is not. Signs to look for:

- `mc status` says `active (running)` and port `25565` is listening.
- You can connect from home or the local network, but friends, or you through `feetnation.playit.ooo`, time out or get stuck on "Connecting".
- `systemctl status playit` looks active, but connections still don't reach Minecraft. Voice chat can stop for remote players at the same time.

That usually means the playit.gg agent is running, but its tunnel session has gone stale and is not forwarding traffic anymore. Restarting playit reconnects the agent and opens the tunnel again. It does not restart Minecraft, and it is separate from `mc restart`.

In Tabby (or PowerShell with SSH):

```bash
sudo systemctl restart playit
```

Wait about 10 seconds, then check it:

```bash
systemctl status playit --no-pager | tail -15
```

You should see `active (running)` and the TUNNELS lines with `feetnation.playit.ooo` pointing to `127.0.0.1:25565` and the voice tunnel `listened-combustion.tun.ply.gg:15553`. Then try joining again. Players already connected through the public tunnel drop briefly while playit restarts; players on the local network are not affected.

If it still fails after the restart, check the playit.gg dashboard under the `naowx09` account and check whether the playit agent has an update. This happened on 27 Dec 2026: Minecraft answered on `127.0.0.1:25565`, but `feetnation.playit.ooo` timed out until `playit` was restarted.

**Common problems:**

| Problem | What to try |
|---|---|
| Friends can't connect but you can | Check the playit tunnel with `systemctl status playit`. It should list `feetnation.playit.ooo ... => 127.0.0.1:25565`. Restart it with `sudo systemctl restart playit`, wait 10 seconds, then check the TUNNELS lines and try joining again. See "If friends can't connect but you can (restart playit)" above for when and why. |
| "Not whitelisted" or "Failed to verify username" | Add them with `mc cmd "whitelist add <Name>"`. "Failed to verify" usually means they don't own Minecraft Java. |
| Server won't start | Read `console.log` and `latest.log`, and run `systemctl status minecraft`. If it started right after adding a plugin, remove that jar and start again. |
| Starts, then crashes a few seconds later | Read the crash log. Remove the newest plugin first. If the world seems corrupt, restore the last good backup. |
| Server is laggy | Check `mc log` for "Can't keep up", and check `free -h` and `df -h`. Run `top` to see what's hogging the CPU. Lower `view-distance` or `simulation-distance` in `server.properties` if needed. |
| Voice chat not working | The log should say `Successfully connected to voice chat` when someone joins. Check `systemctl status playit` lists the UDP 15553 tunnel. Check `plugins/voicechat/voicechat-server.properties` has `port=15553` and `voice_host=listened-combustion.tun.ply.gg:15553`. The client mod must be 2.6.28. |
| Emotes won't open | The player needs Emotecraft and Player Animation Library. In our pack the emote key is `J`, because `B` is Xaero's waypoint key. |
| Waystones missing or erroring | Make sure `enable-command-block=true` in `server.properties`. Both `pk_waystones` and `waystones_in_villages` must be in `world/datapacks/`. Old villages won't get new waystones. If teleporting says `No entity was found` after updating KawaMood's Waystones, reapply the `minecraft:tp` patch to `group_tp.mcfunction`. |
| BlueMap isn't working | Check `accept-download: true` in `plugins/BlueMap/core.conf`. The log should say `WebServer bound ... 8100`. At home try `http://192.168.68.60:8100`. For the public link check `sudo tailscale funnel status` and `systemctl status tailscaled`. |
| Datapack error on startup | The log names the broken function. Remove that zip and update it. |
| Permission denied when editing files | The file is owned by root. Run `sudo chown -R amormc:amormc /home/amormc/minecraft`. |
| Disk full | Run `df -h /` to confirm. Run `du -sh /home/amormc/minecraft/*` to see which folders are big. Copy backups to your PC before deleting old ones. |
| Client crashes when launching | It's a client pack problem. Check `logs/latest.log` or `crash-reports` in the Prism instance. Remove the newest mod or re-import the pack. |
| The server PC won't turn on | Hardware problem. Your backups on D: let you rebuild on another machine (see the bottom of this page). |

If you want to dig deeper, these only read things and don't change anything:

```bash
systemctl status minecraft playit --no-pager
journalctl -u minecraft -n 50 --no-pager
journalctl -u playit -n 40 --no-pager
ss -tlnp | grep -E ':25565|:8100'
ss -lunp | grep ':15553'
df -h / ; free -h ; uptime
ls -lt /home/amormc/minecraft/logs | head
tail -n 100 /home/amormc/minecraft/logs/latest.log
```

## Updating Paper

Paper is the server program (`paper.jar`). Do this when you have 10 quiet minutes and nobody is online.

1. Run `mc backup`.
2. Check your version: `cat /home/amormc/minecraft/paper-version.txt`. New builds are on papermc.io/downloads/paper, or run:
   ```bash
   curl -s https://fill.papermc.io/v3/projects/paper/versions/26.4.1/builds | head -c 1200
   ```
   Each build shows a download URL and a sha256 checksum.
3. Run `mc stop`.
4. Go to the server folder and keep the old jar:
   ```bash
   cd /home/amormc/minecraft
   cp paper.jar paper.jar.bak-$(date +%Y%m%d)
   ```
5. Download and swap in the new one:
   ```bash
   curl -fsSL -o paper.jar.new "<download url>"
   echo "<sha256>  paper.jar.new" | sha256sum -c -
   mv paper.jar.new paper.jar
   ```
6. Run `mc start`, then `mc log`. Wait for `Done (...)!` and check there are no plugin errors.
7. Save the new version name: `echo 'Paper X.Y.Z build N' > paper-version.txt`.
8. Join and check the game, map and voice. If it's broken:
   ```bash
   mc stop; cp paper.jar.bak-YYYYMMDD paper.jar; mc start
   ```
9. If the Minecraft version changed (for example 26.4 to 26.5), you'll need a new client pack release too (see below).

Never swap `paper.jar` while the server is running.

## Internet links and map

These two services give the server its public addresses. They run on their own and start with the PC.

**playit.gg (game address and voice):**

- Runs as `amormc` through `playit.service`. Its login is in `/home/amormc/.config/playit_gg/playit.toml`. Keep that file private.
- Tunnels are managed at playit.gg under the `naowx09` account. The `mc server` tunnel is `feetnation.playit.ooo` sending to `127.0.0.1:25565`. The voice tunnel is `listened-combustion.tun.ply.gg:15553` sending to `127.0.0.1:15553` (UDP).
- If you change the voice tunnel domain in playit, update `plugins/voicechat/voicechat-server.properties` (`port=15553` and `voice_host=<new host>:15553`), then run `mc restart`.
- Restart the agent with `sudo systemctl restart playit`, then check the TUNNELS lines in `systemctl status playit`. Do this when the server is up and reachable locally, but the public address times out because the tunnel went stale. See "If friends can't connect but you can (restart playit)" under When something breaks for the full check.

**BlueMap public link (Tailscale Funnel):**

- playit's free plan only allows UDP for custom tunnels, so the web map uses Tailscale Funnel instead. It gives a permanent HTTPS link.
- Tailscale runs as `tailscaled.service`, logged in under the `naowx09` account as `amor-server` (Tailscale IP `100.113.25.115`). Funnel sends `https://amor-server.tail1bfdb8.ts.net/` to `http://127.0.0.1:8100`. Tailscale handles the HTTPS certificate.
- Check it with `map-url` or `sudo tailscale funnel status`.
- If the serve config gets lost: `sudo tailscale funnel --bg --yes 8100`. To turn it off: `sudo tailscale funnel --https=443 off`.
- The link stays the same across restarts and reboots. It only changes if you rename the machine or delete the tailnet.
- If Tailscale needs logging in again: run `sudo tailscale up --hostname=amor-server`, open the link it prints in a browser and approve.
- At home, `http://192.168.68.60:8100` also works. The old Cloudflare tunnel was removed.

**Discord bridge (DiscordSRV):**

- The Discord bot is **Allay**. Its token lives in `plugins/DiscordSRV/config.yml` (`BotToken`). Keep that file private and never commit it.
- Channels are set in the same file: `Channels: {"global": "<#feet-nation id>", "status": "<#toe-bot id>", "join": "<#toe-bot id>", "leave": "<#toe-bot id>"}` and `DiscordConsoleChannelId: "<#mc-console id>"`. The server ID is not needed in the config.
- `#feet-nation` relays chat both ways. `#toe-bot` gets the server start/stop, join and leave messages. `#mc-console` mirrors the console and runs console commands. The `join` and `leave` keys send those messages to the same channel without moving chat out of `#feet-nation`.
- Keep `#mc-console` locked down. Anyone who can send messages there can run console commands as the server. Right now only administrators can send there; the `⛏️ Mine All Day` role can view it but not send.
- To change the config: `mc stop`, edit `plugins/DiscordSRV/config.yml`, then `mc start` (some settings work with `/discord reload`, but token and channel changes are safest with a restart).
- After a restart, check `mc log` for `[DiscordSRV] [JDA] Login Successful!`, `Connected to WebSocket`, and `Console forwarding assigned to channel ...`.
- Allay has Administrator in Discord for simplicity. If the token ever leaks, reset it in the Discord Developer Portal and put the new token in `BotToken`.
- `DiscordInviteLink` is set to the permanent invite `https://discord.gg/nwcshQEh9b` for `#feet-nation`. To revoke it, delete the invite in Discord (Server Settings → Invites) and paste a new link here.
- Account linking: players run `/discord link` in game, then DM the 4-digit code to the Allay bot. `/discord linked` checks it and `/discord unlink` removes it. DiscordSRV's `discordsrv.player` permission is on by default for everyone; staff commands like `/discord broadcast`, `/discord reload` and `/discord debug` need `discordsrv.admin` (op only).

**Carry plugin (SimpleCarryOn):**

- Jar: `plugins/SimpleCarryOn-1.0.2.jar`. It's tagged up to 26.3 but loads and runs clean on Paper 26.4.1. If a future Paper update breaks it, check Modrinth for a newer build.
- Config: `plugins/SimpleCarryOn/config.yml`, messages in `plugins/SimpleCarryOn/lang/`. After editing the config, run `mc cmd "carryon reload"` (no restart needed).
- How it works: sneak + right-click with empty hands to pick up a block or container, right-click a block to put it down. Players can run `/carryon toggle` and `/carryon drop` (alias `/sco`).
- Entity pickup is turned off: `entities.enabled: false` in `plugins/SimpleCarryOn/config.yml` (backup `config.yml.bak-20261227-entities`). That leaves carrying to chests, containers and other blocks with contents, and stops Shift + right-click on a mob from fighting PatPat. To allow mob carrying again, set `entities.enabled: true` and run `mc cmd "carryon reload"`; expect PatPat and SimpleCarryOn to both trigger on Shift + right-click.
- Defaults: all players can carry blocks (`simplecarryon.use`, `simplecarryon.pickup.blocks`, `simplecarryon.toggle` and `simplecarryon.drop` are true by default). Spawners are off in the config (`blocks.allow-spawners: false`).
- Carried blocks keep their inventories. Beds, doors, portals and command blocks are blacklisted. `on-death: PLACE` puts what you're carrying down where you died, and the hotbar slot is locked while carrying.
- To limit carrying to a role, for example trusted: `mc cmd "lp group default permission set simplecarryon.use false"`, then give trusted `simplecarryon.use`, `simplecarryon.pickup.blocks`, `simplecarryon.toggle` and `simplecarryon.drop` with `mc cmd "lp group trusted permission set <node> true"`.

## Docs and client pack

- The docs source is in `E:\00 Nicamoroh\03 Resources\02 Games\Minecraft\AmorMC-Docs`. Edit the markdown in `docs/`, or edit directly on GitHub.
- To publish:
  ```powershell
  cd "E:\00 Nicamoroh\03 Resources\02 Games\Minecraft\AmorMC-Docs"
  git add .
  git commit -m "docs: what changed"
  git push
  ```
  GitHub Pages updates in about a minute. If the site looks old, wait a couple minutes or hard refresh with Ctrl+F5.
- **Client pack changes:** update the Prism instance, rebuild the `.mrpack`, attach it to a new GitHub release, and update the version numbers in `client-pack.md` (the Pack contents section) and `CHANGELOG.md`. Bump the version (1.0.1, 1.1.0 and so on) every time anything in the pack changes.
- Keep the versions in the docs in sync with what's actually installed.
- **Notion mirror formatting (don't undo):** every page uses a 25/75 two-column layout with the Navigation callout, gray heading backgrounds, red inline links, the Client Pack Shader packs and Resource packs lists as code blocks, and manually fitted table widths. Notion's API cannot set page full width, table widths or column widths. When syncing content later, patch the existing blocks and tables in place instead of clearing and rebuilding a page, otherwise the tables lose their fitted widths and have to be resized by hand again.

## Security

- Your SSH key is at `C:\Users\nicho\.ssh\id_ed25519`. It's basically the keys to the server. Look after it and don't put it in shared folders or the repo.
- You only need the server password for the physical console and `sudo`. Later, you can turn off SSH password login: set `PasswordAuthentication no` in `/etc/ssh/sshd_config` and restart SSH with `sudo systemctl restart ssh`. Test a new key login first.
- `/etc/sudoers.d/90-amormc-setup` lets `amormc` use sudo without a password. That's what lets `mc start` and `mc stop` work without asking. Delete it if you'd rather type your password each time.
- Never put `playit.toml`, the Discord bot token, `.ssh/` or passwords on GitHub or in these docs. This page has no secrets in it, keep it that way.
- Update the OS now and then: `sudo apt update && sudo apt upgrade -y`, then `sudo reboot` in a quiet moment. The server comes back by itself in about 50 seconds.

## Normal quirks

Things that look wrong but are fine:

- **Prism update warnings** about mods or resource packs having no valid version: they're tagged for 26.4, not 26.4.1. Leave "Disable unavailable mods" unchecked and click OK.
- **Voice chat log** says `Incompatible version 26.4.1.build.90-beta ... falling back to Spigot API compatibility mode`. Voice still works on this beta Paper build.
- **`mc status` journal warning:** already fixed by adding `amormc` to the `systemd-journal` group.
- **First join with shaders** can take 30 to 60 seconds while chunks and shaders load. The timeout line in the log is normal.
- **Xaero's minimap** uses `B` for a new waypoint. Emotecraft is on `J` in the client pack, and My Action Bar settings are on `'`.
- **Coordinates HUD datapack is disabled.** It wrote to the action bar every tick and hid the Vanilla Refresh day counter, Durability Ping and other action bar messages. Leave it disabled. The client pack shows coords, facing, day count, time and weather with My Action Bar instead.
- **Build Buddy keys are remapped in the client pack** so they do not clash with voice chat, Emotecraft, Xaero or Tidy Pockets: `[` tool wheel, `;` show or hide ghosts, `,` / `.` undo and redo, `F7` lessons, `F8` auto-place. The pack stores these in `options.txt`.
- **PatPat needs its client mod.** The server runs LopyMine's PatPat plugin `plugins/patpat-plugin-1.2.5.jar`, which is a packet relay. Players need `PatPat-1.3.3+26.4+fabric.jar` in the client pack to see and trigger pats. Players pat with Shift + right-click. SimpleCarryOn entity pickup is disabled so it only handles blocks and does not clash. Plugin config is `plugins/PatPatPlugin/config.json`; the old standalone PatPat Plugin by Jorget_ jar and config are backed up in `backups/PatPat-1.0.1.jar.bak-20261227` and `backups/PatPatPlugin-jorget-config-20261227/`.
- **Sleep** needs `function-permission-level=3` in `server.properties`. It's set.
- **KawaMood's Waystones** needs `enable-command-block=true`. It's set. Its teleport function is patched to use `minecraft:tp` so Paper's `/tp` wrapper does not drop `@s`; keep that patch when updating the datapack.
- **BlueMap** needs `accept-download: true` in `plugins/BlueMap/core.conf`. It's set. It just means BlueMap may download Mojang's client jar to draw the map.
- **The old 1 TB HDD is gone.** It was failing (bad sectors and read errors). Don't put data back on it. The 128 GB SSD is healthy.

## Server facts

| Thing | Value |
|---|---|
| Machine | Old Xeon E5-2620, 32 GB RAM, headless Debian 13.8 on the 128 GB SSD. The old 1 TB HDD was failing and has been removed. |
| LAN IP | `192.168.68.60` (interface `enp1s0`, cable is in the add-in Intel NIC) |
| SSH user | `amormc` (key login from your PC, has sudo) |
| Server folder | `/home/amormc/minecraft` |
| Server software | Paper 26.4.1 build 90 (`paper.jar`), Java 25 |
| Memory | `jvm.args` has `-Xms4G -Xmx8G` plus Aikar flags |
| Services | `minecraft.service` (game), `playit.service` (tunnels), `tailscaled.service` (map link), `minecraft-backup.timer` (daily at 04:00) |
| Map link | https://amor-server.tail1bfdb8.ts.net/ (Tailscale Funnel, permanent). `map-url` also prints it. |
| Ports | TCP 25565 (game), TCP 8100 (BlueMap), UDP 15553 (voice) |
| Public address | `feetnation.playit.ooo` (SRV record points to port 57284). Fallback: `feetnation.playit.ooo:57284` |
| Voice tunnel | `listened-combustion.tun.ply.gg:15553` forwards to `127.0.0.1:15553` (UDP) |
| Backups | `/home/amormc/minecraft/backups/backup-YYYYmmdd-HHMMSS.tar.gz`, keeps 7. Copies on your PC in `D:\Backups\Minecraft-Server\` |
| playit secret | `/home/amormc/.config/playit_gg/playit.toml`. Never share this file. |
| Server icon | `/home/amormc/minecraft/server-icon.png` (64x64 PNG). Swap it, then run `mc restart`. |

**Server list look:** the MOTD in `server.properties` (`motd=`) is the rainbow "Welcome to Feet Nation, may your feet always smell!" line. Each letter has its own `§x§R§R§G§G§B§B` hex color code, so it's a long line, edit it carefully and run `mc restart` after. The top line ("Feet Nation") does not come from the server; it's the server entry name in each player's `servers.dat`. In the client pack it's styled as `§d§lFeet §a§lNation`; existing players have to delete and re-add the server to see the colored name.

## Permission reference

You only need this when you're making new roles or fixing "no permission" problems. Day to day, you can skip it.

**Current groups:**

- `default`: everyone. Has the EssentialsX player commands: `essentials.home`, `essentials.sethome`, `essentials.sethome.multiple`, `essentials.delhome`, `essentials.renamehome`, `essentials.spawn`, `essentials.back`, `essentials.back.ondeath`, `essentials.tpa`, `essentials.tpahere`, `essentials.tpaccept`, `essentials.tpdeny`, `essentials.tpacancel`, `essentials.msg`, `essentials.me`, `essentials.afk`, `essentials.list`, `essentials.ignore`, `essentials.help`. Also `skinsrestorer.player`, and the fun commands `essentials.hat`, `essentials.fireball`, `essentials.fireball.*`, `essentials.lightning`, `essentials.burn`, `essentials.kittycannon`, `essentials.beezooka`. GSit's sit/lay/crawl/bellyflop/spin, EnhancedPets' `enhancedpets.use` and SimpleCarryOn's use, pickup, toggle and drop permissions are default true on their own. `essentials.sethome.multiple` gives 3 homes because `sethome-multiple.default: 3` in `Essentials/config.yml`.
- `trusted`: `essentials.fly`, `essentials.tp`, `essentials.tphere`, `essentials.tppos`, `essentials.time`, `essentials.time.set`, `essentials.time.add`, `essentials.weather`, `minecraft.command.teleport`, `minecraft.command.time`.
- Ops: `nicamoroh` and `fluffehwuffeh` (from `ops.json`). Ops can run every `/lp` command in chat.
- `default` does NOT have `/fly`, `/give`, `/god`, `/gamemode` or `/kill`.

**Handy LuckPerms commands:**

```bash
mc cmd "lp user Steve parent add trusted"       # give trusted
mc cmd "lp user Steve parent remove trusted"    # take it away
mc cmd "lp group trusted permission set essentials.fly true"
mc cmd "lp group trusted permission unset essentials.fly"
mc cmd "lp creategroup moderator"               # make a new role
mc cmd "lp group moderator parent add trusted"  # make it inherit trusted
mc cmd "lp user Steve info"                     # see someone's roles
mc cmd "lp group trusted permission info"       # list a group's permissions
```

In game chat as an op, the same commands work with a leading slash (`/lp ...`).

**Common permission nodes for new roles:**

| Thing | Node |
|---|---|
| Fly | `essentials.fly` |
| Teleport to players or coordinates | `essentials.tp`, `essentials.tphere`, `essentials.tppos`, `minecraft.command.teleport` |
| Time | `essentials.time`, `essentials.time.set`, `essentials.time.add`, `minecraft.command.time` |
| Weather | `essentials.weather` |
| Player basics (homes, spawn, tpa, chat) | See the `default` list above |
| Gamemode | `essentials.gamemode`, `minecraft.command.gamemode` |
| Heal / feed | `essentials.heal`, `essentials.feed` |
| Vanish | `essentials.vanish` |
| God mode | `essentials.god` |
| Kick / ban / mute | `essentials.kick`, `essentials.ban`, `essentials.unban`, `essentials.tempban`, `essentials.mute` |

If a command says "You do not have permission", run `mc cmd "lp verbose on"`, try the command in game, read what LuckPerms prints in the log, then run `mc cmd "lp verbose off"`.

**Why some commands need `minecraft:`:** EssentialsX takes over `/give`, `/kill`, `/time` and `/weather`. Those versions expect player names, not `@p`, `@r`, `@a`, `@e` or `@s`. For selectors, ops use the vanilla versions with the prefix, like `/minecraft:give @p minecraft:diamond 1` or `/minecraft:kill @e[type=minecraft:creeper]`. `/tp` is vanilla now because EssentialsX's `tp` is disabled, so `/tp @s` works directly. From SSH, use a player name: `mc cmd "minecraft:give Steve diamond 1"`. Trusted players only have `minecraft.command.teleport` and `minecraft.command.time` from vanilla, so `/tp` and `/minecraft:time` work for them, but `/minecraft:give` and `/minecraft:kill` are op only.

**Skins:** skins come from Mojang automatically because the server is in online-mode. SkinsRestorer 15.12.7 is also installed so players can change their skin in game with `/skin`, `/skins` and `/skin url <url>`.

## Rebuilding from zero

If the SSD or OS dies, install Debian 13 with SSH server and standard utilities, no desktop, and make the user `amormc`. Then restore `D:\Backups\Minecraft-Server\2026-12-25\reinstall-bundle-2026-12-25.tar.gz`. It has `minecraft/`, `mc`, the systemd units, playit files and config, SSH `authorized_keys` and the sudoers file. Install `openjdk-25-jre-headless`, restore the files, enable `minecraft.service`, `minecraft-backup.timer` and `playit.service`, then start. The full old world is in `amormc-backup-2026-12-25.tar` on D: too.

**Quick checklist:**

1. Debian 13.8 netinst USB (Rufus, GPT/UEFI). Pick interface `enp1s0`, hostname `amormc`, leave root password blank, user `amormc`, guided install on the whole disk. Uncheck the desktop. Check SSH server and standard system utilities.
2. Install `openjdk-25-jre-headless` and `smartmontools`.
3. Copy `minecraft/` to `/home/amormc/minecraft`. Put `mc` in `/usr/local/bin/mc`. Copy the units to `/etc/systemd/system/`. Put playit in `/opt/playit` and `/usr/local/bin/playit`, and the config in `~/.config/playit_gg/playit.toml`.
4. Run `sudo systemctl daemon-reload; sudo systemctl enable --now playit minecraft minecraft-backup.timer`.
5. Restore `~/.ssh/authorized_keys` and `/etc/sudoers.d/90-amormc-setup`. Add `amormc` to the `systemd-journal` group.
6. Reboot to test. Minecraft should be up in about 50 seconds, BlueMap on 8100, voice on UDP 15553 and the playit tunnel online.
7. For the public map link, install Tailscale with `curl -fsSL https://tailscale.com/install.sh | sudo sh`, run `sudo tailscale up --hostname=amor-server`, approve the login link in a browser, enable Funnel for the machine on the tailnet, then run `sudo tailscale funnel --bg --yes 8100`.
