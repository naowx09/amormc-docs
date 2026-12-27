# AmorMC Docs

Docs site for the AmorMC Minecraft server. It's built with Docsify and hosted on GitHub Pages.

- Live site: https://naowx09.github.io/amormc-docs/
- Repo: https://github.com/naowx09/amormc-docs
- Releases (client modpack): https://github.com/naowx09/amormc-docs/releases

## Pages

| File | Page |
|---|---|
| `docs/README.md` | Feet Nation. Home page with join info, quick steps, rules. |
| `docs/install-minecraft.md` | Install Minecraft. Prism Launcher, Microsoft account, Java. |
| `docs/client-pack.md` | Client Pack. Download, import, controls, FAQ, pack contents (shaders, resource packs, mods). Links to Features for mod descriptions. |
| `docs/commands.md` | Commands. Copy-paste tables for players and the trusted role, plus the Other things you can do action guide. |
| `docs/features.md` | Features. What's on the server (plugins and datapacks), roles, and client pack mods (interactive mods, passive HUD/visual/sound mods, performance and libraries). |
| `docs/resources.md` | Resources. Useful links (map, building, commands, aesthetics). |
| `docs/admin/README.md` | Admin Runbook. Separate page at `/admin/`, not linked from the main docs. |
| `docs/admin/index.html` | Docsify config for the admin page |
| `docs/admin/_sidebar.md` | Sidebar for the admin page |
| `docs/_sidebar.md` | Sidebar links for the public docs |
| `docs/index.html` | Docsify config for the public docs |
| `docs/assets/theme.css` | Shared retro themes |
| `docs/assets/server-icon.png` | Site icon |

The admin page is linked from the public sidebar, but not locked. Anyone who opens `/admin/` or looks at the repo can read it. Don't put secrets in it.

`CHANGELOG.md` at the repo root is for us only. It's not served on the docs site.

## Editing the docs

Edit the markdown files in `docs/`, then publish from this folder:

```powershell
cd "E:\00 Nicamoroh\03 Resources\02 Games\Minecraft\AmorMC-Docs"
git add .
git commit -m "docs: what changed"
git push
```

GitHub Pages updates in about a minute. You can also edit files straight on GitHub in the browser.

A few rules for the docs:

- No em dashes. Use a comma or a full stop.
- Write like a normal person. Short and casual beats long and fancy.
- Keep the colors flat. No gradients, no pink.
- There are four themes in `index.html`: `win95` (default, classic teal desktop, beveled windows and W95FA font from `@fontsource/win95fa`, SIL OFL, see `docs/assets/fonts/w95fa-LICENSE.txt`), `mac` (black and white), `vhs` (VCR/VHS blue), and `ds` (DS Menu, 32px DS grid + scanlines with the NitroDS pixel font from ds.css, MIT, see `docs/assets/fonts/nitrods-LICENSE.txt`). The picker in the sidebar switches them and saves the choice in the browser.
- Never commit passwords, SSH keys, `playit.toml` or other secrets.
- When you add or change a plugin or datapack, update `features.md`. When you change the client pack or its files, update `client-pack.md` (the Pack contents section). Add a line to `CHANGELOG.md` for either.

## Client pack releases

Attach each new `AmorMC-Client-Pack-x.y.z.mrpack` to a GitHub Release. The docs link to `/releases/latest`. Keep a copy in `D:\Backups\Minecraft-Server\Client-Pack\` too.
