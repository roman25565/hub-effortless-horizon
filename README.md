# Effortless Building (Hub)

A native mod for [Horizon](https://playhorizon.dev) (Minecraft: Java Edition 26.4.1 in Rust), built against Horizon `fe2aeab` using only the mod API, so it fits later builds (checked on Nightly 2026-12-24, `ee172b7`), mod API 0.2. Mod id: `hub_effortless`, version 0.4.3.

A Rust port of [Effortless Building](https://github.com/Requios/effortless-building) by **Requios** (LGPL-3.0; [Modrinth](https://modrinth.com/mod/effortless-building)), made for the Hub server. The build modes' algorithms and undo/redo are translated from the original's 1.21.1 sources into Rust; no code, textures, sounds or language text of the original are shipped. All credit for the idea and the modes goes to Requios. See `NOTICE`.

- **Build modes:** line, wall, floor, cube, diagonal line and wall, slope floor, circle, cylinder, sphere.
- **Modifiers:** mirror, array, radial mirror.
- **Radial menu**, undo and redo.
- **Survival-friendly:** every block placed comes from the player's inventory; the server places them.
- Interface in English, Ukrainian and Russian.

## Server permissions (off by default)

The mod is on both sides. The server half decides which modes each player may use: until a server opens them, a
player has only vanilla placing and single blocks. Operators (level 2), the console and other server mods open modes
with `effortless modes <player> <list|none|all>`; the grants are kept in `config/effortless/grants.txt`. On the Hub
server the progression perk *Builder* opens them.

## Multiplayer warning

Building helpers that place many blocks at once are utilities that some servers don't allow. Check a server's rules
before you use it there. The mod doesn't hide itself from a server; on a server without its server half the modes
stay closed.

## What it does and doesn't do
- **Network:** no connections of its own. The two halves talk only over the game's connection, on the mod's own
  channels: which mode, the clicked blocks, undo/redo, and the server's grants.
- **Files:** the server keeps `config/effortless/grants.txt`; the client only its key bindings and mod settings.
- No telemetry, no downloads, nothing started.

## Layout

- `mod/`: the package's source. `cargo horizon-mod build` in `mod/` makes `target/horizon-mod/hub_effortless.hmod`, byte for byte the file in the release.

## Install

From the release page: put `hub_effortless-0.4.3.hmod` in your instance's `horizon-native-mods` folder (and on the server), enable it in `horizon-mods.txt` (`mod.hub_effortless:true`) and build with the Horizon Launcher:

```sh
horizon-launcher native-build --instance <instance> --version nightly-2026-12-24-ee172b7 --trust-native-code
```

Native mods run unsandboxed, with your account's permissions: read the source first.

## Licence

GNU LGPL v3.0 only (`LICENSE`, with the GPL v3.0 it refers to in `COPYING`), as the original.
