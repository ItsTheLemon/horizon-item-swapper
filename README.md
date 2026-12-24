# ItemSwapper for Horizon

Hold R to swap the held block for a related one, from your inventory or shulker boxes.

This is an unofficial port of the Fabric mod **[ItemSwapper](https://modrinth.com/mod/itemswapper)** by **tr7zw** to [Horizon](https://playhorizon.dev), the Rust rewrite of Minecraft: Java Edition. The idea, the design and the original code are theirs. They don't make, endorse or support this port, so please report problems with it [here](https://github.com/ItsTheLemon/horizon-item-swapper/issues) and not to them.

| The original mod | |
| --- | --- |
| Download (Fabric) | <https://modrinth.com/mod/itemswapper> |
| Source code | <https://github.com/tr7zw/ItemSwapper> |

![Oak wood in all its shapes](screenshots/wheel2.jpg)

> **Multiplayer:** It moves inventory items for you. Some servers don't allow that. Check the rules first.

## What it does

- **A palette for what you hold.** Hold R with a block and pick a stair, slab, wall or other variant.
- **Linked palettes** on the side, for example from stone bricks to mossy ones.
- **Takes from shulker boxes** in your inventory where the world or server allows it.
- **Any item in Creative.**
- **Whitelist and blacklist** servers in the settings.

## How to use it

Hold **R**, move the mouse to an item, let go. Open **Options > Mods > ItemSwapper > Config**.

## Screenshots

All taken in game with this port.

| ![Stone bricks and their relatives](screenshots/wheel.jpg) |
| --- |
| Stone bricks and their relatives |
| ![The settings screen](screenshots/config.jpg) |
| The settings screen |

## Good to know

- No controller, ViveCraft, Amecs or Litematica support.
- Using shulker boxes on a Fabric server with ItemSwapper may not work.

## Install

You need **Horizon Nightly 2026-12-24 (`ee172b7`) for Minecraft 26.4.1**. The mod hooks into the game's own code, so each release works on the exact Horizon build it names.

1. Download `itemswapper-1.0.0-horizon.1.hmod` from the [latest release](https://github.com/ItsTheLemon/horizon-item-swapper/releases/latest).
2. Put it in the `horizon-native-mods` folder of your instance and turn it on in the Horizon launcher.
3. Start the game. The launcher builds the mod and asks you to allow native code. Native mods run with your user rights, so only allow ones you trust. All the source is here to read.

To build it from this folder: `horizon-launcher native-build path/to/horizon-item-swapper`

## Credits and licence

- **ItemSwapper** by tr7zw, LGPL-3.0. 
- **TRender** by tr7zw ([MIT](https://github.com/tr7zw/TRender)), ported along with it.
- Horizon port by [ItsTheLemon](https://github.com/ItsTheLemon), written with the help of AI (Claude).

This port is released under **LGPL-3.0**, the original's licence: [LICENSE](LICENSE). Bundled libraries keep their own: [LICENSE-trender](LICENSE-trender). The icon is cut from a screenshot of this port and isn't the original's logo.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
