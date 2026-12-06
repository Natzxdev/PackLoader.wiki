# Commands and Permissions

Main command: `/packloader`. Aliases: `/ploader`, `/pkl`.

## Permission

| Permission | Default | Description |
|---|---|---|
| `packloader.admin` | op | All PackLoader commands, including the item browser. |

There is only this one permission. Players without it cannot use any subcommand.

## Commands

| Command | Description |
|---|---|
| `/packloader` | Show help |
| `/packloader reload` | Reload config, `items/` and `guis/`, rebuild the pack, and resend it to online players if it changed |
| `/packloader send [player\|all]` | Send the pack to yourself, a player, or everyone |
| `/packloader give <player> <item> [amount]` | Give a custom item (amount 1-2304). Items that do not fit are dropped at the player's feet |
| `/packloader list` | List all custom item ids |
| `/packloader gui <id> [player]` | Open a custom GUI |
| `/packloader browser` | Open the paged item browser (players only) |
| `/packloader upload` | Create a temporary upload link for a pack `.zip` |
| `/packloader url` | Show the URL players download the pack from |
| `/packloader info` | Files, size, items, SHA-1 of the current pack |
| `/packloader diag` | Write `plugins/PackLoader/diag.txt` for support |

## Tab completion

Subcommands, online players, item ids and GUI ids are completed.

## Console use

All commands work from the console except `browser`. When using `gui` or `send` from the console, name the player.
