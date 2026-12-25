# AmorMC Docs

Documentation site for the **AmorMC** Minecraft server, built with [Docsify](https://docsify.js.org) and published with GitHub Pages.

- **Live site:** https://naowx09.github.io/amormc-docs/
- **Repo:** https://github.com/naowx09/amormc-docs
- **Releases (client modpack):** https://github.com/naowx09/amormc-docs/releases

## For players

Start at the live site: **How to Join → Client Modpack → Features & Commands**.

## How to edit the docs

Everything is plain Markdown in `docs/`:

| File | Page |
|---|---|
| `docs/README.md` | Home |
| `docs/join.md` | How to Join |
| `docs/client-modpack.md` | Client Modpack download & import |
| `docs/features.md` | Features & Commands |
| `docs/client-mods.md` | Client Mods, Resource Packs & Shaders reference |
| `docs/plugins.md` | Server Plugins & Datapacks reference |
| `docs/changelog.md` | Changelog |
| `docs/admin.md` | Admin Runbook |
| `docs/_sidebar.md` | Sidebar links |
| `docs/index.html` | Docsify config / theme |
| `docs/assets/server-icon.png` | Site icon |

Edit locally in this folder, then publish:

```powershell
cd "E:\00 Nicamoroh\03 Resources\02 Games\Minecraft\AmorMC-Docs"
git add .
git commit -m "docs: describe your change"
git push
```

GitHub Pages redeploys automatically in about a minute. You can also edit files directly on GitHub in the browser.

**Rules:** never commit passwords, SSH private keys, `playit.toml` or other secrets. Keep plugin/datapack/mod versions in sync with the actual server and client pack, and add a Changelog entry for every change.

## Releases (client pack)

Attach each newly built `AmorMC-Client-Pack-x.y.z.mrpack` to a GitHub Release; the docs link to `/releases/latest`. Keep a copy on `D:\Backups\Minecraft-Server\Client-Pack\` too.
