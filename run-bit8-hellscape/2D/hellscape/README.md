# RUN Bit8 Hellscape Wastes

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 2 animated character and creature sprites, 10 props, 3 terrain materials, 26 structure modules, 5 decals.

## Contents

- **2 animated character and creature sprites** (`characters/`): `imp`, `hell-knight`. Cells: 24x24 px. Views for each sprite: 8. 1px ink outline.
- **10 props** (`props/`): `basalt-spire`, `skull-altar`, `hellfire-brazier`, `iron-spikes`, `demon-portal`, `lava-geyser`, `bone-cage`, `obsidian-pillar`, `ember-urn`, `chained-monolith`. Cells: 16x16, 16x24, 24x24 px. Views for each sprite: 1. 1px ink outline.
- **3 terrain materials** (`terrain/`): `obsidian-rock`, `brimstone-ash`, `molten-lava`. Dual-Grid Wang-16 sheets with `material-id` ownership masks, and sheets for cliff faces, cliff shadows and ramps.
- **26 structure modules** (`structures/`): tile-exact modules with 6 states each (`site -> frame -> complete -> damaged -> ruined -> rubble`).
- **5 decals** (`decals/`): `sulfur`, `blood`, `scorch`, `ash`, `remains`.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-hellscape-preview.png` — 4x contact sheet with one picture of each sprite sheet, each terrain material, each structure module.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-hellscape-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-hellscape/2D/hellscape
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)
