# SKPSM

**PC mods on your PS4, file by file.**

SKPSM installs PC mods on a PS4 with GoldHEN: it checks every mod, converts
what the console needs (textures to GNF, meshes, BodySlide, load order) and
uploads it over FTP, all from a desktop app or the command line.

- **Skyrim Special Edition** (version 1.32) — supported
- RE4 / RE3 — in development · RE2 and Cyberpunk 2077 — planned

<p align="center"><img src="docs/screenshots/skpsm-1.png" width="80%" alt="SKPSM screenshot 1"></p>
<p align="center"><img src="docs/screenshots/skpsm-1b.png" width="80%" alt="SKPSM screenshot 2"></p>
<p align="center"><img src="docs/screenshots/skpsm-2.png" width="80%" alt="SKPSM screenshot 3"></p>

## Downloads

| Platform | File | Notes |
|----------|------|-------|
| Linux (x86_64) | [SkPSM-0.2.0-x86_64.AppImage](https://github.com/Betest/skpsm-rust/releases/latest) | Runs without installing |
| Windows | coming soon | — |

### AppImage

```
chmod +x SkPSM-0.2.0-x86_64.AppImage
./SkPSM-0.2.0-x86_64.AppImage
```

The desktop app has tabs for Mods, Build & Deploy, BodySlide, Graphics,
PS4 / Game and Settings. The `skpsm` CLI is bundled too.

SHA-256 (v0.2.0):

`5615d3832b6c522e2f58761a47eaa5db6c045f39024658dcaa22e6317a4e986d`

### New in 0.2.0

- **Graphics presets**: pick or tune a preset in the Graphics tab and `build`
  bakes it into the game's shaders (tone mapping, grading, sharpening, film
  grain). A sharper TAA and motion blur are experimental.
- **SkyUI's Mod Configuration Menu** lists mods and opens their pages.
- **Strange Runes** (po3) works on the PS4.
- OSE 0.31.0. Full list in [CHANGELOG.md](CHANGELOG.md).

## OSE plugin

Mods that need SKSE work through **OSE** (Orbis Script Extender), our GoldHEN
plugin for the PS4. Download `ose.prx` from the [latest
release](https://github.com/Betest/skpsm-rust/releases/latest), put it in
`/data/GoldHEN/plugins/` on the console and enable it in
`/data/GoldHEN/plugins.ini` — or let `skpsm deploy` do both: drop `ose.prx`
into the workspace's `goldhen-plugins/` folder (next to `afr.prx`), or point
`[goldhen] ose_local` in `config.ini` at your copy. Built with the OpenOrbis
toolchain and the GoldHEN Plugins SDK. GPL-3.0; the source is attached to the
release.

## How PC dependencies work on PS4

Three pieces stand in for the PC tools mods depend on:

| PS4 piece | PC counterpart | What it does |
|-----------|----------------|--------------|
| **OSE** — Orbis Script Extender | SKSE | Runs the Papyrus scripts of mods that need SKSE, plus the hair and body physics. Ships as `ose.prx` (see above). |
| **OSB** — Orbis Scaleform Bridge | SKSE's Scaleform/UI layer | Part of OSE: the Flash bridge that UI mods like SkyUI rely on. |
| **OUP** — Orbis Unofficial Patch | USSEP | A progressive, generated patch. When a mod needs records from a master that cannot be installed whole (USSEP, NoFloatingFog, …), the build generates a plugin named after that master with only the records your mods use — for example a minimal `Unofficial Skyrim Special Edition Patch.esp` with the 16 records Northbourne NPCs needs out of USSEP's ~59,000. It grows as you add mods. |

## Known issues

- **Skyrim AIO + hair physics**: this combination can crash the game on load. If it
  happens, turn hair physics off by creating an empty file named `hair_off` in
  `/data/ose/` on the PS4. Any FTP client works (e.g. FileZilla, port 2121), or
  run this once from your PC:

  ```
  curl -T /dev/null "ftp://<PS4-IP>:2121/data/ose/hair_off"
  ```

  Replace `<PS4-IP>` with your console's IP address, e.g. `192.168.1.20`
  (on the PS4: Settings → Network → View Connection Status). Delete the file from the
  console to turn hair physics back on.

## Website

Documentation and email updates: <https://skpsm.it-bridge.workers.dev>

## Disclaimer

Read [DISCLAIMER.md](DISCLAIMER.md). You need a legal copy of Skyrim Special
Edition. We do not support piracy.

## License and credits

- License: [Apache-2.0](LICENSE) — see also [NOTICE](NOTICE)
- Credits: [CREDITS.md](CREDITS.md)
- The source code is not published for now.
