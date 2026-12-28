# RUN Bit8 Pastoral Farm

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 6 animated character and creature sprites, 16 props, 4 terrain materials, 33 structure modules, 4 decals.

## Contents

- **6 animated character and creature sprites** (`characters/`): `cow`, `pig`, `sheep`, `goat`, `donkey`, `rabbit`. Cells: 24x24 px. Views for each sprite: 8. 1px ink outline.
- **16 props** (`props/`): `crop-wheat`, `crop-carrot`, `crop-pumpkin`, `crop-corn`, `crop-berries`, `crop-turnip`, `hay-bale`, `scarecrow`, `water-trough`, `wooden-bucket`, `watering-can`, `wheelbarrow`, `seed-sack`, `milk-churn`, `action-water`, `action-harvest`. Cells: 16x16 px. Views for each sprite: 1. 1px ink outline.
- **4 terrain materials** (`terrain/`): `pasture`, `dirt-path`, `tilled-soil`, `watered-soil`. Dual-Grid Wang-16 sheets with `material-id` ownership masks, and sheets for cliff faces, cliff shadows and ramps.
- **33 structure modules** (`structures/`): tile-exact modules with 6 states each (`site -> frame -> complete -> damaged -> ruined -> rubble`).
- **4 decals** (`decals/`): `mud`, `scorch`, `ash`, `remains`.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-farm-preview.png` — 4x contact sheet with one picture of each sprite sheet, each terrain material, each structure module.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-farm-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-farm/2D/farm
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)
