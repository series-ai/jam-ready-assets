# RUN Bit8 Wizards Academy

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 12 props, 3 terrain materials, 33 structure modules, 4 decals.

## Contents

- **12 props** (`props/`): `orrery-globe`, `floating-brazier`, `mana-fountain`, `tall-bookshelf`, `study-desk`, `telescope-stand`, `owl-perch`, `potion-cabinet`, `house-banner`, `scroll-rack`, `chalkboard-easel`, `wizard-statue`. Cells: 16x24, 16x32, 24x24, 24x32 px. Views for each sprite: 1. 1px ink outline.
- **3 terrain materials** (`terrain/`): `academy-slate`, `star-inlay-walk`, `mana-canal`. Dual-Grid Wang-16 sheets with `material-id` ownership masks, and sheets for cliff faces, cliff shadows and ramps.
- **33 structure modules** (`structures/`): tile-exact modules with 6 states each (`site -> frame -> complete -> damaged -> ruined -> rubble`).
- **4 decals** (`decals/`): `chalk-star-circle`, `spilled-ink`, `brass-astrolabe-tile`, `fallen-parchment`.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-wizards-academy-preview.png` — 4x contact sheet with one picture of each sprite sheet, each terrain material, each structure module.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-wizards-academy-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-wizards-academy/2D/wizards-academy
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)
