# Changelog

All dates in UTC.

## v0.2.0 — 2026-11-30

### Graphics presets

- New **Graphics** tab: choose a preset (`vanilla`, `default` or your own
  `graphics/<name>/preset.ini`) and tune it. `build` bakes it into a copy of
  `Skyrim - Shaders.bsa` (`[graphics] preset`; empty leaves the game's shaders
  alone).
- Preset keys for tone mapping (mode, exposure, contrast, highlight knee),
  grading, CAS sharpening and film grain.
- **Experimental:** a sharper TAA (`[taa] method = sharp`), its sharpness and
  per-pixel motion blur. On the PS4 the sharp TAA still flickers on light
  glints and far detail.
- The shader compilers (`opengnm-psbc`, `glslangValidator`) ship inside the
  AppImage; their licenses are in
  `usr/share/doc/skpsm/shader-tools/`.

### Mods

- **SkyUI's Mod Configuration Menu** lists mods and opens their pages (OSE
  ModEvent natives). **Experimental:** `[rules] mcm_first_load` makes the list
  appear at the first pause after loading a game saved from the pause menu.
- **Strange Runes** (po3) works: the SKSE/po3 form natives it calls, its
  behavior projects converted to the PS4 layout, and Skyrim LE effect models
  without bones accepted by `build`.
- A loose file now wins over the same file inside the mod's own BSA.
- OSE Scripts are generated when `ose.prx` sits in `goldhen-plugins/`, like
  `deploy` already did.

### OSE (PS4 runtime) 0.31.0

- New natives: ModEvent (`Create`, `Push*`, `Send`, `Release`), SKSE/po3 form
  natives, `Form[]`/`Int[]` results, po3 light setters.
- Crash guards around every hook that touches the game.
- A frame profiler that writes timings to OSE's log; turn it off with
  `[goldhen] ose_profile = false` in `config.ini`.

## v0.1.0 — 2026-11-23

First public release.

### Desktop app (Linux)

- Mods, Build & Deploy, BodySlide, PS4 / Game and Settings tabs.
- Progress bars for build and deploy.
- Load order export with each plugin's archive.

### CLI

- The original tool's commands: `init`, `check`, `conflicts`, `build`,
  `bodyslide`, `deploy`, `undeploy`, `restore`, `plugins`, `discover`, `logs`,
  `probe`, `sample`, `game-files`, `dump-eboot`, `ftp-check` and `status`.
- `deploy` looks for `ose.prx` in `goldhen-plugins/` by default (next to
  `afr.prx`); `[goldhen] ose_local` overrides it.
- OSE Scripts generated during build (`[goldhen] ose_local`).
- FTP upload of only what changed, with a manifest and resume of an
  interrupted deploy.

### Other

- Apache-2.0 licensed. The source code is not published for now.
