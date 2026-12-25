# Admin Runbook

Everything you need to run the AmorMC server without guessing. Bookmark this page. **Never put passwords, SSH private keys, or the playit secret in this document or in the public repo.**

## 1. Server at a glance

| Item | Value |
|---|---|
| **Host** | Old Xeon E5-2620 (24 threads), 32 GB RAM, headless Debian 13.8 on the **128 GB SSD** (`/dev/sda`); the old 1 TB HDD was failing and has been **removed** |
| **LAN IP** | `192.168.68.60` (interface `enp1s0`; cable is in the add-in Intel NIC, not `eno1`) |
| **SSH user** | `amormc` (key login from your PC; member of `sudo`) |
| **Minecraft folder** | `/home/amormc/minecraft` |
| **Server software** | Paper 26.4.1 build 90 (`paper.jar`), Java 25 (`openjdk-25-jre-headless`) |
| **Memory** | `jvm.args`: `-Xms4G -Xmx8G` + Aikar flags |
| **Services** | `minecraft.service` (game), `playit.service` (tunnels), `minecraft-backup.timer` (daily 04:00) |
| **Ports** | TCP 25565 (game), TCP 8100 (BlueMap), UDP 15553 (voice chat) |
| **Public address** | `feetnation.playit.ooo` (SRV → port 57284) / fallback `feetnation.playit.ooo:57284` |
| **Voice tunnel** | `listened-combustion.tun.ply.gg:15553` → `127.0.0.1:15553` (UDP) |
| **Backups** | `/home/amormc/minecraft/backups/backup-YYYYmmdd-HHMMSS.tar.gz` (keeps 7) + copies on your PC `D:\Backups\Minecraft-Server\` |
| **playit secret** | `/home/amormc/.config/playit_gg/playit.toml` — **never share** |

**Server icon:** `/home/amormc/minecraft/server-icon.png` (64×64 PNG). Replace it, then `mc restart` to apply.

## 2. How to connect

| Method | Details |
|---|---|
| **Tabby (recommended)** | Profile `AmorMC server` → `amormc@192.168.68.60`, port 22, key `C:\Users\nicho\.ssh\id_ed25519`. Right-click tab → **WinSCP** for files. |
| **PowerShell** | `ssh amormc@192.168.68.60` (key — no password) |
| **WinSCP** | SFTP `192.168.68.60:22`, user `amormc`, key `id_ed25519` (or server password). Folder `/home/amormc/minecraft`. |
| **SSHFS drive** | SSHFS-Win Manager mounts `/home/amormc/minecraft` as `M:` in File Explorer. |
| **Console** | Plug monitor + keyboard into the server PC; log in as `amormc` with your install password. |

Locked out of SSH? Use the monitor/keyboard. If the network is down, check the cable in the `enp1s0` port and the router.

## 3. The `mc` helper (day-to-day control)

Run these in Tabby / SSH:

| Command | What it does |
|---|---|
| `mc status` | Shows service state + whether port 25565 is listening |
| `mc start` | Start the server |
| `mc stop` | Save and stop the server cleanly (waits up to 60 s) |
| `mc restart` | Stop → start (use after changing configs, plugins, datapacks) |
| `mc log` | Live log (`tail -f logs/latest.log`); Ctrl+C stops watching only |
| `mc console` | Type Minecraft console commands (e.g. `list`, `whitelist add Bob`); Ctrl+C detaches |
| `mc cmd "command"` | Send one console command: `mc cmd "whitelist add Steve"` |
| `mc backup` | Make a backup now |

`mc` is `/usr/local/bin/mc`; backup logic is `/home/amormc/minecraft/backup.sh`. `mc start/stop/restart` use `sudo`; passwordless sudo is enabled for `amormc` via `/etc/sudoers.d/90-amormc-setup` (remove it if you want sudo to ask for a password again — then `mc` prompts you).

### Everyday console commands

```bash
mc cmd "list"                      # who's online
mc cmd "whitelist add Steve"       # whitelist a player (exact Minecraft name, online-mode!)
mc cmd "whitelist remove Steve"
mc cmd "op Steve"                  # make someone operator
mc cmd "deop Steve"
mc cmd "kick Steve reason"
mc cmd "ban Steve reason"
mc cmd "save-all flush"            # force save
mc cmd "say Server restarting in 5 minutes"
```

Whitelist/ops files: `/home/amormc/minecraft/whitelist.json` and `ops.json` (don't hand-edit; use commands).

## 4. Where things are

```
/home/amormc/minecraft/
├── paper.jar              # Paper server
├── jvm.args                # Java flags (memory etc.) — service reads this
├── server.properties       # main settings
├── eula.txt, server-icon.png
├── console.in              # named pipe for console commands (do not delete while service stopped)
├── console.log             # all server stdout/stderr (incl. crashes before latest.log)
├── logs/latest.log         # current session log
├── plugins/                # plugin jars + their config folders
├── world/                  # overworld (+ world/datapacks/), world_nether/, world_the_end/
└── backups/                # daily + manual backups
/usr/local/bin/mc           # helper script
/etc/systemd/system/minecraft.service, minecraft-backup.{service,timer}, playit.service
```

## 5. First response: something's wrong

Work from the bottom up; don't guess.

1. **Is the server PC on and on the network?** From your PC: `ping 192.168.68.60`, `ssh amormc@192.168.68.60`.
2. **Is Minecraft running?** `mc status` — service should be `active (running)` and port 25565 listening.
3. **Read the log:** `mc log` (or `tail -n 120 /home/amormc/minecraft/logs/latest.log`). For a crash before `latest.log` exists, check `tail -n 120 /home/amormc/minecraft/console.log`.
4. **Specific error lines:**
   ```bash
   grep -iE "error|exception|failed|caused by" /home/amormc/minecraft/logs/latest.log | tail -30
   ```
5. **Resources:** `df -h /` (disk), `free -h` (RAM), `uptime` (load).
6. **Tunnel:** `systemctl status playit --no-pager | tail -15` — should show `active (running)` and tunnel lines.
7. **Restart as a test:** `mc restart` (fixes nothing permanently if it repeats, but tells you whether it's a transient glitch).

### Common problems → fixes

| Symptom | Likely cause | What to do |
|---|---|---|
| Friends can't connect, you can (or vice versa) | playit tunnel/agent down, or domain not pointing | `systemctl status playit`; look for `feetnation.playit.ooo ... => 127.0.0.1:25565`; restart with `sudo systemctl restart playit`; check playit.gg dashboard. |
| "Not whitelisted" / "Failed to verify username" | Not whitelisted or not owning Java | `mc cmd "whitelist add <Name>"`; `online-mode=true` means real accounts only. |
| Server won't start | Bad plugin, world lock, port in use, Java error | Read `console.log` / `latest.log`; check `systemctl status minecraft`; if a plugin error appears right after adding it, remove that jar and restart. |
| Starts then crashes after a few seconds | Plugin incompatibility / corrupt chunk | Read crash stack; remove most recently added plugin; restore last good backup if world corruption. |
| Client crashes on launch | Client mod conflict | Read client log (`instances/<name>/minecraft/logs/latest.log` / `crash-reports`); test without new mod; re-import pack. |
| Server lag / low TPS | Heavy farms, view distance, JVM, disk | `mc log` for "Can't keep up"; `free -h`; `df -h`; check for `spark` later; reduce `view-distance`/`simulation-distance`; check `top` for runaway process. |
| Voice chat not working | UDP 15553 blocked or config mismatch | Server log should say `Successfully connected to voice chat` for the player; check `systemctl status playit` shows UDP 15553 tunnel; check `plugins/voicechat/voicechat-server.properties` (`port=15553`, `voice_host=listened-combustion.tun.ply.gg:15553`); client mod version must match server (2.6.28). "Spigot API compatibility mode" warning is expected on this beta Paper build and voice still works. |
| Emotes not opening | Key conflict or missing library | Client needs Emotecraft + Player Animation Library; key is `J` in the pack (not `B` — that's Xaero waypoint); verify with `mc log` Emotecraft handshake on join. |
| Waystones not appearing / errors | command blocks disabled or missing base pack | `enable-command-block=true`; both KawaMood's Waystones AND Waystones in Villages zips present; new villages only in newly generated chunks. |
| BlueMap not working | Not accepted download or port | `plugins/BlueMap/core.conf` → `accept-download: true`; check log for `WebServer bound ... 8100`; open `http://192.168.68.60:8100` on LAN. |
| Datapack error on start | Old/incompatible pack | Read the `Failed to load function ...` line; remove that datapack zip; report/update it. |
| Can't write files / permission denied | File owned by root instead of amormc | `sudo chown -R amormc:amormc /home/amormc/minecraft` (or only the affected path) |
| Disk full | Backups/logs/BlueMap | `df -h /`; `du -sh /home/amormc/minecraft/* | sort -h | tail`; delete oldest backups or BlueMap data; copy backups off to PC then delete. |
| Server PC reboots / won't boot | Hardware (old HDD removed; SSD is healthy) | Live USB rescue; backups on D: let you rebuild. |

### Read-only diagnostic cheat sheet

```bash
systemctl status minecraft playit --no-pager      # services
journalctl -u minecraft -n 50 --no-pager           # systemd log of the service (starts/crashes)
journalctl -u playit -n 40 --no-pager              # tunnel log
ss -tlnp | grep -E ':25565|:8100'                  # listening TCP ports
ss -lunp | grep ':15553'                           # voice UDP port
df -h / ; free -h ; uptime                         # disk, RAM, load
ls -lt /home/amormc/minecraft/logs | head          # log files
tail -n 100 /home/amormc/minecraft/logs/latest.log # recent log
```

## 6. Installing a plugin yourself

1. **Pick the plugin** on [Modrinth](https://modrinth.com/plugins) or [Hangar](https://hangar.papermc.io) (or SpigotMC for some). Check:
   - Supports **Paper** and **Minecraft 26.4.x** (a 26.4 tag works on 26.4.1 even if Prism/nag warnings say otherwise; a 26.3-only plugin is *not* guaranteed).
   - Note any **dependencies** (Vault, LuckPerms, ProtocolLib, libraries…) and install those too.
2. **Backup first:** `mc backup`.
3. **Stop the server:** `mc stop`.
4. **Upload the `.jar`** into `/home/amormc/minecraft/plugins/` using WinSCP or the `M:` SSHFS drive. Don't rename the jar.
5. **Start:** `mc start` then `mc log`. Look for:
   - `[YourPlugin] Enabling YourPlugin vX.Y` → good
   - `Error`/`Exception`/`UnsupportedClassVersion`/`InvalidPluginException` → wrong version or missing dependency; remove the jar and restart.
6. **Configure:** edit files in `plugins/<PluginName>/` (via WinSCP/VS Code/SSHFS). Read the plugin's docs for the format. Then `mc restart`.
7. **Test in-game**, then record the plugin + version + purpose in [Server Plugins & Datapacks](plugins.md) and add a [Changelog](changelog.md) entry.

**Updating a plugin:** backup → `mc stop` → upload new jar → **delete the old version's jar** (having two versions = conflicts) → `mc start` → `mc log` → test. If it breaks: put the old jar back and restart; if config changed incompatibly, restore the config from your backup or the plugin's `.old`/backup files.

**Removing a plugin:** `mc stop` → delete its jar (leave or remove its config folder) → `mc start` → update docs.

## 7. Updating Paper (server software)

Only update when you have 10 minutes and ideally no players online.

1. **Backup:** `mc backup`.
2. **Check the current version and latest build:** `cat /home/amormc/minecraft/paper-version.txt`; latest builds are listed at [papermc.io/downloads/paper](https://papermc.io/downloads/paper) or via the Fill API:
   ```bash
   curl -s https://fill.papermc.io/v3/projects/paper/versions/26.4.1/builds | head -c 1200
   ```
   Each build has `downloads."server:default".url` and `checksums.sha256`.
3. **Stop:** `mc stop`.
4. **Save the old jar:** `cp paper.jar paper.jar.bak-$(date +%Y%m%d)`.
5. **Download the new jar** into place:
   ```bash
   cd /home/amormc/minecraft
   curl -fsSL -o paper.jar.new "<download url>"
   echo "<sha256>  paper.jar.new" | sha256sum -c -     # must say OK
   mv paper.jar.new paper.jar
   ```
6. **Start and watch:** `mc start` then `mc log`. Confirm `Done (...)!` and no plugin errors.
7. **Update version note + changelog:** `echo 'Paper X.Y.Z build N' > paper-version.txt`.
8. **Test:** join, check map/voice/emotes. If anything's broken, roll back:
   ```bash
   mc stop; cp paper.jar.bak-YYYYMMDD paper.jar; mc start
   ```
9. **Update the client pack if Minecraft's version changed** (new pack release; see §10).

> Never replace `paper.jar` while the server is running. The same procedure applies for a restart-only config tweak minus the jar swap.

## 8. Datapacks

- Location: `/home/amormc/minecraft/world/datapacks/` (zip files, one per datapack).
- **Install/update:** `mc backup` → copy the zip in (remove old version if updating) → `mc restart` → check `mc log` for `Failed to load function` errors → in console `mc cmd "datapack list"`. Some datapacks only apply to **newly generated chunks** (worldgen/structure packs like Waystones in Villages).
- `/reload` exists (`mc cmd "reload"`) but a restart is safer and needed for new zips.
- If a datapack errors at load: open its zip, inspect the named `.mcfunction` — e.g. Vanilla Refresh 1.4.33 had a broken unused `function/block/path/archived/` folder; removing that folder from the zip fixed the startup error. Keep a fixed copy in the pack staging folder if you ever reinstall it.

## 9. Backups & restore

**Automatic:** `minecraft-backup.timer` runs `backup.sh` daily at **04:00** server time, writing `backups/backup-YYYYmmdd-HHMMSS.tar.gz` (worlds + plugins + configs + server.properties/eula/ops/whitelist; BlueMap folder excluded), keeping the newest 7.

**Manual:** `mc backup` (can run while the server is on — it pauses saving via console, tars, then re-enables saving).

**Off-machine copy (important):** from your PC copy `backups/` to `D:\Backups\Minecraft-Server\<date>\` via WinSCP/SSHFS every so often. A backup on the same SSD isn't safe from theft/disk failure. Old archives already on D::
- `amormc-backup-2026-12-25.tar` (20.65 GB) — old AMP world + 54 plugins + old backups
- `reinstall-bundle-2026-12-25.tar.gz` (384 MB) — old client/server config bundle
- `backup-20261225-*.tar.gz` — early fresh-world backups

**Restore a world/backup:**

```bash
mc stop
cd /home/amormc/minecraft
mv world world.broken-$(date +%Y%m%d-%H%M)          # keep the broken one
mv world_nether world_nether.broken-$(date +%Y%m%d-%H%M)
mv world_the_end world_the_end.broken-$(date +%Y%m%d-%H%M)
tar -xzf backups/backup-YYYYmmdd-HHMMSS.tar.gz -C /home/amormc/minecraft   # restores world*, plugins, server.properties, ops/whitelist...
mc start
mc log
```

Check the tar list first (`tar -tzf backups/<file> | head`) — never extract a backup you haven't listed. If only a **plugin config** broke, extract just that file: `tar -xzf backups/... plugins/Essentials/config.yml -C /home/amormc/minecraft`.

## 10. Client pack & documentation upkeep

- **Docs:** edit markdown files in `docs/` (or directly on GitHub → edit → commit). GitHub Pages redeploys automatically in ~1 minute. Local repo: `E:\00 Nicamoroh\03 Resources\02 Games\Minecraft\AmorMC-Docs`.
- **Publish docs changes:**
  ```powershell
  cd "E:\00 Nicamoroh\03 Resources\02 Games\Minecraft\AmorMC-Docs"
  git add .
  git commit -m "docs: what changed"
  git push
  ```
- **Client pack changes:** update the Prism instance → rebuild `.mrpack` (Ask me, or use Prism's export / our build script) → `gh release create v1.0.1 <file>.mrpack --title "..." --notes "..."` → update the docs download/version tables + changelog.
- **Version policy:** bump the pack's minor version whenever mods/shaders/resource packs change; document it in the [Changelog](changelog.md).

## 11. playit.gg / domain notes

- Agent runs as user `amormc` via `playit.service`; login/secret is stored in `/home/amormc/.config/playit_gg/playit.toml` (backed up in the reinstall bundle — keep private).
- Tunnels are managed at playit.gg (account for `naowx09`): `mc server` tunnel → `feetnation.playit.ooo` → `127.0.0.1:25565`; voice UDP tunnel → `listened-combustion.tun.ply.gg:15553` → `127.0.0.1:15553`.
- **If you change the voice tunnel's domain** in playit.gg, update `plugins/voicechat/voicechat-server.properties`:
  ```properties
  port=15553
  voice_host=<new-host>:15553
  ```
  then `mc restart`. Minecraft tunnel changes need no server-side edits unless the local port changes.
- Restart agent after edits: `sudo systemctl restart playit`; check `systemctl status playit --no-pager | tail -15` for the `TUNNELS` block.
- If the agent shows offline in the dashboard: check the server's internet, `journalctl -u playit -n 40 --no-pager`, and whether the account is still the same.

## 12. Security notes

- SSH uses a key on your PC (`C:\Users\nicho\.ssh\id_ed25519`) — protect it; it is the keys to the server. Don't commit it or copy it into shared folders.
- The server password is only needed for console login and `sudo` (unless passwordless sudo is removed). You can disable SSH password auth once you're comfortable: in `/etc/ssh/sshd_config` set `PasswordAuthentication no`, then `sudo systemctl restart ssh` — **test a new key login first**.
- `/etc/sudoers.d/90-amormc-setup` gives `amormc` NOPASSWD sudo (needed for `mc` to work without a password prompt). Delete that file if you prefer being prompted; `mc start/stop` will then ask for your password.
- Never commit `playit.toml`, `.ssh/`, or the server password to GitHub or this docs repo. This runbook intentionally contains no secrets.
- Keep the OS updated occasionally: `sudo apt update && sudo apt upgrade -y` then reboot (`sudo reboot`) — do it in a quiet window; the server auto-starts back up (~50 s after reboot).

## 13. Known quirks (not bugs)

- **Prism update checker warnings** about mods/resource packs "No valid version found": they're tagged for 26.4 on Modrinth rather than 26.4.1. Leave *Disable unavailable mods* unchecked → OK.
- **Voice chat** logs `Incompatible version 26.4.1.build.90-beta … falling back to Spigot API compatibility mode` on this Paper beta build — voice still connects and works (verified server-side authentication).
- **`mc status` journal warning** ("some journal files were not opened") — fixed by adding `amormc` to the `systemd-journal` group (done; log out/in after a fresh OS install).
- **First client join with shaders** can hang ~30–60 s while chunk/shader cache warms; the log line about timing out waiting for chunks is normal.
- **Xaero's minimap** takes `B` (new waypoint) by default; Emotecraft is bound to `J` in the pack to avoid the clash.
- **Sleep plugin** needs `function-permission-level=3` in `server.properties` (set); otherwise its sprint-stop function logs a load error.
- **KawaMood's Waystones** needs `enable-command-block=true` (set).
- **BlueMap** needs `accept-download: true` in `plugins/BlueMap/core.conf` (set) — that downloads Mojang's client jar for rendering; the setting indicates EULA acceptance.
- **The old 1 TB HDD is failing** (reallocated sectors + I/O errors) — it was removed from the machine. Don't put data back on it; the 128 GB SSD is healthy.

## 14. Rebuild from zero (disaster recovery)

If the SSD/OS dies: install Debian 13 (SSH server + standard utilities, no desktop), user `amormc`, then restore from `D:\Backups\Minecraft-Server\2026-12-25\reinstall-bundle-2026-12-25.tar.gz` (contains `/home/amormc/minecraft`, `mc`, systemd units, playit files and config, SSH `authorized_keys`, sudoers file) plus `sudo apt install openjdk-25-jre-headless`. Set up `playit` (or restore `/opt/playit` + `/usr/local/bin/playit` + `~/.config/playit_gg/playit.toml`), enable `minecraft.service`, `minecraft-backup.timer`, `playit.service`, restore `server-icon.png`, done. Full old world archive (`amormc-backup-2026-12-25.tar`) is also on D:.

## 15. Quick reference: fresh Debian install checklist (what we did)

1. Debian 13.8 netinst USB (Rufus GPT/UEFI), HDD disconnected, choose interface **`enp1s0`**, hostname `amormc`, **root password blank**, user `amormc`, guided entire disk, uncheck desktop, check *SSH server* + *standard system utilities*.
2. Install `openjdk-25-jre-headless`, `smartmontools`.
3. Copy `minecraft/`, `mc` → `/usr/local/bin/mc`, units → `/etc/systemd/system/`, playit → `/opt/playit` + `/usr/local/bin/playit`, config → `~/.config/playit_gg/playit.toml`.
4. `sudo systemctl daemon-reload; sudo systemctl enable --now playit minecraft minecraft-backup.timer`.
5. Restore `~/.ssh/authorized_keys` and `/etc/sudoers.d/90-amormc-setup` (NOPASSWD), add `amormc` to `systemd-journal`.
6. Reboot test: expect Minecraft back in ~50 s, BlueMap :8100, voice UDP 15553, playit tunnel online.
