# Admin Runbook

Everything you need to run the server and fix it when it acts up. Keep passwords, SSH keys and the playit secret out of this page and out of the repo.

This is the separate admin page. It isn't linked from the public docs. Open it directly at `https://naowx09.github.io/amormc-docs/admin/`.

## The basics

| Thing | Value |
|---|---|
| Machine | Old Xeon E5-2620, 32 GB RAM, headless Debian 13.8 on the 128 GB SSD. The old 1 TB HDD was failing and has been removed. |
| LAN IP | `192.168.68.60` (interface `enp1s0`, cable is in the add-in Intel NIC) |
| SSH user | `amormc` (key login from your PC, has sudo) |
| Server folder | `/home/amormc/minecraft` |
| Server software | Paper 26.4.1 build 90 (`paper.jar`), Java 25 |
| Memory | `jvm.args` has `-Xms4G -Xmx8G` plus Aikar flags |
| Services | `minecraft.service` (game), `playit.service` (tunnels), `tailscaled.service` (Tailscale Funnel for the web map), `minecraft-backup.timer` (daily at 04:00) |
| Map link | https://amor-server.tail1bfdb8.ts.net/ (Tailscale Funnel, permanent). `map-url` also prints it. |
| Ports | TCP 25565 (game), TCP 8100 (BlueMap), UDP 15553 (voice) |
| Public address | `feetnation.playit.ooo` (SRV record points to port 57284). Fallback: `feetnation.playit.ooo:57284` |
| Voice tunnel | `listened-combustion.tun.ply.gg:15553` forwards to `127.0.0.1:15553` (UDP) |
| Backups | `/home/amormc/minecraft/backups/backup-YYYYmmdd-HHMMSS.tar.gz`, keeps 7. Copies on your PC in `D:\Backups\Minecraft-Server\` |
| playit secret | `/home/amormc/.config/playit_gg/playit.toml`. Never share this file. |
| Server icon | `/home/amormc/minecraft/server-icon.png` (64x64 PNG). Swap it then run `mc restart`. |

## Getting in

- **Tabby (easiest):** open the `AmorMC server` profile. It connects to `amormc@192.168.68.60` with the key at `C:\Users\nicho\.ssh\id_ed25519`. Right-click the tab and pick WinSCP when you need files.
- **PowerShell:** run `ssh amormc@192.168.68.60`. The key does the login, no password needed.
- **WinSCP:** SFTP to `192.168.68.60` port 22, user `amormc`, same key or your server password. The server folder is `/home/amormc/minecraft`.
- **SSHFS drive:** the SSHFS-Win Manager mounts the server folder as `M:` in File Explorer.
- **Monitor and keyboard:** plug them into the server PC and log in as `amormc` with the password you set during the Debian install.

Locked out of SSH? Just use the monitor and keyboard. If the network is down, check the Ethernet cable is in the `enp1s0` port and check the router.

## The mc command

These are the commands you'll use most. Run them in Tabby or any SSH window.

| Command | What it does |
|---|---|
| `mc status` | Shows if the service is up and if port 25565 is listening |
| `mc start` | Starts the server |
| `mc stop` | Saves and stops the server nicely. Waits up to 60 seconds. |
| `mc restart` | Stops then starts. Use this after changing configs, plugins or datapacks. |
| `mc log` | Follows the live log. Press Ctrl+C to stop watching, the server keeps running. |
| `mc console` | Lets you type Minecraft console commands. Ctrl+C detaches. |
| `mc cmd "command"` | Sends one console command. Example: `mc cmd "whitelist add Steve"` |
| `mc backup` | Makes a backup right now |
| `map-url` | Prints the current public BlueMap link |

`mc` lives at `/usr/local/bin/mc`. The backup logic is `/home/amormc/minecraft/backup.sh`. Start, stop and restart use `sudo`, and `amormc` has passwordless sudo through `/etc/sudoers.d/90-amormc-setup`. Delete that file if you'd rather type your password, but then `mc start` and `mc stop` will ask for it.

### Console commands you'll actually use

```bash
mc cmd "list"                      # who is online
mc cmd "whitelist add Steve"       # add someone (exact Java username)
mc cmd "whitelist remove Steve"
mc cmd "op Steve"
mc cmd "deop Steve"
mc cmd "kick Steve reason"
mc cmd "ban Steve reason"
mc cmd "save-all flush"
mc cmd "say Restarting in 5 minutes"
```

The whitelist and ops live in `whitelist.json` and `ops.json`. Don't edit them by hand, use the commands above.

## Where files are

```
/home/amormc/minecraft/
  paper.jar              the Paper server
  jvm.args               Java flags like memory. The service reads this.
  server.properties      main settings
  eula.txt, server-icon.png
  console.in             named pipe for console commands. Don't delete it while the service is stopped.
  console.log            all server output, including crashes before latest.log exists
  logs/latest.log        current session log
  plugins/               plugin jars and their config folders
  world/                 overworld and world/datapacks/
  world_nether/, world_the_end/
  backups/               daily and manual backups
/usr/local/bin/mc         the helper script
/etc/systemd/system/minecraft.service, minecraft-backup.service, minecraft-backup.timer, playit.service
```

## When something breaks

Go through these in order. Don't guess.

1. Is the PC on and on the network? From your PC run `ping 192.168.68.60` then try `ssh amormc@192.168.68.60`.
2. Is Minecraft up? Run `mc status`. You want `active (running)` and port 25565 listening.
3. Read the log: `mc log`, or `tail -n 120 /home/amormc/minecraft/logs/latest.log`. If the server died before writing latest.log, check `tail -n 120 /home/amormc/minecraft/console.log`.
4. Grab the error lines:
   ```bash
   grep -iE "error|exception|failed|caused by" /home/amormc/minecraft/logs/latest.log | tail -30
   ```
5. Check resources: `df -h /` for disk, `free -h` for RAM, `uptime` for load.
6. Check the tunnel: `systemctl status playit --no-pager | tail -15`. It should say active and list the tunnels.
7. Try `mc restart` as a quick test. If the problem comes back, it's not a random glitch.

### Common problems and fixes

| Symptom | Likely cause | Fix |
|---|---|---|
| Friends can't connect but you can | playit agent or tunnel is down | Run `systemctl status playit` and look for `feetnation.playit.ooo ... => 127.0.0.1:25565`. Restart it with `sudo systemctl restart playit` and check the playit.gg dashboard. |
| "Not whitelisted" or "Failed to verify username" | Player isn't whitelisted or doesn't own Java | Add them with `mc cmd "whitelist add <Name>"`. `online-mode=true` means real accounts only. |
| Server won't start | Bad plugin, locked world, port in use, Java error | Read `console.log` and `latest.log`. Check `systemctl status minecraft`. If an error showed up right after adding a plugin, remove that jar and restart. |
| Starts then crashes a few seconds later | Plugin issue or corrupt chunk | Read the crash stack. Remove the newest plugin first. If the world looks corrupt, restore the last good backup. |
| Client crashes on launch | Client mod problem | Read the client log in `instances/<name>/minecraft/logs/latest.log` or `crash-reports`. Remove the newest mod or re-import the pack. |
| Server lags | Heavy farms, view distance, disk | `mc log` for "Can't keep up", check `free -h` and `df -h`, lower view-distance or simulation-distance in `server.properties`, check `top` for a runaway process. Add spark when it has a 26.4 build. |
| Voice chat not working | UDP 15553 blocked or wrong config | Server log should say `Successfully connected to voice chat` when the player joins. Check `systemctl status playit` shows the UDP 15553 tunnel. Check `plugins/voicechat/voicechat-server.properties` has `port=15553` and `voice_host=listened-combustion.tun.ply.gg:15553`. The client mod must be version 2.6.28. |
| Emotes not opening | Key clash or missing library | Client needs Emotecraft and Player Animation Library. Emote key is `J` in the pack, because `B` is Xaero's new waypoint key. The server log shows an Emotecraft handshake when a modded player joins. |
| Waystones missing or throwing errors | Command blocks off or missing the base pack | Make sure `enable-command-block=true`. Both KawaMood's Waystones and Waystones in Villages must be in `world/datapacks/`. New villages only get waystones in newly generated chunks. |
| BlueMap not working | Download not accepted, port blocked or Funnel down | Set `accept-download: true` in `plugins/BlueMap/core.conf`. Check the log for `WebServer bound ... 8100`. On the home network open `http://192.168.68.60:8100`. For the public link check `sudo tailscale funnel status` and `systemctl status tailscaled`. |
| Datapack error on startup | Old or broken pack | Read the `Failed to load function ...` line, remove that zip, and update or fix it. |
| Permission denied when editing files | File owned by root | Run `sudo chown -R amormc:amormc /home/amormc/minecraft` or just chown the file that's broken. |
| Disk full | Backups, logs or BlueMap data | Run `df -h /` and `du -sh /home/amormc/minecraft/* | sort -h | tail`. Delete old backups or BlueMap data. Copy backups to your PC first. |
| PC won't boot | Hardware issue | Boot a live USB and check. Your backups on D: let you rebuild from scratch. |

### Quick checks that don't change anything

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

## Installing a plugin yourself

1. Find the plugin on Modrinth, Hangar or SpigotMC. Check that it supports Paper and Minecraft 26.4.x. If it's tagged 26.4 it should be fine on 26.4.1. A plugin that only goes up to 26.3 is not a safe bet. Check the plugin page for required dependencies too (Vault, LuckPerms, ProtocolLib and so on).
2. Back up first: `mc backup`.
3. Stop the server: `mc stop`.
4. Drop the `.jar` into `/home/amormc/minecraft/plugins/` using WinSCP or the `M:` drive. Don't rename the jar.
5. Start it again with `mc start`, then watch `mc log`. You want to see `[YourPlugin] Enabling YourPlugin vX.Y` with no errors. Words like `Error`, `Exception`, `UnsupportedClassVersion` or `InvalidPluginException` mean wrong version or a missing dependency. Remove the jar and restart.
6. Set it up by editing the files in `plugins/<PluginName>/`. Then run `mc restart`.
7. Test in game. Then write the plugin, version and what it does into the Features & Reference page (`docs/features.md`), and add a short note to `CHANGELOG.md` in the repo root.

**Updating a plugin:** back up, `mc stop`, upload the new jar, delete the old jar (two versions of the same plugin will fight), `mc start`, check `mc log`, test. If it breaks, put the old jar back. If the config got messed up, pull the old config from your backup.

**Removing a plugin:** `mc stop`, delete the jar (keep or delete its config folder), `mc start`, update the docs.

## Roles and permissions (LuckPerms)

LuckPerms 5.5.95 is already installed and hooked up to EssentialsX through Vault. You don't need another permissions plugin.

Groups right now:

- `default`: everyone. EssentialsX commands are op-only unless you grant the permission, so on 26 Dec I gave `default` the player commands: `essentials.home`, `essentials.sethome`, `essentials.sethome.multiple` (3 homes from `config.yml`), `essentials.delhome`, `essentials.renamehome`, `essentials.spawn`, `essentials.back`, `essentials.back.ondeath`, `essentials.tpa`, `essentials.tpahere`, `essentials.tpaccept`, `essentials.tpdeny`, `essentials.tpacancel`, `essentials.msg`, `essentials.me`, `essentials.afk`, `essentials.list`, `essentials.ignore`, `essentials.help`, plus `patpat.pet` and `skinsrestorer.player`. I also gave `default` the fun commands: `essentials.hat`, `essentials.fireball`, `essentials.fireball.*`, `essentials.lightning`, `essentials.burn`, `essentials.kittycannon`, `essentials.beezooka`. GSit's sit/lay/crawl/bellyflop/spin and EnhancedPets' `enhancedpets.use` are default true on their own. Privileged commands like `/fly`, `/give`, `/god`, `/gamemode` and `/kill` are still off for `default`.
- `trusted`: made on 26 Dec for friends you trust. It has: `essentials.fly`, `essentials.tp`, `essentials.tphere`, `essentials.tppos`, `essentials.time`, `essentials.time.set`, `essentials.time.add`, `essentials.weather`, `minecraft.command.teleport`, `minecraft.command.time`.
- Ops: `nicamoroh` and `fluffehwuffeh` (from `ops.json`). Ops can run every `/lp` command in chat.

Run these in chat as an op, or from SSH with `mc cmd "..."`:

```bash
mc cmd "lp user Steve parent add trusted"       # give someone the trusted role
mc cmd "lp user Steve parent remove trusted"    # take it away
mc cmd "lp group trusted permission set essentials.fly true"
mc cmd "lp group trusted permission unset essentials.fly"
mc cmd "lp creategroup moderator"               # make a new role
mc cmd "lp group moderator parent add trusted"  # inherit another group's perms
mc cmd "lp user Steve info"                     # see what someone has
mc cmd "lp group trusted permission info"       # list a group's perms
```

In chat you can type the same commands without the `mc cmd "..."` wrapper, e.g. `/lp user Steve parent add trusted`.

You can also run `/lp editor` in game or console. It gives you a web link to point-and-click edit groups and permissions. Check the link it prints in the log if you run it from the console.

Common permission nodes if you make more roles:

| Thing | Node |
|---|---|
| Fly | `essentials.fly` |
| Teleport to players / coordinates | `essentials.tp`, `essentials.tphere`, `essentials.tppos`, `minecraft.command.teleport` |
| Time | `essentials.time`, `essentials.time.set`, `essentials.time.add`, `minecraft.command.time` |
| Weather | `essentials.weather` |
| Player basics (homes, spawn, tpa, chat) | See the `default` list above |
| Gamemode | `essentials.gamemode`, `minecraft.command.gamemode` |
| Heal / feed | `essentials.heal`, `essentials.feed` |
| Vanish | `essentials.vanish` |
| God mode | `essentials.god` |
| Kick / ban / mute | `essentials.kick`, `essentials.ban`, `essentials.unban`, `essentials.tempban`, `essentials.mute` |

If a command says "You do not have permission", check the node with `mc cmd "lp verbose on"` then run the command in game and see what LuckPerms prints in the log. Remember to turn verbose off with `mc cmd "lp verbose off"` after.

**Vanilla commands and selectors:** EssentialsX takes over `/give`, `/kill`, `/tp`, `/time` and `/weather`, and its versions expect player names (not `@p`, `@r`, `@a`, `@e`, `@s`). Ops can use the vanilla versions with the `minecraft:` prefix in chat, for example `/minecraft:give @p minecraft:diamond 1` or `/minecraft:kill @e[type=minecraft:creeper]`. From console, use a player name instead of a selector, for example `mc cmd "minecraft:give Steve diamond 1"`. Trusted players only have `minecraft.command.teleport` and `minecraft.command.time` from vanilla, so `/minecraft:teleport` and `/minecraft:time` work for them, but `/minecraft:give` and `/minecraft:kill` are op-only.

**Skins:** skins come from Mojang automatically because the server is in online-mode. SkinsRestorer 15.12.7 is also installed so players can change their skin in game with `/skin`, `/skins` and `/skin url <url>`.

**Waystones admin commands:**

```bash
mc cmd "tag <player> add pk.waystones.manager"              # give someone the waystone manager role
mc cmd "function pk_waystones:cmd/give/waystone/andesite"   # give yourself a waystone item
mc cmd "function pk_waystones:cmd/database/waystones/reorder {ids:[4,2,1,3]}"  # reorder the waystone menu
```

Waystone item types: `andesite`, `copper`, `deepslate`, `mossy`, `nether`, `prismarine`, `quartz`, `red_sand`, `sand`, `tuff`. The reorder example puts waystones 4, 2, 1 and 3 first and leaves the rest after.

**EnhancedPets admin commands:**

- `/pets reload` reloads the EnhancedPets config (`enhancedpets.reload`, default op).
- `/petadmin <player>` opens another player's pet GUI in game (`enhancedpets.admin`, default op).

From SSH, `mc cmd "pets reload"` works too. Regular players have `enhancedpets.use` by default for `/pets` and its subcommands.

## Updating Paper

Do this when you have 10 quiet minutes and nobody is online.

1. Run `mc backup`.
2. Check what you're on: `cat /home/amormc/minecraft/paper-version.txt`. The newest builds are on papermc.io/downloads/paper, or you can ask the API:
   ```bash
   curl -s https://fill.papermc.io/v3/projects/paper/versions/26.4.1/builds | head -c 1200
   ```
   Each build lists a download URL and a sha256 checksum.
3. Stop the server: `mc stop`.
4. Keep the old jar: `cp paper.jar paper.jar.bak-$(date +%Y%m%d)`.
5. Download the new one:
   ```bash
   cd /home/amormc/minecraft
   curl -fsSL -o paper.jar.new "<download url>"
   echo "<sha256>  paper.jar.new" | sha256sum -c -
   mv paper.jar.new paper.jar
   ```
6. Start it and watch: `mc start` then `mc log`. Wait for `Done (...)!` and check for plugin errors.
7. Update the version note and changelog: `echo 'Paper X.Y.Z build N' > paper-version.txt`.
8. Join and check the game, map and voice. If it's broken, roll back:
   ```bash
   mc stop; cp paper.jar.bak-YYYYMMDD paper.jar; mc start
   ```
9. If the Minecraft version itself changed, you'll need a new client pack release too (see below).

Never swap `paper.jar` while the server is running.

## Datapacks

- Datapacks go in `/home/amormc/minecraft/world/datapacks/`, one zip each.
- **To add or update:** `mc backup`, copy the zip in (delete the old version if you're updating), `mc restart`, check `mc log` for `Failed to load function` errors, then run `mc cmd "datapack list"`.
- Some datapacks, like Waystones in Villages, only show up in newly generated chunks.
- `mc cmd "reload"` exists but a restart is safer for new zips.
- If a datapack throws an error, open its zip and look at the function named in the error. Vanilla Refresh 1.4.33 had a broken unused folder in `function/block/path/archived/`. Removing that folder fixed the startup error.

## Backups and restoring

**Automatic:** `minecraft-backup.timer` runs `backup.sh` every day at 04:00 server time. It writes `backups/backup-YYYYmmdd-HHMMSS.tar.gz` with the worlds, plugins, configs, `server.properties`, eula, ops and whitelist. BlueMap is left out. It keeps the newest 7.

**Manual:** run `mc backup`. It's fine to run while the server is on. It pauses saving through the console, tars everything, then turns saving back on.

**Off-machine copy:** every so often, copy the `backups` folder to `D:\Backups\Minecraft-Server\<date>\` with WinSCP or the `M:` drive. A backup on the same SSD doesn't help if the disk dies.

Older archives already on D::
- `amormc-backup-2026-12-25.tar` (20.65 GB): the old AMP world, 54 plugins and old backups
- `reinstall-bundle-2026-12-25.tar.gz` (384 MB): old server and playit restore bundle
- `backup-20261225-*.tar.gz`: early backups of the fresh world

**To restore a backup:**

```bash
mc stop
cd /home/amormc/minecraft
mv world world.broken-$(date +%Y%m%d-%H%M)
mv world_nether world_nether.broken-$(date +%Y%m%d-%H%M)
mv world_the_end world_the_end.broken-$(date +%Y%m%d-%H%M)
tar -xzf backups/backup-YYYYmmdd-HHMMSS.tar.gz -C /home/amormc/minecraft
mc start
mc log
```

Always look at the archive first with `tar -tzf backups/<file> | head` before extracting. If you only broke one config, pull just that file: `tar -xzf backups/... plugins/Essentials/config.yml -C /home/amormc/minecraft`.

## Docs and client pack updates

- The docs source is in `E:\00 Nicamoroh\03 Resources\02 Games\Minecraft\AmorMC-Docs`. Edit the markdown in `docs/`, or edit directly on GitHub.
- To publish:
  ```powershell
  cd "E:\00 Nicamoroh\03 Resources\02 Games\Minecraft\AmorMC-Docs"
  git add .
  git commit -m "docs: what changed"
  git push
  ```
  GitHub Pages updates in about a minute. If the markdown looks old, GitHub's cache takes a few minutes.
- **Client pack changes:** update the Prism instance, rebuild the `.mrpack`, attach it to a new GitHub release, and update the version numbers in `features.md` and in `CHANGELOG.md` at the repo root. Bump the version (1.0.1, 1.1.0 and so on) every time anything in the pack changes.
- Keep the versions in the docs in sync with what's actually installed.

## playit.gg and the domain

- The agent runs as `amormc` through `playit.service`. Its login is in `/home/amormc/.config/playit_gg/playit.toml`. Keep that file private.
- Tunnels are managed at playit.gg under the `naowx09` account. The `mc server` tunnel is `feetnation.playit.ooo` sending to `127.0.0.1:25565`. The voice UDP tunnel is `listened-combustion.tun.ply.gg:15553` sending to `127.0.0.1:15553`.
- If you change the voice tunnel domain in playit, update `plugins/voicechat/voicechat-server.properties`:
  ```properties
  port=15553
  voice_host=<new host>:15553
  ```
  Then run `mc restart`. Minecraft tunnel changes don't need any server edits unless the local port changes.
- Restart the agent with `sudo systemctl restart playit` and check the TUNNELS lines in `systemctl status playit`.

### BlueMap public link (Tailscale Funnel)

playit's free plan only allows UDP for custom tunnels, so BlueMap (a website, needs TCP) is shared with Tailscale Funnel instead. It gives a permanent HTTPS link.

- Tailscale is installed on the server. `tailscaled.service` is enabled on boot and logged in under the `naowx09` Tailscale account as `amor-server` (Tailscale IP `100.113.25.115`, public Funnel name `amor-server.tail1bfdb8.ts.net`).
- Funnel runs in the background and proxies `https://amor-server.tail1bfdb8.ts.net/` to `http://127.0.0.1:8100`. The HTTPS certificate is handled by Tailscale and renews itself.
- Check it with `sudo tailscale funnel status` or `map-url`. If the serve config ever gets reset: `sudo tailscale funnel --bg --yes 8100`. To turn it off: `sudo tailscale funnel --https=443 off`.
- The link stays the same across restarts and reboots. It only changes if you rename the machine or delete the tailnet.
- If the server ever needs to log into Tailscale again: `sudo tailscale up --hostname=amor-server`, open the printed link in a browser and approve.
- The LAN link `http://192.168.68.60:8100` still works at home and doesn't need Tailscale. The old Cloudflare quick tunnel and cloudflared service were removed.

## Security

- SSH uses the key on your PC at `C:\Users\nicho\.ssh\id_ed25519`. Look after it, it's basically the keys to the server. Don't commit it or put it in shared folders.
- You only need the server password for console login and `sudo`. Once you're comfortable, you can turn off SSH password login: set `PasswordAuthentication no` in `/etc/ssh/sshd_config`, restart ssh with `sudo systemctl restart ssh`, and test a new key login first.
- `/etc/sudoers.d/90-amormc-setup` lets `amormc` run sudo without a password. That's what lets `mc` start and stop the server without asking. Delete it if you want to type your password each time.
- Never put `playit.toml`, `.ssh/` or passwords on GitHub or in these docs. This page has no secrets in it, keep it that way.
- Update the OS now and then: `sudo apt update && sudo apt upgrade -y`, then `sudo reboot` in a quiet moment. The server comes back by itself in about 50 seconds.

## Stuff that looks wrong but is normal

- **Prism update warnings** about mods or resource packs having no valid version: they're tagged for 26.4, not 26.4.1. Leave Disable unavailable mods unchecked and click OK.
- **Voice chat log** says `Incompatible version 26.4.1.build.90-beta ... falling back to Spigot API compatibility mode`. Voice still works on this beta Paper build.
- **mc status journal warning** about not opening journal files: fixed by adding `amormc` to the `systemd-journal` group. That's already done.
- **First join with shaders** can hang for 30 to 60 seconds while chunks and shaders load. The timeout line in the log is normal.
- **Xaero's minimap** uses `B` for new waypoint. Emotecraft is on `J` in the client pack.
- **Sleep** needs `function-permission-level=3` in `server.properties`. It's set.
- **KawaMood's Waystones** needs `enable-command-block=true`. It's set.
- **BlueMap** needs `accept-download: true` in `plugins/BlueMap/core.conf`. It's set. This just means BlueMap may download Mojang's client jar to render the map.
- **The old 1 TB HDD is failing** (bad sectors and read errors). It's out of the machine now. Don't put data back on it. The 128 GB SSD is healthy.

## Rebuilding from zero

If the SSD or OS dies, install Debian 13 with SSH server and standard utilities, no desktop, and make the user `amormc`. Then restore `D:\Backups\Minecraft-Server\2026-12-25\reinstall-bundle-2026-12-25.tar.gz`. It has `minecraft/`, `mc`, the systemd units, playit files and config, SSH `authorized_keys` and the sudoers file. Install `openjdk-25-jre-headless`, restore the files, enable `minecraft.service`, `minecraft-backup.timer` and `playit.service`, then start. The full old world is in `amormc-backup-2026-12-25.tar` on D: too.

### Quick rebuild checklist

1. Debian 13.8 netinst USB (Rufus, GPT/UEFI). Pick interface `enp1s0`, hostname `amormc`, leave root password blank, user `amormc`, guided install on the whole disk. Uncheck the desktop. Check SSH server and standard system utilities.
2. Install `openjdk-25-jre-headless` and `smartmontools`.
3. Copy `minecraft/` to `/home/amormc/minecraft`. Put `mc` in `/usr/local/bin/mc`. Copy the units to `/etc/systemd/system/`. Put playit in `/opt/playit` and `/usr/local/bin/playit`, and the config in `~/.config/playit_gg/playit.toml`.
4. `sudo systemctl daemon-reload; sudo systemctl enable --now playit minecraft minecraft-backup.timer`
5. Restore `~/.ssh/authorized_keys` and `/etc/sudoers.d/90-amormc-setup`. Add `amormc` to the `systemd-journal` group.
6. Reboot to test. Minecraft should be up in about 50 seconds, BlueMap on 8100, voice on UDP 15553 and the playit tunnel online.
7. For the public map link, install Tailscale with `curl -fsSL https://tailscale.com/install.sh | sudo sh`, run `sudo tailscale up --hostname=amor-server`, approve the login link in a browser, enable Funnel for the machine on the tailnet, then run `sudo tailscale funnel --bg --yes 8100`.
