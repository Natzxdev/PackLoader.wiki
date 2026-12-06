# FAQ

**Do I need a Dropbox/GitHub link for the resource pack?**
No. PackLoader hosts the pack itself. You only need a reachable extra port (or a [[CDN]]).

**Which port do I put in `http.port`?**
An extra TCP port that is not the Minecraft port. On a hosting panel, create an extra port/allocation and use that number. Never use `25565` or your game port. Restart the server after changing it. See [[Installation]].

**My host gives only one port. What now?**
The built-in server needs its own port, so use a [[CDN]] (`cdn.mode: url` or `upload`).

**Which Minecraft versions work?**
1.21 through 26.3 (tested by the author). Custom item models need 1.21.4+. See [[Compatibility]].

**Is it a replacement for ItemsAdder?**
No. It is a lightweight alternative covering pack hosting, custom 2D/3D items, simple 3D blocks and GUIs. It has no custom crafting, furniture, HUD, emoji or loot systems.

**Does it work on a cracked / offline-mode server?**
Resource packs work the same in offline mode.

**Can I use it on Aternos or similar free hosts?**
Usually not with the built-in server, because those hosts do not let you open extra ports. Use `cdn.mode: url` or `upload` with an external host.

**Why do players download the pack over a separate port?**
Minecraft downloads server resource packs over HTTP from a URL the server provides. PackLoader runs that small HTTP server for you, on its own port.

**Will players re-download the pack every time they join?**
Minecraft caches packs by SHA-1. The pack is only downloaded again when its content changed.

**Can I make the pack mandatory?**
Yes: `send.force: true`. Players who decline are disconnected by the client.

**Can I add my own `pack.mcmeta` or icon?**
Yes. Put `pack.mcmeta` and/or `pack.png` in `plugins/PackLoader/`.

**Does the optimizer change my textures?**
No pixel changes. PNG data is recompressed losslessly and metadata chunks can be removed; JSON is minified. Disable it with `optimize.enabled: false`.

**What data does the plugin send out?**
PackLoader uses [bStats](https://bstats.org) for anonymous usage statistics: server, Java and OS version, player count, PackLoader version, and two settings (`cdn.mode` and whether the optimizer is on). It never sends IPs, hostnames, player names or pack contents. Disable it with `metrics.enabled: false` in `config.yml`, or for all plugins in `plugins/bStats/config.yml`. Apart from that, the only outgoing requests are the ones you configure (CDN upload) and a `HEAD` request to your own pack URL in `/packloader diag`.

**Can I use, modify or redistribute the plugin?**
PackLoader is open source under the MIT License: you may use, modify and redistribute it, as long as the copyright notice and license text are kept. See the LICENSE file in the repository.

**Where do I report bugs?**
In the repository issues, with the file from `/packloader diag`.
