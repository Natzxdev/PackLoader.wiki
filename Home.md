# PackLoader Wiki

PackLoader hosts your server resource pack itself - no external link - and adds custom items, 3D blocks and GUIs on top.

**Supports Paper and Spigot, Minecraft 1.21 - 26.3** (tested by the author). If something does not work, run `/packloader diag` and open an issue with the generated file.

> [!IMPORTANT]
> You need an **extra TCP port** that players can reach (or a [[CDN]]). See [[Installation]].

## Where to start

| I want to... | Read |
|---|---|
| Install the plugin and get a pack to players | [[Installation]] |
| Change ports, hostnames, prompts, optimizer | [[Configuration]] |
| Add or upload resource packs, understand merging | [[Resource Packs]] |
| Create 2D / 3D items | [[Custom Items]] |
| Create placeable 3D blocks | [[Custom Blocks]] |
| Create inventory menus with a background | [[Custom GUIs]] |
| Serve the pack from a CDN | [[CDN]] |
| See all commands | [[Commands and Permissions]] |
| Check supported versions / software | [[Compatibility]] |
| Fix a problem | [[Troubleshooting]] |
| Quick answers | [[FAQ]] |

## How it works (short)

1. Every pack in `plugins/PackLoader/packs/` is merged into one pack, together with the models and item definitions PackLoader generates from your `items/*.yml` and `guis/*.yml`.
2. The result is written to `plugins/PackLoader/generated/pack-<sha1>.zip`.
3. The built-in web server serves it at `http://<host>:<port>/pack.zip` (or PackLoader uploads it to your CDN).
4. Players get the pack on join. When the pack changes (SHA-1 differs), `/packloader reload` resends it to everyone online.

---

PackLoader by Natzxdev - MIT License - [Support on Sociabuzz](https://sociabuzz.com/natzxdev/give)
